# Retired: SigmaStar is built in OpenIPC/u-boot

This repository is archived. U-Boot for SigmaStar's Infinity6, 6B0, 6E and 6C
SoCs is now built from the same tree as every other SoC OpenIPC supports: the
`openipc-sigmastar` branch of
[OpenIPC/u-boot](https://github.com/OpenIPC/u-boot/tree/openipc-sigmastar),
with its CI on the `openipc` branch. Its NOR builds for the SoCs openipc.org
installs (SSC325, SSC333, SSC335, SSC335DE, SSC337, SSC337DE, SSC30KD,
SSC30KQ, SSC338Q, SSC377, SSC377D, SSC377DE, SSC377QE, SSC378DE, SSC378QE)
replace this repository's as `u-boot-<soc>-nor.bin` in the
[OpenIPC/firmware `latest`](https://github.com/OpenIPC/firmware/releases/tag/latest)
release; they find the flash layout at boot, fixed slots or the split NOR
image (OpenIPC/u-boot#186).

The SPI NAND images this repository built, `u-boot-ssc30kq-nand.bin`,
`u-boot-ssc325de-nand.bin`, `u-boot-ssc337de-nand.bin` and
`u-boot-ssc338q-nand.bin`, stay on `latest` as they are: OpenIPC/u-boot's
NAND images use another layout, and OpenIPC/firmware's NAND packages are
built for this one. Cameras in the field run them. They are no longer
rebuilt.

The history here stays readable for reference.
