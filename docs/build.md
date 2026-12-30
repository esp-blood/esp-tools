# esp build

Build and verify an ESP32-S3 standalone Blood application. Run from the
SDK root or pass `--sdk SDK`. Relative paths resolve from the calling
directory. Only the PAC check changes to the SDK directory.

```sh
esp build esp32s3 hello tests/rt/hello out
esp build esp32s3 services tests/rt/services service-out \
    --with esp-alloc --with esp-rtos --with esp-println
```

Use a new or empty output directory. A successful build writes
`image.elf` and `image.bin`. The default ROM profile is for QEMU only.
`--elf-only` verifies the ELF and omits the BIN. To select a reviewed
ROM profile, pass `--profile SIZE_FREQ MIN MAX MAXBYTES` in decimal
as for `esp pack` and `esp verify`. The command never accesses a device.

## Prepare once, link multiple times

```sh
esp build esp32s3 hello tests/rt/hello out --prepare work
xtensa-esp32s3-elf-gcc -c tests/rt/windows.S -o work/windows.o
esp build esp32s3 hello tests/rt/hello out --reuse work \
    --ldflag -Wl,--wrap=blood_main --before work/windows.o
```

`--prepare WORK` requires a new or empty work directory and leaves OUT
untouched. It produces `start.o`, `app/libPACKAGE.a`, `hal/libesp32s3_hal.a`,
headers and any selected service objects. For instance, `--with esp-println`
adds `esp_println/esp_println.o` and `esp_println/esp_println.h`.

`--reuse WORK` trusts these inputs and skips compilation. Repeat the same
package, SDK and service selection. Prepare fresh inputs if sources change.
Services link once each, in the order first requested.

| Repeatable option | Linker effect |
| --- | --- |
| `--script FILE` | Load a linker script before the SDK's `ram.ld`. |
| `--before OBJ` | Place an object between startup and the application. |
| `--root SYMBOL` | Keep a symbol live with `-Wl,-u,SYMBOL`. |
| `--ldflag FLAG` | Pass one argument to GCC before the application. |
| `--insert OBJ` | Place an object after all services and before the HAL. |
