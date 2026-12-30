# esp-tools

[English](README.md) · [构建选项](docs/build.md) · [版本说明](RELEASE_NOTES.md) · [兼容版本](https://github.com/esp-blood/esp-blood/blob/v0.1.0-alpha/versions.lock)

使用 `esp` 命令为 ESP32-S3 构建 [Blood](https://github.com/anomalyco/blood) 固件，
对照 ELF 校验 ROM 镜像，再在 QEMU 中启动。独立构建无需安装 ESP-IDF 或连接开发板。

## 构建示例镜像

使用 **v0.1.0-alpha** 源码构建 SDK 的[串口示例](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tests/rt/hello/main.blood)。
在搭载 Apple 芯片的 Mac 上准备好 Bash、Git、Xcode 命令行工具和 Homebrew。
从空目录开始。下方构建命令会先核对工具版本是否与 SDK 的 `tools.rev` 一致。

```bash
set -eo pipefail
git clone --branch v0.1.0-alpha https://github.com/esp-blood/esp-hal.git
git clone --branch v0.1.0-alpha https://github.com/esp-blood/esp-tools.git
cd esp-hal
```

首次安装时，在 Git 仓库外选择一个尚不存在的缓存目录。
[SDK 安装脚本](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/tools/ci/install.sh)需要联网并占用数 GB 空间。
脚本会安装主机版 Blood 0.0.27、乐鑫 LLVM、Xtensa GCC 和 QEMU，
再用指定的 Blood 0.0.25 分支构建 Xtensa 编译器。

```bash
brew install pixman libgcrypt sdl2-compat glib gettext
export ESP_BLOOD_CACHE="$HOME/Library/Caches/esp-hal-alpha"
bash "$PWD/tools/ci/install.sh"
```

请留在 `esp-hal` 目录中。若已安装工具链，将 `ESP_BLOOD_CACHE` 设为安装时使用的绝对路径，
再执行下方命令。每次构建都需要新的输出目录或空目录。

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

QEMU 结果中应出现 `ESP-BLOOD S3 OK` 和 `__returned`，分别表示虚拟 UART0 已发送问候语、
CPU0 已到达返回位置。**请勿将此镜像烧录到设备。** 默认镜像参数仅供 QEMU 使用。
板级镜像参数和真机测试步骤见 [esp-bsp](https://github.com/esp-blood/esp-bsp)。

## 命令

| 命令 | 用途 |
| --- | --- |
| [`esp build`](commands/build) | 编译、链接、打包并校验独立应用 |
| [`esp abi`](commands/abi) | 检查服务签名，准备原生目标文件 |
| [`esp pack`](commands/pack) | 将 ELF 打包成 ESP32-S3 ROM 镜像 |
| [`esp verify`](commands/verify) | 对照 ELF 核对内存布局、镜像头、各段内容和摘要 |
| [`esp qemu`](commands/qemu) | 启动镜像并检查串口输出和 CPU 状态 |
| [`esp stage`](commands/stage) | 使用 Blood 模拟服务准备主机测试 |
| [`esp deps`](commands/deps) | 从本地 Git 对象导出锁定版本的依赖 |
| [`esp commit`](commands/commit) | 校验 Git 传入的提交信息文件 |
| `esp run DIR` | 编译 Blood 包，并在调用者的工作目录中运行 |

[启动器](bin/esp)在首次使用命令时进行编译，并根据主机、编译器版本和包源码缓存可执行文件。
如需隔离缓存，可将 `ESP_TOOLS_CACHE` 指向 Git 仓库外仅自己可访问的可写目录。
只运行可信的包，它们可以启动程序和写入文件。

## 检查

在 **esp-tools** 仓库根目录运行以下主机测试，无需安装 Xtensa 工具链或 QEMU。
将[主机版 Blood 0.0.27](https://github.com/esp-blood/esp-hal/blob/v0.1.0-alpha/docs/build.md#prepare-a-clean-cache)
加入 `PATH`，或把 `BLOOD` 设为可执行文件的绝对路径。保留编译器旁的 `std-store` 目录。
另需 Bash、Git、tar 以及 `sha256sum` 或 `shasum`。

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

另见[许可说明](LICENSE.md)（MIT OR Apache-2.0）、[第三方声明](THIRD_PARTY.md)和[贡献指南](CONTRIBUTING.md)。
