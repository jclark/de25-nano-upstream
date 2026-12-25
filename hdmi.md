# HDMI

[Overview](README.md) · [What the columns mean](README.md#status) · Status as of 25 December 2026

The board's HDMI transmitter is wired to the FPGA, so HDMI needs a display controller in the FPGA design.
Ours has the register interface of Arm's HDLCD, so Linux runs it with drivers it already has:
`hdlcd` for the controller and `adv7511` for the transmitter. No new driver is needed.
The frame buffers are in the FPGA's own memory, so the display does not compete with Linux for the SoC's.

It supports progressive modes up to 1080p60, chosen from what the monitor reports.
In a test on a DE25-Nano, over 38,000 captured frames were compared with what was drawn, and every bit matched.

## Kernel patches

HDLCD could not be used with a transmitter like this one in Linux 7.4.
Two fixes by other developers, now merged, solve that. They are not on our integration branch yet.

<table>
<tr><th width="30%">Patch</th><th width="14%">Upstream</th><th width="10%">In our APT repo</th><th width="46%">What it does</th></tr>
<tr>
<td><a id="hdlcd-bridge" href="https://git.kernel.org/torvalds/c/2c8d0bf4de73"><b>kernel/hdlcd-bridge</b></a><br>drm/arm/hdlcd: Attach the output bridge directly<br><i>by Marek Szyprowski</i></td>
<td>Merged for v7.5</td>
<td>No</td>
<td>The HDLCD driver never started, because it waited for the transmitter’s driver to register in a way that <code>adv7511</code> does not.</td>
</tr>
<tr>
<td><a id="hdlcd-probe-error" href="https://git.kernel.org/torvalds/c/e388eae138aa"><b>kernel/hdlcd-probe-error</b></a><br>drm/hdlcd: Fix drm_atomic_helper_shutdown() on the probe error path<br><i>by Maxime Ripard</i></td>
<td>Merged for v7.5</td>
<td>No</td>
<td>Corrects the clean-up in the first patch for when the driver fails to start.</td>
</tr>
</table>

## FPGA design

The display controller is on the [`hdlcd` branch](https://github.com/jclark/de25-nano-debian/tree/hdlcd)
of de25-nano-debian, with its [documentation and test results](https://github.com/jclark/de25-nano-debian/blob/hdlcd/plan/hdlcd.md).
It is written to be reusable in other designs and has an AXI4 version.

It is not in a release yet. [Release v0.5](https://github.com/jclark/de25-nano-debian/releases/tag/v0.5) also has HDMI output,
but with an older fixed 1080p60 design that uses Linux's `simple-framebuffer`.
