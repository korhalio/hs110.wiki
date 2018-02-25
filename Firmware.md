# bootloader

bootloader from source does not work yet. the official instructions from tp-link are:
```
cd build
make PRODUCT_NAME=hs110v1_eu uboot_build
```
which of course doesnt work. i tried this:

```
cd boot/u-boot
make ap121_config PRODUCT_NAME=hs110v1_eu  FLASH_SIZE=4
make PRODUCT_NAME=hs110v1_eu FLASH_SIZE=4
```

but the resulting uboot fails to bring up DRAM so the official GPL release probably doesnt contain the correct timings.

# kernel


openwrt doesn't support the hs110 and they're a very difficult upstream to work with, so we're maintaining a downstream fork for now. Archon only uses openwrt for the kernel anyway.

```
cd openwrt
make menuconfig
# Target Profile -> TP-LINK TL-HS110
make -j10

```

to flash stock openwrt kernel+userspace:

```
sudo tftpserve bin/targets/ar71xx/generic/lede-ar71xx-generic-tl-hs110-squashfs-sysupgrade.bin
```
in u-boot:
```
> erase 0x9f010000 0x9f3effff
> tftpboot
done
Bytes transferred = 3276804 (320004 hex)
> cp.b 0x81000000 0x9f010000 0x320004
```
note the last argument to cp.b should be the actual transferred image size


