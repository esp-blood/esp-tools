# esp-tools

<a href="README.zh_CN.md">简体中文</a> · [Build options](docs/build.md) · [Release notes](RELEASE_NOTES.md) · [Compatible revisions](https://github.com/esp-blood/esp-blood/blob/v0.1.0-alpha/versions.lock)

The `esp` command builds [Blood](https://github.com/anomalyco/blood)
firmware for ESP32-S3, verifies the ROM image against the ELF and boots
it in QEMU. The standalone build needs no ESP-IDF installation or board.

## Start with a known image

Build the SDK's [console example](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tests/rt/hello/main.blood)
from the **v0.1.0-alpha** sources. Use Bash on a Mac with Apple silicon,
Git, Xcode Command Line Tools and Homebrew. Start in an empty directory.
The build below checks the tools against the SDK's `tools.rev`.

```bash
set -eo pipefail
git clone --branch v0.1.0-alpha https://github.com/esp-blood/esp-hal.git
git clone --branch v0.1.0-alpha https://github.com/esp-blood/esp-tools.git
cd esp-hal
```

For a first install, choose a new cache directory outside Git. The
[SDK installer](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tools/ci/install.sh)
needs network access and several GB of free space. It installs host Blood
0.0.27, Espressif LLVM, Xtensa GCC and QEMU, then builds the pinned Blood
0.0.25 fork for Xtensa.

```bash
brew install pixman libgcrypt sdl2-compat glib gettext
export ESP_BLOOD_CACHE="$HOME/Library/Caches/esp-hal-alpha"
bash "$PWD/tools/ci/install.sh"
```

Stay in `esp-hal`. To reuse an existing installation, set `ESP_BLOOD_CACHE`
to the same absolute path and run the block below. Each build needs a
new or empty output directory.

```bash
set -eo pipefail
test -x ../esp-tools/bin/esp
test "$(git -C ../esp-tools rev-parse HEAD)" = "$(cat tools.rev)"
export ESP="$PWD/../esp-tools/bin/esp"
export BLOOD="$ESP_BLOOD_CACHE/blood-host/blood"
tools="$ESP_BLOOD_CACHE/standalone"
export PATH="$PWD/../esp-tools/bin:$tools/xtensa-esp-elf/bin:$tools/qemu/bin:$PATH"
out=$(mktemp -d)
esp build esp32s3 hello tests/rt/hello "$out"
esp verify "$out/image.elf" "$out/image.bin"
esp qemu "$out/image.elf" "$out/image.bin"
```

Look for `ESP-BLOOD S3 OK` and `__returned` in the QEMU summary. These
show that virtual UART0 sent the greeting and CPU0 reached the return
point. **Never flash this image.** Its default profile is for QEMU only.
See [esp-bsp](https://github.com/esp-blood/esp-bsp) for board-specific
profiles and physical test procedures.

## Commands

| Command | Purpose |
| --- | --- |
| [`esp build`](commands/build) | Compile, link, pack and verify a standalone application |
| [`esp abi`](commands/abi) | Check service signatures and prepare native objects |
| [`esp pack`](commands/pack) | Create an ESP32-S3 ROM image from an ELF |
| [`esp verify`](commands/verify) | Check the memory layout, image header, segment bytes and digest against the ELF |
| [`esp qemu`](commands/qemu) | Boot the image and check serial output and CPU state |
| [`esp stage`](commands/stage) | Prepare host tests with Blood mock services |
| [`esp deps`](commands/deps) | Export pinned dependencies from local Git objects |
| [`esp commit`](commands/commit) | Validate the commit message file passed by Git |
| `esp run DIR` | Build a Blood package and run it in the caller's working directory |

The [launcher](bin/esp) compiles commands on first use. It caches executables
by host, compiler version and package sources. To isolate the cache, set
`ESP_TOOLS_CACHE` to a writable directory outside Git that only you can
access. Only run trusted packages. They can start programs and write files.

## Checks

Run these host tests from the **esp-tools** root. You can skip the Xtensa
toolchain and QEMU. Put [host Blood 0.0.27](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/docs/build.md#prepare-a-clean-cache)
on `PATH` or set `BLOOD` to its absolute executable path. Keep `std-store`
beside the compiler. You also need Bash, Git, tar and either `sha256sum`
or `shasum`.

```bash
set -eo pipefail
bash -n bin/esp
export BLOOD_OFFLINE=1
work=$(mktemp -d)
for name in abi build commit pack qemu stage verify; do
  (cd "commands/$name" && "${BLOOD:-blood}" test --db "$work/$name" --no-color)
done
bin/esp deps test
```

See the [license](LICENSE.md) (MIT OR Apache-2.0), [third-party notices](THIRD_PARTY.md)
and [contribution guide](CONTRIBUTING.md).
