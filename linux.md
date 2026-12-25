# Linux

[Overview](README.md) · [What the columns mean](README.md#status) · Status as of 25 December 2026

The kernel in our APT repo is built from the integration branch
[`de25-nano-mainline/v7.4`](https://github.com/jclark/linux/tree/de25-nano-mainline/v7.4), which is Linux 7.4 plus patches, so the two always match.

## Needed to boot

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="de25-nano-dts" href="https://lore.kernel.org/r/20261126-de25-nano-v2-0-02e43ba72681@gmail.com"><b>kernel/de25-nano-dts</b></a><br>arm64: dts: socfpga: agilex5: add support for Terasic DE25-Nano (3 patches)<br><i>by Alexandra Østermark</i></td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>The device tree for the board. With it, a mainline kernel boots from the SD card, with Ethernet and a serial console. The series also gives Agilex 5 an interrupt for replies from the Secure Device Manager (SDM), which loads FPGA designs and reads the sensors.</td>
</tr>
</table>

## Reliability

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="agilex5-sd-smmu" href="https://github.com/jclark/linux/tree/agilex5-sd-smmu/sd-bypass"><b>kernel/agilex5-sd-smmu</b></a><br>iommu/arm-smmu-v3: Bypass translation for the SD host on Agilex 5 (2 patches)</td>
<td>Not sent, in progress</td>
<td>No</td>
<td>SD card transfers sometimes fail with an SMMU translation fault on a page that Linux has just mapped. A retry usually hides it, but one board lost its root file system. The cause in the hardware is not known. These patches avoid the fault by making the SD host bypass translation. In a test designed to provoke the fault, it occurred in 7 of 20 boots without them and in none of 20 with them.</td>
</tr>
<tr>
<td><a id="stmmac-socfpga-sph-fragments" href="https://git.kernel.org/torvalds/c/aad22dd62f2e"><b>kernel/stmmac-socfpga-sph-fragments</b></a><br>net: stmmac: dwmac-socfpga: disable split header on Agilex 5</td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>Received IPv4 fragments were corrupted, which could corrupt downloads. This turns off the Ethernet feature that caused it.</td>
</tr>
<tr>
<td><a id="socfpga-hwmon-job-id" href="https://github.com/A-H-Technology/nixos-fpga/blob/HEAD/terasic/de25-nano/kernel/mainline/0006-hwmon-socfpga-keep-a-timed-out-request-s-job-ID-until-the-SDM-answers.patch"><b>kernel/socfpga-hwmon-job-id</b></a><br>hwmon: (socfpga) keep a timed-out request’s job ID until the SDM answers<br><i>by Alexandra Østermark, from <a href="https://github.com/A-H-Technology/nixos-fpga">nixos-fpga</a></i></td>
<td>TBD</td>
<td>Yes</td>
<td>After one voltage or temperature reading timed out, every later reading returned the value of the previous sensor.</td>
</tr>
</table>

## Ethernet PTP clock

These are for the `stmmac` driver. Several also help other Agilex 5 boards or other SoCs.

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="stmmac-ptp-sys-offset-extended" href="https://git.kernel.org/torvalds/c/d7804253678e"><b>kernel/stmmac-ptp-sys-offset-extended</b></a><br>net: stmmac: ptp: switch to gettimex64() interface</td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>Lets programs compare the Ethernet clock with the system clock more accurately, using the <code>PTP_SYS_OFFSET_EXTENDED</code> ioctl.</td>
</tr>
<tr>
<td><a id="stmmac-supported-extts-flags" href="https://git.kernel.org/torvalds/c/b66fca408bf8"><b>kernel/stmmac-supported-extts-flags</b></a><br>net: stmmac: ptp: fix support for PTP_EXTTS_REQUEST2 ioctl</td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>The newer ioctl for requesting external timestamps, such as those of a PPS signal, was always rejected.</td>
</tr>
<tr>
<td><a id="stmmac-xgmac-perout-disable" href="https://git.kernel.org/torvalds/c/5b9348168b13"><b>kernel/stmmac-xgmac-perout-disable</b></a><br>net: stmmac: xgmac: fix disabling flexible PPS output</td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>Turning off a PPS output left it producing about 15 pulses a second.</td>
</tr>
<tr>
<td><a id="stmmac-xgmac-extts" href="https://lore.kernel.org/r/cover.1797505982.git.jjc@jclark.com"><b>kernel/stmmac-xgmac-extts</b></a><br>net: stmmac: xgmac: deliver external timestamp events (3 patches)<br><i>by James Clark and Zxyan Zhu</i></td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>External timestamps could be requested but never arrived. With these patches the Ethernet clock can timestamp a PPS signal in hardware.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-ptp-aux-trig" href="https://lore.kernel.org/r/cover.1797033254.git.jjc@jclark.com"><b>kernel/dwmac-socfpga-ptp-aux-trig</b></a><br>net: stmmac: dwmac-socfpga: route the auxiliary snapshot trigger from the FPGA (2 patches)</td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>Lets the signal to be timestamped come from the FPGA. The board needs this because its header pins are wired to the FPGA.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-ptp-clk-sel" href="https://git.kernel.org/torvalds/c/a303a0bfdc0a"><b>kernel/dwmac-socfpga-ptp-clk-sel</b></a><br>net: stmmac: dwmac-socfpga: fix FPGA PTP clock select on Arria 10 and later</td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>The device tree property for running the Ethernet clock from an FPGA clock had no effect on these SoCs. With it fixed, the clock can follow a 10 MHz reference. On Agilex 5 this also needs a <a href="tf-a.md">TF-A patch</a>.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-crosststamp-atsns" href="https://git.kernel.org/torvalds/c/ae7f8a02ab65"><b>kernel/dwmac-socfpga-crosststamp-atsns</b></a><br>net: stmmac: dwmac-socfpga: complete cross-timestamp on ATSNS<br><i>by Zxyan Zhu</i></td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>Fixes races in hardware cross-timestamps, which read the Ethernet clock and the CPU counter at the same instant (<code>PTP_SYS_OFFSET_PRECISE</code>).</td>
</tr>
<tr>
<td><a id="stmmac-xgmac-perout-start" href="https://lore.kernel.org/r/20261217120421.1533890-1-jjc@jclark.com"><b>kernel/stmmac-xgmac-perout-start</b></a><br>net: stmmac: xgmac: fix flexible PPS outputs 1-3 before core 3.20 (2 patches)</td>
<td>Accepted</td>
<td>Yes</td>
<td>PPS outputs 1 to 3 kept giving one pulse a second whatever was requested, and could not always be turned off.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-crosststamp-extts" href="https://github.com/jclark/linux/tree/dwmac-socfpga-crosststamp-extts/series"><b>kernel/dwmac-socfpga-crosststamp-extts</b></a><br>net: stmmac: dwmac-socfpga: allow cross-timestamps with external timestamps on (2 patches)</td>
<td>Not sent, in progress</td>
<td>Yes</td>
<td>At present a cross-timestamp fails while external timestamps are in use. These patches let both work at once.</td>
</tr>
</table>

## FPGA and flash

The kernel fixes for HDMI are on the [HDMI page](hdmi.md).

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="de25-nano-qspi" href="https://github.com/jclark/linux/tree/de25-nano-qspi/for-next"><b>kernel/de25-nano-qspi</b></a><br>arm64: dts: socfpga: agilex5: add QSPI flash node for DE25-Nano</td>
<td>Not sent, in progress</td>
<td>Earlier version</td>
<td>Describes the boot flash, so that Linux can read and write it when the FPGA image gives the SoC access. It works together with a <a href="u-boot.md#flash-access">U-Boot patch</a>.</td>
</tr>
<tr>
<td><a id="of-configfs" href="https://github.com/jclark/linux/blob/de25-nano-mainline/v7.4/drivers/of/configfs.c"><b>kernel/of-configfs</b></a><br>OF: DT-Overlay configfs interface<br><i>by Pantelis Antoniou, from Altera’s kernel</i></td>
<td>TBD</td>
<td>Yes</td>
<td>Lets Linux load an FPGA design while it is running, with an overlay that describes the new hardware. This has long been outside mainline.</td>
</tr>
<tr>
<td><a id="de25-nano-dtb-symbols" href="https://github.com/jclark/linux/blob/de25-nano-mainline/v7.4/arch/arm64/boot/dts/altera/Makefile"><b>kernel/de25-nano-dtb-symbols</b></a><br>arm64: dts: socfpga: de25-nano: build the dtb with symbols</td>
<td>TBD</td>
<td>Yes</td>
<td>Lets U-Boot apply an overlay for the FPGA design before it starts Linux.</td>
</tr>
</table>
