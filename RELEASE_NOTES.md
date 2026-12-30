# esp-tools v0.1.0-alpha

**Source only · ESP32-S3**

Use `esp` to build a Blood application, verify its ROM image and boot it
in QEMU without ESP-IDF. The [quick start](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/README.md#start-with-a-known-image)
builds the SDK's console example and checks both the UART greeting and
the final CPU0 program counter.

## Commands

- `esp build` compiles, links, packages and verifies a standalone application.
  [Build options](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/docs/build.md) cover optional services and reusing compiled objects.
- `esp pack` creates an ESP32-S3 ROM image. `esp verify` compares it with
  the ELF and checks the layout, segment bytes, checksum and digest.
- `esp qemu` checks ROM boot, UART output and CPU state.
- `esp abi`, `esp stage`, `esp deps` and `esp commit` support development and
  testing. `esp run` builds and runs a trusted local Blood package.

## Requirements and limits

Use the tools revision in [esp-hal/tools.rev](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tools.rev).
The [host tests](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/README.md#checks)
use Blood 0.0.27. Building the console example also requires the
[standalone toolchain](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/docs/standalone.md#prepare-the-tools)
on a Mac with Apple silicon, including the pinned Blood 0.0.25 fork for Xtensa.

The default image is for QEMU only. Never flash it to a device.
Physical targets require board-specific image settings. This release
includes no flasher, firmware binary or toolchain archive.

## License

Original source is available under [MIT OR Apache-2.0](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/LICENSE.md).
See [third-party notices](https://github.com/esp-blood/esp-tools/blob/v0.1.0-alpha/THIRD_PARTY.md) for separate terms.
