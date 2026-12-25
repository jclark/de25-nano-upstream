# TF-A

[Overview](README.md) · [What the columns mean](README.md#status) · Status as of 25 December 2026

This board uses only BL31 from TF-A.
Upstream v2.16.0 is the first release whose Agilex 5 build can use the board's console, UART1.
Build it with `PLAT=agilex5 SOCFPGA_UART_CONFIG=1`.
We have run v2.16.0 on a DE25-Nano with the four patches below.
They should not be needed just to boot, but we have not yet tested it on the board without them.

The TF-A in our APT repo is part of the U-Boot package.
It is Altera's 2.15.0 branch, not upstream, with the first two patches added.
There is no TF-A integration branch.

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="agilex5-tsn-global" href="https://review.trustedfirmware.org/c/TF-A/trusted-firmware-a/+/57900"><b>tf-a/agilex5-tsn-global</b></a><br>fix(intel): allow TSN_GLOBAL access on Agilex 5</td>
<td>In review since 13 Dec</td>
<td>Yes</td>
<td>Lets Linux choose the FPGA as the source of the Ethernet PTP clock, so that the clock can follow a 10 MHz reference. The matching <a href="linux.md#ethernet-ptp-clock">Linux patch</a> is merged.</td>
</tr>
<tr>
<td><a id="cmd-desc-wrap" href="https://github.com/jclark/de25-nano-debian/blob/v0.5/u-boot/tf-a-cmd-desc-wrap.patch"><b>tf-a/cmd-desc-wrap</b></a><br>fix(intel): wrap the SiP V3 command descriptor search<br><i>by <a href="https://github.com/A-H-Technology/nixos-fpga">nixos-fpga</a></i></td>
<td>TBD</td>
<td>Yes</td>
<td>When Linux reads the sensors while an FPGA design is being loaded, requests to the SDM can all start to fail until the next reset. TF-A stops finding free slots in its queue.</td>
</tr>
<tr>
<td><a id="async-poll-pending" href="https://github.com/altera-fpga/arm-trusted-firmware/commit/6152b407e420"><b>tf-a/async-poll-pending</b></a><br>fix(intel &amp; altera): return NO_RESPONSE for SiP V3 async poll when SDM is not ready<br><i>by Tze Yee Ng, Altera</i></td>
<td>TBD</td>
<td>Yes, from Altera</td>
<td>If the SDM has not answered yet, TF-A reports an error to Linux instead of saying so, and the sensor reading fails.</td>
</tr>
<tr>
<td><a id="doorbell-race" href="https://github.com/altera-fpga/arm-trusted-firmware/commit/8449fe93cd15"><b>tf-a/doorbell-race</b></a><br>fix(intel): fix doorbell race with async IRQ response path<br><i>by Jit Loon Lim, Altera</i></td>
<td>TBD</td>
<td>Yes, from Altera</td>
<td>Fixes a race in which a request to the SDM could time out or lose its reply.</td>
</tr>
</table>

The Secure Device Manager (SDM) is the part of the chip that loads FPGA designs and reads the voltage and temperature sensors.
