# Tests for libcsp on Zephyr RTOS

## How to build

```
mkdir workspace
cd workspace
pipenv shell
pip3 install west
west init -m https://github.com/spacecubics/libcsp-zephyr
west update
pip3 install -r zephyr/scripts/requirements-base.txt
west build -b qemu_cortex_m3 libcsp-zephyr
```

## Run on native_sim

The tests also run on `native_sim` (a Linux process, no QEMU). The board
configuration in `boards/` selects picolibc, because Zephyr's POSIX layer does
not build with the default minimal libc.

```
west build -b native_sim libcsp-zephyr
build/zephyr/zephyr.exe
```
