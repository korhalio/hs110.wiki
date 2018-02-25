# bootloader

vendor bootloader does not work yet. the official instructions from tp-link are:
```
make PRODUCT_NAME=hs110v1_eu uboot_build
```

but the resulting uboot fails to bring up DRAM so the timings are probably wrong.

# kernel


openwrt doesn't support the hs110 and they're a very difficult upstream to work with, so we're maintaining a downstream fork for now. Archon only uses openwrt for the kernel anyway.

```
cd openwrt
make menuconfig
# Target Profile -> TP-LINK TL-HS110
make -j10

```