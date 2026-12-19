# TMP102 Sensor

A temperature sensor practice project from kernel driver to updatable image.

## Goal

Write a Linux kernel driver for the TMP102 I2C temperature sensor, then build a small product around it: a C++ service that publishes the temperature on D-Bus, Debian packages that install and upgrade both, and a Yocto image that updates itself and rolls back when an update fails.

Linux already has a driver for this chip, `drivers/hwmon/tmp102.c`. This one is a learning project and uses the Industrial I/O (IIO) subsystem instead. Write each part first, then compare it with the upstream code.

## Progress

Current: step 1, not started.

- No code exists yet.

## Relation to Blinkenlights

`tutorials/blinkenlights.md` covers many kernel subsystems, one LED each. This plan follows a single device through every layer.

| Needed here | Comes from |
|---|---|
| Your own kernel, an out-of-tree module, and a serial console | Stage 0, before part B |
| Threaded interrupts | Stage 5 helps before part D, but is not required |
| I2C and regmap | Either order. Stage 8 covers the same API on an output device. |
| U-Boot on the Pi | Stage 14, before part H |
| Yocto basics | Stage 15, before part H |

Part A needs no hardware and no Raspberry Pi.

## Hardware

| Part | Used in |
|---|---|
| Raspberry Pi 4 | Part B onward |
| TMP102 breakout board | Part B onward |
| 10 kΩ resistor | Part D, pull-up for ALERT if the breakout has none |
| USB to serial adapter (3.3 V) | Kernel crashes and boot problems |
| Breadboard and jumper wires | Part B onward |

Power the sensor from 3.3 V only. Its supply limit is 3.6 V, so 5 V can destroy it.

## Sensor reference

Keep the TI TMP102 datasheet open. The values below are for its normal 12-bit mode.

| Register | Address | Content | Value after power-on |
|---|---|---|---|
| Temperature | `0x00` | Read only, 12 bits, left-aligned | |
| Configuration | `0x01` | Mode, rate, alert settings | `0x60A0` |
| T_LOW | `0x02` | Lower limit | `0x4B00` (75 °C) |
| T_HIGH | `0x03` | Upper limit | `0x5000` (80 °C) |

- The I2C address is `0x48` with ADD0 tied to ground.
- Registers are 16 bits wide and sent high byte first.
- One step is 0.0625 °C. Example: `0x1900 >> 4` is 400, and 400 × 0.0625 is 25 °C. Negative values are two's complement.
- SMBus word commands send the low byte first, so the bytes look swapped in `i2cget` and `i2cset`: 25 °C is `0x0019` there.

## Layout

```
tmp102/
  driver/     kernel module, Makefile, debian/
  overlay/    device tree overlay
  service/    C++ D-Bus service, systemd unit, D-Bus policy, debian/
  image/      Debian image script
  yocto/      layer
```

## Rules for this plan

- Load unfinished drivers only on a virtual machine or the Pi, never on the working machine. A bug in a module can crash the kernel or corrupt data.
- Build against the kernel that runs the module. In-kernel APIs change between versions, so check signatures in that tree and not in examples from the web.
- The driver uses its own names, `apprentice,tmp102` and `tmp102-iio`, so the upstream driver never claims the device.

## Steps

### Part A: A driver without hardware

`i2c-stub` is a kernel module that pretends to be an I2C chip and keeps its registers in memory. Work in a virtual machine whose kernel provides `i2c-stub`, IIO, and regmap over I2C.

Read: `Documentation/i2c/i2c-stub.rst`, `Documentation/i2c/writing-clients.rst`, `Documentation/i2c/instantiating-devices.rst`.

- [ ] 1. Prepare the virtual machine
  - What: install the kernel headers and `i2c-tools`, and check `CONFIG_I2C_STUB=m`, `CONFIG_IIO`, and `CONFIG_REGMAP_I2C` in the kernel configuration.
  - Why: a crash here costs a reboot and nothing else. If an option is missing, pick another distribution kernel or build one.
