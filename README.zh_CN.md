# esp-tools

[English](README.md) · [构建选项](docs/build.md) · [版本说明](RELEASE_NOTES.md) · [兼容版本](https://github.com/esp-blood/esp-blood/blob/main/versions.lock)

用 Blood 构建 ESP32-S3 应用，检查 ROM 镜像并在 QEMU 里启动。主机命令无需 ESP-IDF。
启动代码和链接脚本由 SDK 维护，板级配置和真机测试步骤见 [esp-bsp](https://github.com/esp-blood/esp-bsp)。

## 构建已知示例

将 **Blood 0.0.27** 加入 PATH，或把 `BLOOD` 设为可执行文件的绝对路径。保留编译器旁的标准库。
准备 Bash、Git、tar、SHA-256 工具和适用于 Apple Silicon 的[独立工具链](https://github.com/esp-blood/esp-hal/blob/main/docs/standalone.md)。
Xtensa 和主机使用不同的编译器。请在本仓库中执行以下命令，确保同级目录有匹配的 `esp-hal`。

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

模拟器输出 `ESP-BLOOD S3 OK`。默认参数仅供 QEMU 使用，禁止将该镜像烧录到硬件。这些命令不会打开串口。

## 命令

| 命令 | 用途 |
| --- | --- |
| [build](commands/build) | 编译、链接、打包并校验独立应用 |
| [abi](commands/abi) | 检查服务签名，准备原生目标文件 |
| [pack](commands/pack) | 将 ELF 打包成 ESP32-S3 ROM 镜像 |
| [verify](commands/verify) | 核对 ELF、内存布局、镜像头、内容和摘要 |
| [qemu](commands/qemu) | 启动镜像并检查串口输出和 CPU 状态 |
| [stage](commands/stage) | 在临时目录中用 Blood 模拟服务，准备主机测试 |
| [deps](commands/deps) | 从本地 Git 对象导出锁定版本的依赖 |
| [commit](commands/commit) | 校验 Git 传入的提交信息文件 |
| `esp run DIR` | 编译一个可信的独立 Blood 包，并在调用者的工作目录中运行 |

## 检查

```bash
bash -n bin/esp
work=$(mktemp -d)
for name in abi build commit pack qemu stage verify; do
  (cd "commands/$name" && blood test --db "$work/$name" --no-color)
done
bin/esp deps test
```

启动器首次使用命令时编译，按主机、编译器版本和包源码缓存结果。可将 `ESP_TOOLS_CACHE` 指向 Git 仓库外的私有可写目录。只运行审查过的包，它们可以启动主机程序和写入文件。

当前为私有预览。分享改动前请查阅[许可说明](LICENSE.md)、[第三方声明](THIRD_PARTY.md)和[贡献指南](CONTRIBUTING.md)。
