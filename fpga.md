# FPGA image

[Overview](README.md) · Status as of 25 December 2026

Much of the DE25-Nano's hardware is wired to the FPGA, not to the SoC,
so Linux can only use it with a suitable FPGA design.
[de25-nano-debian](https://github.com/jclark/de25-nano-debian) has one,
with its [source and documentation](https://github.com/jclark/de25-nano-debian/blob/main/fpga/README.md).
It starts from Altera's [HPS baseline design](https://github.com/altera-fpga/agilex5-ed-hps-baseline) for the board and adds:

- UART, I2C and PPS signals on the 40-pin GPIO headers
- the fan controller
- HDMI output, now being moved to a [display controller that Linux already supports](hdmi.md)
- an Ethernet PTP clock that can be driven from a 10 MHz reference on a header pin
- a device tree overlay that describes the added hardware to Linux

Other designs can be [built on top of it](https://github.com/jclark/de25-nano-debian/blob/main/fpga/README.md#building-on-this-design).

The image is in two parts. A small one in the board's flash starts the SoC,
and the FPGA core is loaded from the SD card.
Both are packaged for Debian, so `apt` can update them.
[Release v0.5](https://github.com/jclark/de25-nano-debian/releases/tag/v0.5) has ready-built images,
which can be installed without Altera's tools.

## What it needs from upstream

| Feature | Needs |
|---|---|
| PPS signals timestamped by the Ethernet PTP clock | [Linux patches](linux.md#ethernet-ptp-clock), in mainline for v7.5 |
| PTP clock driven from a 10 MHz reference | A Linux patch, in mainline for v7.5, and a [TF-A patch](tf-a.md), in review |
| HDMI through the kernel's display drivers | [Two Linux patches](hdmi.md#kernel-patches), in mainline for v7.5 |
| Writing a factory board's flash from U-Boot | A [U-Boot patch](u-boot.md#flash-access), not sent |

The board boots to Linux with Terasic's factory flash image too. This design is for using the rest of the hardware.