- [ ] 2. Fake the sensor
  - What: load `i2c-stub` with `chip_addr=0x48`, find its bus with `i2cdetect -l`, and write the registers with `i2cset` in word mode: temperature `0x0019`, configuration `0xa060`.
  - Why: the driver has something to read, and you meet the byte order problem before your code does.
- [ ] 3. Write the module skeleton
  - Where: `tmp102/driver/tmp102-iio.c` and `tmp102/driver/Makefile`.
  - What: license, description, and a `Makefile` that builds an out-of-tree module with `obj-m`.
  - Done when: the module loads and unloads cleanly.
- [ ] 4. Register an I2C driver
  - What: a `struct i2c_driver` with a name, an `i2c_device_id` table holding `tmp102-iio`, a `probe` that logs a message, and `module_i2c_driver`.
  - Why: the I2C core calls `probe` when a device matches. The macro replaces the init and exit functions.
- [ ] 5. Create the device by hand
  - What: write `tmp102-iio 0x48` to `new_device` in the stub bus directory under `/sys/bus/i2c/devices/`.
  - Why: I2C cannot discover its devices, so something must declare them. Here that is you, and in part B it is the device tree.
  - Done when: the `probe` message appears in `dmesg`, and `delete_device` unbinds the driver.
- [ ] 6. Add private data
  - What: a `struct tmp102_data`, allocated with `devm_iio_device_alloc` and reached through `iio_priv`.
  - Why: state belongs to one device, not to a global variable, so two sensors can work at once.
- [ ] 7. Describe the registers with regmap
  - What: a `struct regmap_config` with 8-bit registers, 16-bit values, big-endian format, and the highest register. Create the map with `devm_regmap_init_i2c`.
  - Why: regmap handles the byte order, locking, and caching. It also works on both the stub, which only speaks SMBus, and the Pi.
- [ ] 8. Check the chip in `probe`
  - What: read the configuration register and return errors with `dev_err_probe`. Bits 13 and 14 always read as 1, so warn when they do not.
  - Why: the TMP102 has no ID register. This read is the only early sign that something answers.
- [ ] 9. Declare the temperature channel
  - What: one `iio_chan_spec` of type `IIO_TEMP` that offers raw and scale.
- [ ] 10. Implement `read_raw`
  - What: for raw, read the register, shift right by 4, and sign-extend from bit 11. For scale, return 62.5 as `IIO_VAL_INT_PLUS_MICRO`.
  - Why: IIO reports temperature in thousandths of a degree Celsius, so 0.0625 °C becomes 62.5. User space multiplies raw by scale.
- [ ] 11. Register the IIO device
  - What: set the name, mode, channels, and `iio_info`, then call `devm_iio_device_register` last in `probe`.
  - Why: user space can call the driver as soon as it is registered, so everything must be ready by then.
  - Done when: `in_temp_raw` reads 400 and `in_temp_scale` reads 62.5.
- [ ] 12. Test the edges
  - What: use `i2cset` to write 0 °C, −0.0625 °C, −25 °C, and 127.9375 °C, and check each result.
  - Why: a wrong sign extension looks correct until the temperature drops below zero.
- [ ] 13. Compare with upstream
  - Read: `drivers/iio/temperature/tmp117.c` for a similar IIO driver, then `drivers/hwmon/tmp102.c` for the same chip in another subsystem.
  - Done when: you can explain when a sensor belongs in hwmon and when in IIO.

### Part B: The real sensor

Needs Blinkenlights stage 0.

- [ ] 14. Wire the sensor and find it
  - What: connect 3.3 V, ground, SDA (GPIO 2), and SCL (GPIO 3), with ADD0 to ground. Enable I2C and run `i2cdetect -y 1`.
  - Done when: address `48` appears and `i2cget` returns a plausible room temperature.
- [ ] 15. Match through the device tree
  - What: an `of_device_id` table with `apprentice,tmp102`, exported with `MODULE_DEVICE_TABLE`, and linked in the driver structure.
  - Why: the table in step 4 only serves devices created by name.
