# External tools and references

- [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27)
  supplies the host compiler and standard library. See its distribution
  for the license and third-party notices.
- [Espressif image format](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/firmware-image-format.html)
  and [esptool 5.7.0](https://github.com/espressif/esptool/tree/v5.7.0)
  describe the binary layout and reference output used for comparison.
  The image writer and parser are implemented in Blood.
- [esp-rs](https://github.com/esp-rs/esp-hal/tree/main/xtask) informs the
  separation of host tasks from target libraries.
- [Xtensa toolchain and QEMU](https://github.com/esp-blood/esp-hal/blob/main/docs/standalone.md)
  are installed separately. The SDK pins the cross compiler.

This source checkout contains no toolchain distribution, ROM dump,
firmware binary, vendor SDK, or third-party panel initialization data.
