# v0.1.0-alpha

Build and check ESP32-S3 images from the command line with Blood 0.0.27.
Use the version pinned by the consuming SDK in `tools.rev`. The [quick start](README.md#start-with-a-known-image)
produces a QEMU image. Physical devices require a board-specific profile.

- `esp build` compiles, links and checks native applications and services.
- `esp pack` and `esp verify` handle the ROM image without ESP-IDF or esptool.
- `esp qemu` checks boot output and runtime state.
- `esp stage`, `esp abi`, `esp deps` and `esp commit` support tests and development.
- `esp run` runs a repository's local Blood package with arguments.

Use trusted inputs and a private build cache. This preview does not include
a flasher, board drivers or a production toolchain support guarantee.