- [ ] 16. Write the overlay
  - Where: `tmp102/overlay/tmp102-iio-overlay.dts`.
  - What: enable `i2c1` and add a `temperature-sensor@48` node with `compatible` and `reg`. Compile it with `dtc -@`.
- [ ] 17. Load it at boot
  - What: install the overlay, add it to `config.txt`, install the module, run `depmod`, and reboot.
  - Why: the module now loads by itself, because the exported table gave it an alias that matches the node.
  - Done when: `in_temp_raw` rises while you hold a finger on the sensor, with no manual `insmod`.
- [ ] 18. Describe the binding
  - Where: `tmp102/driver/apprentice,tmp102.yaml`.
  - What: the properties the node accepts, checked with `make dt_binding_check` in a kernel tree.
  - Read: `Documentation/devicetree/bindings/hwmon/ti,tmp102.yaml`.

### Part C: Limits and power

- [ ] 19. Tell regmap which registers change
  - What: mark the temperature and configuration registers volatile, the temperature register read only, and turn on a register cache.
  - Why: the chip changes both registers itself, the second one through its alert bit. A cached copy would be stale.
- [ ] 20. Declare the events
  - What: rising and falling threshold events on the channel with `iio_event_spec`, each with a value and an enable switch.
- [ ] 21. Read and write the limits
  - What: `read_event_value` and `write_event_value`, where rising maps to T_HIGH and falling to T_LOW. Reject values that do not fit into 12 bits.
  - Done when: the limits show up in the `events` directory and survive a write and a read.
- [ ] 22. Sleep when unused
  - What: set the shutdown bit when the driver unbinds, using `devm_add_action_or_reset`, and during system suspend. Clear it in `probe` and on resume, then wait for the first conversion, which takes up to 35 ms.
  - Why: a driver leaves the hardware quiet when it goes away.

### Part D: The alert interrupt

Read: `Documentation/core-api/genericirq.rst`, `Documentation/ABI/testing/sysfs-bus-iio`.

- [ ] 23. Wire ALERT
  - What: connect ALERT to GPIO 17 and make sure it has a pull-up to 3.3 V.
  - Why: the pin is open drain. It can only pull the line down, so without a pull-up the input floats.
- [ ] 24. Describe the interrupt
  - What: add `interrupt-parent` and `interrupts` for GPIO 17, active low and level triggered, to the overlay.
- [ ] 25. Put the chip in interrupt mode
  - What: set the thermostat mode bit in the configuration register.
  - Why: in this mode, reading a register releases the alert. In the default comparator mode it stays active while the sensor is hot, and a level interrupt would fire without end.
- [ ] 26. Request a threaded interrupt
  - What: `devm_request_threaded_irq` with `IRQF_ONESHOT`, only when the device has an interrupt. The handler reads the temperature.
  - Why: an I2C transfer sleeps, which a hard interrupt handler must never do. Without an interrupt line, the driver should still work.
  - Done when: warming the sensor past the limit raises the count in `/proc/interrupts` once, not thousands of times.
- [ ] 27. Push the event
  - What: decide the direction from the temperature and call `iio_push_event`. Add the enable callbacks, and protect shared state with a mutex.
  - Done when: `iio_event_monitor` from `tools/iio` in the kernel tree prints one event for each crossing.

### Part E: Prove the quality

- [ ] 28. Run on a debug kernel
  - What: build a Pi kernel with `CONFIG_KASAN`, `CONFIG_PROVE_LOCKING`, and `CONFIG_DEBUG_ATOMIC_SLEEP`. Bind and unbind in a loop while another process reads.
  - Done when: the log stays clean.
- [ ] 29. Break it on purpose
  - What: unplug SDA during reads, and unbind the driver while a process holds the IIO device open.
  - Done when: readers get an error, and nothing hangs or crashes.
- [ ] 30. Check the style
  - What: `scripts/checkpatch.pl --strict -f` and a build with `W=1`, plus `C=1` if sparse is installed. A warning about the undocumented vendor prefix `apprentice` is expected.
