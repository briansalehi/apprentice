# Apprentice

Hands-on tutorials that I work through with a tutor agent in Neovim. The tutor explains one small step at a time and checks what I write. I write every line of code myself.

## Tutorials

| Plan | What it builds |
|---|---|
| [Blinkenlights](tutorials/blinkenlights.md) | A tour of the Linux kernel with one LED per stage, from a device tree overlay to I2C, SPI, PWM, block, and network drivers on a Raspberry Pi 4 |
| [TMP102 sensor](tutorials/tmp102-sensor.md) | One I2C temperature sensor taken through the whole stack: kernel driver, D-Bus service, Debian packages, and a Yocto image with updates and rollback |

Both can be worked on side by side. The TMP102 plan names the Blinkenlights stages it relies on.

## How it works

My Neovim configuration runs a Claude agent in the role of a tutor. It may read the repository, but the only files it writes are the plans in `tutorials/`.

1. Open Neovim in the root of this repository.
2. Press `\act` and pick a plan, or choose `New goal...` to have the tutor write a new one.
3. Read the step, write the code, and save. Every save goes to the tutor.
4. The tutor ends its reply with `Step N done`, or says what is missing or wrong.

## Plans

A plan is a Markdown file at `tutorials/<name>.md`, one per goal. It holds:

- **Goal:** what exists at the end.
- **Progress:** the current step, a short log, and open questions. A later session continues from this alone.
- **Steps:** a numbered checklist, each step small enough to write and save in a few minutes.

Blinkenlights is older than this format and is divided into stages without checkboxes.

The code of a tutorial lives in its own directory at the root of the repository.
