# DE25-Nano upstreaming

I have been working to get the [Terasic DE25-Nano](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1384) (Altera Agilex 5 SoC FPGA) well supported upstream, so that it can run mainline software and standard Linux distributions. This page tracks the status of that work across:

- [Linux kernel](#kernel) — device tree, reliability fixes, Ethernet PTP timing, flash access and HDMI
- [U-Boot](#u-boot) — SD card and EFI booting, flash access and replacing the first-stage loader (SPL)
- [TF-A](#tf-a) — Ethernet PTP clock selection and Secure Device Manager (SDM) fixes
- [openFPGALoader](#openfpgaloader) — booting the board over JTAG
- [Fedora](#fedora) — packaging changes needed for a stock Fedora image to boot on a board with its factory flash

This work is used by [de25-nano-debian](https://github.com/jclark/de25-nano-debian), which puts everything together into a convenient-to-use Debian image and APT repository that you can install now. Because much of the board's hardware is wired to the FPGA, making full use of it also needs an [FPGA image](#fpga-image); `de25-nano-debian` includes one built to work with these upstream drivers.

Patches listed below are by me unless marked otherwise.

## Kernel

The board's device tree is merged for Linux 7.5. All of the patches below except those marked "No" are on the [`de25-nano-mainline/v7.4`](https://github.com/jclark/linux/tree/de25-nano-mainline/v7.4) branch that the APT kernel is built from.

<table>
<thead valign="bottom">
<tr><th width="24%">Patch</th><th width="13%">Upstream status</th><th width="11%">In the APT repo</th><th width="52%">What it does</th></tr>
</thead>
<tbody valign="baseline">
<tr><th colspan="4" align="left">Needed to boot</th></tr>
<tr>
<td><a id="de25-nano-dts" href="https://lore.kernel.org/r/20261126-de25-nano-v2-0-02e43ba72681@gmail.com">kernel/de25-nano-dts</a><br>by Alexandra Østermark</td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>The device tree for the board. With it, a mainline kernel boots from the SD card, with Ethernet and a serial console. The series also gives Agilex 5 an interrupt for replies from the Secure Device Manager (SDM), which loads FPGA designs and reads the sensors.</td>
</tr>
<tr><th colspan="4" align="left">Reliability</th></tr>
<tr>
<td><a id="agilex5-sd-smmu" href="https://github.com/jclark/linux/tree/agilex5-sd-smmu/sd-bypass">kernel/agilex5-sd-smmu</a></td>
<td>Not yet sent: in progress</td>
<td>No</td>
<td>SD card transfers sometimes fail with an SMMU translation fault on a newly mapped page; retries usually hide this, but one board lost its root file system. The underlying hardware cause is unknown, so these patches work around it by making the SD host bypass SMMU translation. In a test designed to provoke the fault, it occurred in 7 of 20 boots without the patches and in none of 20 with them.</td>
</tr>
<tr>
<td><a id="stmmac-socfpga-sph-fragments" href="https://git.kernel.org/torvalds/c/aad22dd62f2e">kernel/stmmac-socfpga-sph-fragments</a></td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>Received IPv4 fragments were corrupted, which could corrupt downloads. This turns off the Ethernet feature that caused it.</td>
</tr>
<tr>
<td><a id="socfpga-hwmon-job-id" href="https://github.com/A-H-Technology/nixos-fpga/blob/HEAD/terasic/de25-nano/kernel/mainline/0006-hwmon-socfpga-keep-a-timed-out-request-s-job-ID-until-the-SDM-answers.patch">kernel/socfpga-hwmon-job-id</a><br>by Alexandra Østermark, from <a href="https://github.com/A-H-Technology/nixos-fpga">nixos-fpga</a></td>
<td>TBD</td>
<td>Yes</td>
<td>After one voltage or temperature reading timed out, every later reading returned the value of the previous sensor.</td>
</tr>
<tr><th colspan="4" align="left">Ethernet PTP clock</th></tr>
<tr>
<td><a id="stmmac-ptp-sys-offset-extended" href="https://git.kernel.org/torvalds/c/d7804253678e">kernel/stmmac-ptp-sys-offset-extended</a></td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>Lets programs compare the Ethernet clock with the system clock more accurately, using the <code>PTP_SYS_OFFSET_EXTENDED</code> ioctl.</td>
</tr>
<tr>
<td><a id="stmmac-supported-extts-flags" href="https://git.kernel.org/torvalds/c/b66fca408bf8">kernel/stmmac-supported-extts-flags</a></td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>The newer ioctl for requesting external timestamps, such as those of a PPS signal, was always rejected.</td>
</tr>
<tr>
<td><a id="stmmac-xgmac-perout-disable" href="https://git.kernel.org/torvalds/c/5b9348168b13">kernel/stmmac-xgmac-perout-disable</a></td>
<td>Released in v7.4</td>
<td>Yes</td>
<td>Turning off a PPS output left it producing about 15 pulses a second.</td>
</tr>
<tr>
<td><a id="stmmac-xgmac-extts" href="https://lore.kernel.org/r/cover.1797505982.git.jjc@jclark.com">kernel/stmmac-xgmac-extts</a><br>by Zxyan Zhu and me</td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>External timestamps could be requested but never arrived. With these patches the Ethernet clock can timestamp a PPS signal in hardware.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-ptp-aux-trig" href="https://lore.kernel.org/r/cover.1797033254.git.jjc@jclark.com">kernel/dwmac-socfpga-ptp-aux-trig</a></td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>Lets the signal to be timestamped come from the FPGA. The board needs this because its header pins are wired to the FPGA.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-ptp-clk-sel" href="https://git.kernel.org/torvalds/c/a303a0bfdc0a">kernel/dwmac-socfpga-ptp-clk-sel</a></td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>The device tree property for running the Ethernet clock from an FPGA clock had no effect on these SoCs. With it fixed, the clock can follow a 10 MHz reference. On Agilex 5 this also needs a <a href="#agilex5-tsn-global">TF-A patch</a>.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-crosststamp-atsns" href="https://git.kernel.org/torvalds/c/ae7f8a02ab65">kernel/dwmac-socfpga-crosststamp-atsns</a><br>by Zxyan Zhu</td>
<td>Merged for v7.5</td>
<td>Yes</td>
<td>Fixes races in hardware cross-timestamps, which read the Ethernet clock and the CPU counter at the same instant (<code>PTP_SYS_OFFSET_PRECISE</code>).</td>
</tr>
<tr>
<td><a id="stmmac-xgmac-perout-start" href="https://lore.kernel.org/r/20261217120421.1533890-1-jjc@jclark.com">kernel/stmmac-xgmac-perout-start</a></td>
<td>Accepted</td>
<td>Yes</td>
<td>PPS outputs 1 to 3 kept giving one pulse a second whatever was requested, and could not always be turned off.</td>
</tr>
<tr>
<td><a id="dwmac-socfpga-crosststamp-extts" href="https://github.com/jclark/linux/tree/dwmac-socfpga-crosststamp-extts/series">kernel/dwmac-socfpga-crosststamp-extts</a></td>
<td>Not yet sent: in progress</td>
<td>Yes</td>
<td>At present a cross-timestamp fails while external timestamps are in use. These patches let both work at once.</td>
</tr>
<tr><th colspan="4" align="left">FPGA and flash</th></tr>
<tr>
<td><a id="de25-nano-qspi" href="https://github.com/jclark/linux/tree/de25-nano-qspi/for-next">kernel/de25-nano-qspi</a></td>
<td>Not yet sent: in progress</td>
<td>Earlier version</td>
<td>Describes the boot flash, so that Linux can read and write it when the FPGA image gives the SoC access. It works together with a <a href="#socfpga-qspi-handoff">U-Boot patch</a>.</td>
</tr>
<tr>
<td><a id="of-configfs" href="https://github.com/jclark/linux/blob/de25-nano-mainline/v7.4/drivers/of/configfs.c">kernel/of-configfs</a><br>by Pantelis Antoniou, from Altera’s kernel</td>
<td>TBD</td>
<td>Yes</td>
<td>Lets Linux load an FPGA design while it is running, with an overlay that describes the new hardware. This has long been outside mainline.</td>
</tr>
<tr>
<td><a id="de25-nano-dtb-symbols" href="https://github.com/jclark/linux/blob/de25-nano-mainline/v7.4/arch/arm64/boot/dts/altera/Makefile">kernel/de25-nano-dtb-symbols</a></td>
<td>TBD</td>
<td>Yes</td>
<td>Lets U-Boot apply an overlay for the FPGA design before it starts Linux.</td>
</tr>
<tr><th colspan="4" align="left">HDMI, using the kernel’s HDLCD display driver</th></tr>
<tr>
<td><a id="hdlcd-bridge" href="https://git.kernel.org/torvalds/c/2c8d0bf4de73">kernel/hdlcd-bridge</a><br>by Marek Szyprowski</td>
<td>Merged for v7.5</td>
<td>No</td>
<td>The HDLCD driver never started, because it waited for the transmitter’s driver to register in a way that <code>adv7511</code> does not.</td>
</tr>
<tr>
<td><a id="hdlcd-probe-error" href="https://git.kernel.org/torvalds/c/e388eae138aa">kernel/hdlcd-probe-error</a><br>by Maxime Ripard</td>
<td>Merged for v7.5</td>
<td>No</td>
<td>Corrects the clean-up in the first patch for when the driver fails to start.</td>
</tr>
</tbody>
</table>

## U-Boot

U-Boot's `next` branch already has support for the board; the patches below fix the problems I ran into when using it, and are all collected on [`de25-nano-mainline/next`](https://github.com/jclark/u-boot/tree/de25-nano-mainline/next). The APT package still uses Terasic's U-Boot 2025.01 fork, which does not share all of these problems.

<table>
<thead valign="bottom">
<tr><th width="24%">Patch</th><th width="13%">Upstream status</th><th width="11%">In the APT repo</th><th width="52%">What it does</th></tr>
</thead>
<tbody valign="baseline">
<tr><th colspan="4" align="left">Needed to boot from an SD card with factory flash</th></tr>
<tr>
<td><a id="agilex5-spl-handoff" href="https://lore.kernel.org/u-boot/20261228112833.863272-1-jjc@jclark.com/">u-boot/agilex5-spl-handoff</a></td>
<td>Submitted on 2026-12-28</td>
<td>Yes, from Terasic</td>
<td>The SPL in flash passes on the size of the memory at a fixed address. Upstream U-Boot looks for it at a different address from the one that Terasic’s SPL uses.</td>
</tr>
<tr>
<td><a id="agilex-sd-dll" href="https://lore.kernel.org/u-boot/20261223113843.2638781-1-jjc@jclark.com/">u-boot/agilex-sd-dll</a></td>
<td>Submitted on 2026-12-23</td>
<td>No</td>
<td>Some SD cards fail to initialise, because a timing value is written to the wrong register.</td>
</tr>
<tr>
<td><a id="mmc-uhs-disable" href="https://lore.kernel.org/u-boot/20261226095253.3047698-1-jjc@jclark.com/">u-boot/mmc-uhs-disable</a></td>
<td>Submitted on 2026-12-26</td>
<td>No</td>
<td>Reads from the SD card fail intermittently in the fast UHS modes, and the board often does not boot. Altera’s own configuration for the board turns these modes off too.</td>
</tr>
<tr>
<td><a id="socfpga-qspi-ownership" href="https://lore.kernel.org/u-boot/20261228112828.863246-1-jjc@jclark.com/">u-boot/socfpga-qspi-ownership</a></td>
<td>Submitted on 2026-12-28</td>
<td>Earlier version</td>
<td>With the factory flash image, the Secure Device Manager (SDM) keeps exclusive ownership of the flash, causing U-Boot to crash if it touches the flash controller. This makes U-Boot leave the controller alone.</td>
</tr>
<tr>
<td><a id="agilex5-efi-loader" href="https://lore.kernel.org/u-boot/20261228112837.863300-1-jjc@jclark.com/">u-boot/agilex5-efi-loader</a></td>
<td>Submitted on 2026-12-28</td>
<td>No</td>
<td>Fedora and many other distributions start through EFI, which is turned off for this board.</td>
</tr>
<tr>
<td><a id="socfpga-soc64-fdtfile" href="https://github.com/jclark/u-boot/tree/socfpga-soc64-fdtfile/next">u-boot/socfpga-soc64-fdtfile</a></td>
<td>Not yet sent: ready</td>
<td>No</td>
<td>Tells U-Boot the name of the board’s device tree in Linux, so that it can find the one that a distribution installs.</td>
</tr>
<tr>
<td><a id="dwc-eth-xgmac-timeout" href="https://lore.kernel.org/u-boot/20261223112547.2638034-1-jjc@jclark.com/">u-boot/dwc-eth-xgmac-timeout</a></td>
<td>Accepted</td>
<td>No</td>
<td>Starting Linux through EFI stalled for 100 seconds, because a timeout meant to be 100 ms was 1000 times too long.</td>
</tr>
<tr><th colspan="4" align="left">Needed to replace the first-stage loader (SPL) in flash as well</th></tr>
<tr>
<td><a id="agilex5-spl-sd" href="https://lore.kernel.org/u-boot/20261224115754.2810223-1-jjc@jclark.com/">u-boot/agilex5-spl-sd</a></td>
<td>Submitted on 2026-12-24</td>
<td>No</td>
<td>An upstream SPL cannot load the rest of U-Boot from the SD card. The first patch connects the SD controller to its pins, and the second lets it load TF-A into secure memory.</td>
</tr>
<tr>
<td><a id="mmc-spl-uhs-disable" href="https://lore.kernel.org/u-boot/20261226095253.3047698-1-jjc@jclark.com/">u-boot/mmc-spl-uhs-disable</a></td>
<td>Submitted on 2026-12-26</td>
<td>No</td>
<td>The same change as for U-Boot itself above, in the SPL. The two were sent together as version 2.</td>
</tr>
<tr><th colspan="4" align="left">Flash access</th></tr>
<tr>
<td><a id="cadence-qspi-phy-config" href="https://lore.kernel.org/u-boot/20261223113857.2638904-1-jjc@jclark.com/">u-boot/cadence-qspi-phy-config</a></td>
<td>Submitted on 2026-12-23</td>
<td>No</td>
<td>With a flash image that gives the SoC access to the flash, U-Boot crashes and resets the board because a recent driver change writes to a register that Agilex 5 does not have.</td>
</tr>
<tr>
<td><a id="socfpga-sdm-flash" href="https://github.com/jclark/u-boot/tree/socfpga-sdm-flash/next">u-boot/socfpga-sdm-flash</a></td>
<td>Not yet sent: ready</td>
<td>Earlier version</td>
<td>Lets owners back up and update a factory board’s flash from U-Boot, without JTAG or Altera’s tools.</td>
</tr>
<tr>
<td><a id="socfpga-qspi-handoff" href="https://github.com/jclark/u-boot/tree/socfpga-qspi-handoff/next">u-boot/socfpga-qspi-handoff</a></td>
<td>Not yet sent: in progress</td>
<td>Earlier version</td>
<td>Tells Linux when it is allowed to use the flash—something Linux cannot determine on its own—working together with the matching <a href="#de25-nano-qspi">Linux patch</a>.</td>
</tr>
<tr><th colspan="4" align="left">Other fixes</th></tr>
<tr>
<td><a id="de25-nano-hps-led" href="https://lore.kernel.org/u-boot/20261223113853.2638863-1-jjc@jclark.com/">u-boot/de25-nano-hps-led</a></td>
<td>Submitted on 2026-12-23</td>
<td>Earlier version</td>
<td>Replaces the three LEDs copied from another board’s device tree with the single LED that the DE25-Nano actually has.</td>
</tr>
<tr>
<td><a id="de25-nano-phy-address" href="https://github.com/jclark/u-boot/tree/de25-nano-phy-address/next">u-boot/de25-nano-phy-address</a></td>
<td>TBD</td>
<td>Earlier version</td>
<td>On some resets the Ethernet PHY answers at address 0 instead of 1, and Linux has no network. U-Boot finds the PHY and tells Linux where it is. I have seen this on one of my two boards, and am gathering more evidence about the cause.</td>
</tr>
<tr>
<td><a id="gpt-partitions" href="https://github.com/jclark/u-boot/tree/gpt-partitions/next">u-boot/gpt-partitions</a></td>
<td>Not yet sent: in progress</td>
<td>No</td>
<td>Lets U-Boot use SD cards partitioned with GPT as well as MBR.</td>
</tr>
<tr>
<td><a id="agilex5-bootargs" href="https://github.com/jclark/u-boot/tree/agilex5-bootargs/next">u-boot/agilex5-bootargs</a></td>
<td>Not yet sent: in progress</td>
<td>No</td>
<td>The default kernel command line is for a different board, and uses only one CPU. Distributions normally replace it.</td>
</tr>
</tbody>
</table>

## TF-A

Upstream v2.16.0 can be built for the board with `PLAT=agilex5 SOCFPGA_UART_CONFIG=1`. None of the four patches below should be needed just to boot, though I have only tested v2.16.0 with them applied so far; the APT package still uses Altera's 2.15.0 branch.

<table>
<thead valign="bottom">
<tr><th width="24%">Patch</th><th width="13%">Upstream status</th><th width="11%">In the APT repo</th><th width="52%">What it does</th></tr>
</thead>
<tbody valign="baseline">
<tr>
<td><a id="agilex5-tsn-global" href="https://review.trustedfirmware.org/c/TF-A/trusted-firmware-a/+/57900">tf-a/agilex5-tsn-global</a></td>
<td>Submitted on 2026-12-13</td>
<td>Yes</td>
<td>Lets Linux choose the FPGA as the source of the Ethernet PTP clock, so that the clock can follow a 10 MHz reference. The matching <a href="#dwmac-socfpga-ptp-clk-sel">Linux patch</a> is merged.</td>
</tr>
<tr>
<td><a id="cmd-desc-wrap" href="https://github.com/jclark/de25-nano-debian/blob/v0.5/u-boot/tf-a-cmd-desc-wrap.patch">tf-a/cmd-desc-wrap</a><br>by <a href="https://github.com/A-H-Technology/nixos-fpga">nixos-fpga</a></td>
<td>TBD</td>
<td>Yes</td>
<td>When Linux reads the sensors while an FPGA design is being loaded, TF-A can stop finding free slots in its queue, causing all subsequent SDM requests to fail until reset.</td>
</tr>
<tr>
<td><a id="async-poll-pending" href="https://github.com/altera-fpga/arm-trusted-firmware/commit/6152b407e420">tf-a/async-poll-pending</a><br>by Tze Yee Ng, Altera</td>
<td>TBD</td>
<td>Yes, from Altera</td>
<td>If the SDM has not answered yet, TF-A reports an error to Linux instead of saying so, and the sensor reading fails.</td>
</tr>
<tr>
<td><a id="doorbell-race" href="https://github.com/altera-fpga/arm-trusted-firmware/commit/8449fe93cd15">tf-a/doorbell-race</a><br>by Jit Loon Lim, Altera</td>
<td>TBD</td>
<td>Yes, from Altera</td>
<td>Fixes a race in which a request to the SDM could time out or lose its reply.</td>
</tr>
</tbody>
</table>

## openFPGALoader

[openFPGALoader](https://github.com/trabucayre/openFPGALoader) is an open source tool for programming FPGAs. With the patches below, it can boot the board over JTAG through the onboard USB-Blaster III, without Quartus and without writing to flash. [Issue 799](https://github.com/trabucayre/openFPGALoader/issues/799) describes the work, and all the patches are collected on [`de25-test`](https://github.com/jclark/openFPGALoader/tree/de25-test).

<table>
<thead valign="bottom">
<tr><th width="24%">Patch</th><th width="13%">Upstream status</th><th width="63%">What it does</th></tr>
</thead>
<tbody valign="baseline">
<tr><th colspan="3" align="left">Needed to boot the board over JTAG</th></tr>
<tr>
<td><a id="de25nano" href="https://github.com/trabucayre/openFPGALoader/pull/800">openfpgaloader/de25nano</a></td>
<td>Submitted on 2026-12-26</td>
<td>Adds the board, its onboard USB-Blaster III and its FPGA, so that <code>-b de25nano</code> works.</td>
</tr>
<tr>
<td><a id="agilex-rescan" href="https://github.com/trabucayre/openFPGALoader/pull/801">openfpgaloader/agilex-rescan</a></td>
<td>Submitted on 2026-12-26</td>
<td>The Arm debug port can disappear from the JTAG chain when configuration starts, which changes the length of the chain. This scans the chain again.</td>
</tr>
<tr>
<td><a id="agilex-timeout" href="https://github.com/trabucayre/openFPGALoader/pull/802">openfpgaloader/agilex-timeout</a></td>
<td>Submitted on 2026-12-26</td>
<td>Loading an image gives up too early, because the limit on waiting for the Secure Device Manager (SDM) is a number of polls instead of a time.</td>
</tr>
<tr><th colspan="3" align="left">Other fixes</th></tr>
<tr>
<td><a id="agilex-flow-width" href="https://github.com/trabucayre/openFPGALoader/pull/803">openfpgaloader/agilex-flow-width</a></td>
<td>Submitted on 2026-12-26</td>
<td>The first flow control request is 3 bits too short, so it is misaligned.</td>
</tr>
<tr>
<td><a id="agilex-verbose" href="https://github.com/trabucayre/openFPGALoader/pull/804">openfpgaloader/agilex-verbose</a></td>
<td>Submitted on 2026-12-26</td>
<td>With the verbose option, the bits of each byte in the image are reversed.</td>
</tr>
<tr>
<td><a id="agilex-program-error" href="https://github.com/trabucayre/openFPGALoader/pull/805">openfpgaloader/agilex-program-error</a></td>
<td>Submitted on 2026-12-26</td>
<td>The command reports success even when programming has failed.</td>
</tr>
<tr>
<td><a id="agilex-poll-tdi" href="https://github.com/trabucayre/openFPGALoader/pull/806">openfpgaloader/agilex-poll-tdi</a></td>
<td>Submitted on 2026-12-26</td>
<td>Programming through the <code>remote-bitbang</code> interface crashes with a null pointer.</td>
</tr>
</tbody>
</table>

## Fedora

The goal is for a stock Fedora image to boot on a board with its factory flash. So far, Fedora 45 Minimal boots from an SD card via its own EFI loader and GRUB using my kernel, U-Boot, TF-A and flash image, though I have not yet tested it with the factory flash or Fedora's kernel configuration. Nothing has been requested from Fedora yet.

<table>
<thead valign="bottom">
<tr><th width="24%">Package</th><th width="48%">Change needed</th><th width="28%">Depends on</th></tr>
</thead>
<tbody valign="baseline">
<tr>
<td><a href="https://src.fedoraproject.org/rpms/kernel">kernel</a></td>
<td>Enable <code>CONFIG_ARCH_INTEL_SOCFPGA</code> and <code>CONFIG_GPIO_ALTERA</code> (for HDLCD) on arm64</td>
<td>Linux 7.5</td>
</tr>
<tr>
<td><a href="https://src.fedoraproject.org/rpms/arm-trusted-firmware">arm-trusted-firmware</a></td>
<td>Build BL31 for the board, with the options <a href="#tf-a">above</a></td>
<td>TF-A 2.16.0</td>
</tr>
<tr>
<td><a href="https://src.fedoraproject.org/rpms/uboot-tools">uboot-tools</a></td>
<td>Build <code>socfpga_agilex5_de25_nano</code> and package its <code>u-boot.itb</code></td>
<td>A U-Boot release with the board, expected to be v2027.04, and the first group of <a href="#u-boot">U-Boot patches</a></td>
</tr>
<tr>
<td><a href="https://github.com/fedora-arm/arm-image-installer">arm-image-installer</a></td>
<td>Add the board, copying <code>u-boot.itb</code> to the first FAT partition</td>
<td>uboot-tools</td>
</tr>
</tbody>
</table>

## FPGA image

Much of the board's hardware is wired to the FPGA, so Linux needs an FPGA design to use it.
[My image](https://github.com/jclark/de25-nano-debian/blob/main/fpga/README.md) is based on Altera's
[baseline design](https://github.com/altera-fpga/agilex5-ed-hps-baseline) for the board, and adds:

- UART, I2C and PPS signals on the 40-pin GPIO headers
- fan control
- an Ethernet PTP clock that can follow a 10 MHz reference on a header pin
- HDMI at a fixed 1080p60

To replace the fixed-1080p60 HDMI output, I have implemented an Arm HDLCD-compatible display controller on the [`hdlcd` branch](https://github.com/jclark/de25-nano-debian/blob/hdlcd/plan/hdlcd.md). It uses the kernel's existing HDLCD driver, selects a display mode supported by the monitor up to 1080p60 and keeps its frame buffers in the FPGA's own memory; it works on the board, though it is not in a release yet.