- [ ] 31. Write `tmp102/README.md`
  - What: the purpose, the wiring, how to build and test, and that upstream already supports the chip.

### Part F: A D-Bus service

- [ ] 32. Read the sensor from C++
  - Where: `tmp102/service/`, with CMake.
  - What: find the IIO device by its `name` file, not by its number, and return raw times scale in degrees.
  - Why: `iio:device0` can be a different sensor after the next boot.
- [ ] 33. Test without the sensor
  - What: make the sysfs directory a parameter and run GoogleTest cases against a temporary directory with fake files.
- [ ] 34. Publish on D-Bus
  - What: choose a bus name, then offer a read-only `Temperature` property and an `Alert` signal with sdbus-c++ or `sd-bus`. Emit `PropertiesChanged` when the value changes.
  - Done when: `busctl introspect` shows the interface and `busctl monitor` shows the changes.
- [ ] 35. Wait for events instead of polling
  - What: open the IIO character device, get the event descriptor with `IIO_GET_EVENT_FD_IOCTL`, and add it to the event loop.
- [ ] 36. Grant access with udev
  - What: a rule that gives a dedicated group access to this IIO device, matched by its name.
  - Why: the service should not run as root only to open one device node.
- [ ] 37. Run it under systemd
  - What: a unit with `Type=dbus`, its own user, `Restart=on-failure`, and sandboxing, plus a D-Bus policy that lets this user own the name.
  - Done when: the service returns after `kill -9`, and `systemd-analyze security` has no finding you cannot explain.

### Part G: Debian packages

Read: the "Guide for Debian Maintainers", and `man debhelper`.

- [ ] 38. Package the service
  - Where: `tmp102/service/debian/`.
  - What: `control`, `rules`, `changelog`, `copyright`, and `source/format`. Let debhelper install the unit, the udev rule, and the policy.
  - Done when: `dpkg-buildpackage` produces a package and `lintian` reports no errors.
- [ ] 39. Build it for the Pi
  - What: build for `arm64` in a clean environment with `sbuild`.
  - Why: a clean build finds the dependencies you forgot to declare.
- [ ] 40. Package the driver with DKMS
  - Where: `tmp102/driver/debian/`.
  - What: a `dkms.conf` and a package that uses `dh-dkms`, and includes the overlay.
  - Why: a module only fits one kernel build. DKMS rebuilds it when the kernel is upgraded.
- [ ] 41. Upgrade through a repository
  - What: a small signed `apt` repository, for example with `reprepro`. Publish version 1, install it, edit a configuration file, then publish and install version 2.
  - Done when: the service restarts on the new version and the edited file is kept.
- [ ] 42. Build a bootable image
  - Where: `tmp102/image/`.
  - What: a script that creates an `arm64` Debian system with `mmdebstrap`, adds the repository and both packages, and writes a partitioned image.
  - Done when: a fresh SD card boots and `busctl` returns the temperature with no manual steps.

### Part H: Yocto and updates

Needs Blinkenlights stages 14 and 15.

- [ ] 43. Add the layer
  - Where: `tmp102/yocto/meta-tmp102/`.
  - What: a recipe for the module with the `module` class, one for the service with `cmake` and `systemd`, and the overlay.
- [ ] 44. Build the image
  - What: an image recipe with both, on top of `meta-raspberrypi`.
  - Done when: it behaves like the Debian image. Compare size, boot time, and build time of the two.
- [ ] 45. Lay out two systems
  - What: a partition layout with a boot partition, two root partitions, and a data partition, written as a wic file.
  - Why: an update goes to the inactive system, so the running one always remains.
- [ ] 46. Install updates with RAUC
  - What: a `system.conf`, a signing key that stays out of this repository, and a bundle recipe.
  - Done when: `rauc install` writes the inactive system and the board boots into it.
- [ ] 47. Roll back by itself
  - What: let U-Boot count boot attempts, and mark a boot as good only when the sensor service answers on D-Bus.
  - Done when: a bundle with a deliberately broken service boots, fails, and the board returns to the old system without help.
