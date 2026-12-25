# U-Boot

[Overview](README.md) · [What the columns mean](README.md#status) · Status as of 25 December 2026

Support for the board is already in U-Boot's `next` branch, contributed by Altera and Terasic.
These patches fix problems found when using it.
All of them are on the integration branch [`de25-nano-mainline/next`](https://github.com/jclark/u-boot/tree/de25-nano-mainline/next).
On 24 December a build with all of them ran on a DE25-Nano, from the first stage in flash (the SPL) through to Linux.

The U-Boot in our APT repo is still Terasic's 2025.01 version, not upstream.
"No" there does not always mean that it has the problem, as some of these bugs are only in upstream U-Boot.

## Needed to boot with factory flash

These let an SD card with upstream U-Boot boot a distribution on a board as it comes from the factory.

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="agilex5-spl-handoff" href="https://github.com/jclark/u-boot/tree/agilex5-spl-handoff/next"><b>u-boot/agilex5-spl-handoff</b></a><br>configs: socfpga: Match the Terasic DE25-Nano SPL handoff</td>
<td>Not sent, ready</td>
<td>Yes, from Terasic</td>
<td>The SPL in flash passes on the size of the memory at a fixed address. Upstream U-Boot looks for it at a different address from the one that Terasic’s SPL uses.</td>
</tr>
<tr>
<td><a id="agilex-sd-dll" href="https://lore.kernel.org/u-boot/20261223113843.2638781-1-jjc@jclark.com/"><b>u-boot/agilex-sd-dll</b></a><br>arm: dts: socfpga: Fix the DE25-Nano SD DLL register selection</td>
<td>In review since 23 Dec</td>
<td>No</td>
<td>Some SD cards fail to initialise, because a timing value is written to the wrong register.</td>
</tr>
<tr>
<td><a id="mmc-uhs-disable" href="https://lore.kernel.org/u-boot/20261223113848.2638824-1-jjc@jclark.com/"><b>u-boot/mmc-uhs-disable</b></a><br>configs: socfpga: Disable UHS on the DE25-Nano</td>
<td>In review since 23 Dec</td>
<td>No</td>
<td>Reads from the SD card fail intermittently in the fast UHS modes, and the board often does not boot. Altera’s own configuration for the board turns these modes off too.</td>
</tr>
<tr>
<td><a id="socfpga-qspi-ownership" href="https://github.com/jclark/u-boot/tree/socfpga-qspi-ownership/next"><b>u-boot/socfpga-qspi-ownership</b></a><br>spi: cadence_qspi: Do not probe on SoC64 when the SDM owns QSPI</td>
<td>Not sent, ready</td>
<td>Earlier version</td>
<td>With the factory flash image, the Secure Device Manager (SDM) keeps the flash to itself. U-Boot crashes if it touches the flash controller. This makes U-Boot leave the controller alone.</td>
</tr>
<tr>
<td><a id="agilex5-efi-loader" href="https://github.com/jclark/u-boot/tree/agilex5-efi-loader/next"><b>u-boot/agilex5-efi-loader</b></a><br>configs: socfpga: Enable the EFI loader on the DE25-Nano</td>
<td>Not sent, ready</td>
<td>No</td>
<td>Fedora and many other distributions start through EFI, which is turned off for this board.</td>
</tr>
<tr>
<td><a id="socfpga-soc64-fdtfile" href="https://github.com/jclark/u-boot/tree/socfpga-soc64-fdtfile/next"><b>u-boot/socfpga-soc64-fdtfile</b></a><br>configs: socfpga: Export fdtfile for SoC64 and set it for DE25-Nano (2 patches)</td>
<td>Not sent, in progress</td>
<td>No</td>
<td>Tells U-Boot the name of the board’s device tree in Linux, so that it can find the one that a distribution installs.</td>
</tr>
<tr>
<td><a id="dwc-eth-xgmac-timeout" href="https://lore.kernel.org/u-boot/20261223112547.2638034-1-jjc@jclark.com/"><b>u-boot/dwc-eth-xgmac-timeout</b></a><br>net: dwc_eth_xgmac: Fix 100 ms timeout units</td>
<td>Accepted</td>
<td>No</td>
<td>Starting Linux through EFI stalled for 100 seconds, because a timeout meant to be 100 ms was 1000 times too long.</td>
</tr>
</table>

## Starting from an upstream SPL

These are for replacing the SPL in the board's flash as well.

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="agilex5-spl-sd" href="https://lore.kernel.org/u-boot/20261224115754.2810223-1-jjc@jclark.com/"><b>u-boot/agilex5-spl-sd</b></a><br>arm: socfpga: agilex5: Fix SPL boot from SD (2 patches)</td>
<td>In review since 24 Dec</td>
<td>No</td>
<td>An upstream SPL cannot load the rest of U-Boot from the SD card. The first patch connects the SD controller to its pins, and the second lets it load TF-A into secure memory.</td>
</tr>
<tr>
<td><a id="mmc-spl-uhs-disable" href="https://github.com/jclark/u-boot/tree/mmc-spl-uhs-disable/next"><b>u-boot/mmc-spl-uhs-disable</b></a><br>configs: socfpga: Disable UHS in SPL on the DE25-Nano</td>
<td>Not sent, ready</td>
<td>No</td>
<td>The same change as for U-Boot itself above, in the SPL. The two will be sent together as version 2.</td>
</tr>
</table>

## Flash access

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="cadence-qspi-phy-config" href="https://lore.kernel.org/u-boot/20261223113857.2638904-1-jjc@jclark.com/"><b>u-boot/cadence-qspi-phy-config</b></a><br>spi: cadence_qspi: Do not write the PHY register without a PHY</td>
<td>In review since 23 Dec</td>
<td>No</td>
<td>With a flash image that gives the SoC access to the flash, U-Boot crashes and resets the board. A recent change to the driver writes to a register that Agilex 5 does not have.</td>
</tr>
<tr>
<td><a id="socfpga-sdm-flash" href="https://github.com/jclark/u-boot/tree/socfpga-sdm-flash/next"><b>u-boot/socfpga-sdm-flash</b></a><br>mtd: Add a driver for QSPI flash owned by the SoC64 SDM</td>
<td>Not sent, in progress</td>
<td>Earlier version</td>
<td>Lets owners back up and update a factory board’s flash from U-Boot, without JTAG or Altera’s tools.</td>
</tr>
<tr>
<td><a id="socfpga-qspi-handoff" href="https://github.com/jclark/u-boot/tree/socfpga-qspi-handoff/next"><b>u-boot/socfpga-qspi-handoff</b></a><br>arm: socfpga: Enable QSPI for Linux on the DE25-Nano after SPL handoff</td>
<td>Not sent, in progress</td>
<td>Earlier version</td>
<td>Tells Linux when it can use the flash. Linux cannot find out for itself. It works together with a <a href="linux.md#fpga-and-flash">Linux patch</a>.</td>
</tr>
</table>

## Other fixes

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="de25-nano-hps-led" href="https://lore.kernel.org/u-boot/20261223113853.2638863-1-jjc@jclark.com/"><b>u-boot/de25-nano-hps-led</b></a><br>arm: dts: socfpga: Fix the DE25-Nano HPS LED wiring</td>
<td>In review since 23 Dec</td>
<td>Earlier version</td>
<td>The device tree described three LEDs of a different board. This describes the one that the DE25-Nano has.</td>
</tr>
<tr>
<td><a id="de25-nano-phy-address" href="https://github.com/jclark/u-boot/tree/de25-nano-phy-address/next"><b>u-boot/de25-nano-phy-address</b></a><br>arm: socfpga: Fix up the DE25-Nano Ethernet PHY address for Linux</td>
<td>TBD</td>
<td>Earlier version</td>
<td>On some resets the Ethernet PHY answers at address 0 instead of 1, and Linux has no network. U-Boot finds the PHY and tells Linux where it is. We have seen this on one of our two boards, and are gathering more evidence about the cause.</td>
</tr>
<tr>
<td><a id="gpt-partitions" href="https://github.com/jclark/u-boot/tree/gpt-partitions/next"><b>u-boot/gpt-partitions</b></a><br>configs: socfpga: Allow GPT partition tables on the DE25-Nano</td>
<td>Not sent, in progress</td>
<td>No</td>
<td>Lets U-Boot use SD cards partitioned with GPT as well as MBR.</td>
</tr>
<tr>
<td><a id="agilex5-bootargs" href="https://github.com/jclark/u-boot/tree/agilex5-bootargs/next"><b>u-boot/agilex5-bootargs</b></a><br>configs: socfpga: Drop the SoCDK boot arguments on the DE25-Nano</td>
<td>Not sent, in progress</td>
<td>No</td>
<td>The default kernel command line is for a different board, and uses only one CPU. Distributions normally replace it.</td>
</tr>
</table>
