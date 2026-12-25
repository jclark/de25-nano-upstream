# Fedora

[Overview](README.md) · Status as of 25 December 2026

The aim is for a stock Fedora AArch64 image to boot on a DE25-Nano as it comes from the factory,
with no custom image and nothing written to the board's flash.
**Nothing here has been requested from Fedora yet.**

## What has been tested

Fedora 45 Minimal has booted on a DE25-Nano from an SD card, through Fedora's own EFI loader and GRUB.
That used our kernel, our patched U-Boot and TF-A, and our flash image.
It did not use Fedora's kernel or initramfs.

Still to be tested:

- the same with the factory flash image and unpatched TF-A
- a kernel with Fedora's configuration plus the option below, and Fedora's initramfs

## What Fedora would need

| Package | Change | Depends on |
|---|---|---|
| [kernel](https://src.fedoraproject.org/rpms/kernel) | Enable `CONFIG_ARCH_INTEL_SOCFPGA` on arm64, with the clock, system manager and Ethernet drivers (`DWMAC_SOCFPGA`) that go with it, and ship the board's device tree | Linux 7.5, which has the device tree |
| [arm-trusted-firmware](https://src.fedoraproject.org/rpms/arm-trusted-firmware) | Build BL31 with `PLAT=agilex5 SOCFPGA_UART_CONFIG=1` | TF-A 2.16.0. The [TF-A patches](tf-a.md) should not be needed to boot, but this is not yet tested. |
| [uboot-tools](https://src.fedoraproject.org/rpms/uboot-tools) | Add `socfpga_agilex5_de25_nano` to the arm64 boards, and package its `u-boot.itb` | A U-Boot release with the board and the [fixes](u-boot.md). The board is expected in v2027.04. |
| [arm-image-installer](https://github.com/fedora-arm/arm-image-installer) | Add the board. It has to copy `u-boot.itb` to the first FAT partition. | The uboot-tools change |

The U-Boot fixes that Fedora needs are the ones [needed to boot with factory flash](u-boot.md#needed-to-boot-with-factory-flash).
The [SD host fix](linux.md#reliability) in Linux matters for reliability.

HDMI and other FPGA features are not needed for this. They can come later.
