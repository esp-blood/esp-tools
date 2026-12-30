# esp-tools

<a href="README.zh_CN.md">简体中文</a> · [Build options](docs/build.md) · [Release notes](RELEASE_NOTES.md) · [Compatibility](https://github.com/esp-blood/esp-blood/blob/main/versions.lock)

Build an ESP32-S3 Blood application, inspect its ROM image and boot it in
QEMU. These host commands run without ESP-IDF. The SDK owns the startup
code and linker scripts. Board profiles and physical test procedures live
in [esp-bsp](https://github.com/esp-blood/esp-bsp).

## Start with a known image

Use **Blood 0.0.27** on your PATH or set `BLOOD` to its absolute executable.
Keep the standard store next to the compiler. Use Bash, Git, tar, a SHA-256
utility and the [standalone tools](https://github.com/esp-blood/esp-hal/blob/main/docs/standalone.md)
for Apple Silicon. The Xtensa compiler is separate from the host compiler.
Start inside this checkout with the matching `esp-hal` beside it.

```bash
test "$(git rev-parse HEAD)" = "$(cat ../esp-hal/tools.rev)"
export PATH="$PWD/bin:$PATH"
esp deps test
cd ../esp-hal
out=$(mktemp -d)
esp build esp32s3 hello tests/rt/hello "$out"
esp verify "$out/image.elf" "$out/image.bin"
esp qemu "$out/image.elf" "$out/image.bin"
```

The guest prints `ESP-BLOOD S3 OK`. This default profile is for QEMU.
Never flash the emulated image. These commands do not open a serial port.

## Commands

| Command | Purpose |
| --- | --- |
| [build](commands/build) | Compile, link, pack and verify a freestanding application |
| [abi](commands/abi) | Check service signatures and prepare native objects |
| [pack](commands/pack) | Write an ESP32-S3 ROM image from an ELF |
| [verify](commands/verify) | Compare the ELF, memory layout, image header, bytes and digest |
| [qemu](commands/qemu) | Boot an image and check serial and CPU state |
| [stage](commands/stage) | Prepare disposable host tests with Blood mock services |
| [deps](commands/deps) | Export pinned dependencies from local Git objects |
| [commit](commands/commit) | Validate the commit message file passed by Git |
| `esp run DIR` | Build and run a trusted standalone Blood package in the caller's working directory |

## Checks

```bash
bash -n bin/esp
work=$(mktemp -d)
for name in abi build commit pack qemu stage verify; do
  (cd "commands/$name" && blood test --db "$work/$name" --no-color)
done
bin/esp deps test
```

The launcher compiles each command on first use. It keys cached executables
by host, compiler version and package sources. Set `ESP_TOOLS_CACHE` to a
private, writable directory outside Git to isolate the cache. Only run
reviewed packages. They can execute host programs and write files.

Private alpha. Review [terms](LICENSE.md), [third-party notices](THIRD_PARTY.md)
and [contribution instructions](CONTRIBUTING.md) before sharing changes.
