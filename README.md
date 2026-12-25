# DE25-Nano upstream support

The [Terasic DE25-Nano](https://www.terasic.com.tw/) is a board with an Altera Agilex 5 SoC FPGA.
The goal is for it to run on unmodified upstream Linux, U-Boot and TF-A,
so that ordinary distributions such as Fedora and Debian can support it.

The work comes from [de25-nano-debian](https://github.com/jclark/de25-nano-debian),
a Debian system for the board that you can install today.
It includes an [FPGA image](fpga.md) that gives Linux the board's GPIO header signals, fan controller and HDMI,
and it is where most of these patches are in use.

This repository tracks the patches that upstream support needs: what each one fixes, where it came from,
whether it has been sent and what happened to it, and which branch or package has it now.
It has links only. The patches themselves are on the branches and mailing lists.

Status as of 25 December 2026.

| Page | Summary |
|---|---|
| [Linux](linux.md) | The board's device tree is in mainline for v7.5, with most of the Ethernet PTP fixes. An SD card fix and a flash node have not been sent. |
| [U-Boot](u-boot.md) | The board is supported in U-Boot's `next` branch. Seven patches have been sent, one of them accepted. Eleven have not been sent. |
| [TF-A](tf-a.md) | Upstream v2.16.0 has run on the board with four patches. One is in review. The other three, two of them Altera's own, have not been sent upstream. |
| [FPGA image](fpga.md) | A design that connects the board's hardware to Linux, built from source and released with the Debian system. |
| [HDMI](hdmi.md) | An FPGA display controller that works with Linux's existing drivers. The two kernel fixes it needs are in mainline for v7.5. |
| [Fedora](fedora.md) | Fedora 45 Minimal has booted with our kernel. Lists what Fedora would need to enable. Nothing has been requested yet. |

## Status

Each patch, or series of patches, has a permanent name, such as `u-boot/agilex-sd-dll`.
The name links to the best place to see it: the commit or posting if it has been sent, otherwise our branch.

**Upstream** says how far a patch has got:

| | |
|---|---|
| Released in ... | In a release of the upstream project |
| Merged for ... | In the project's main tree, for that release |
| Accepted | In a maintainer's tree, on its way to the main tree |
| In review | Posted, waiting for review or to be applied |
| Not sent | *Ready* to be posted, or still *in progress* |
| TBD | How, or whether, to take it upstream has not been decided |

**In our APT repo** says whether the packages that a board running
[our Debian system](https://github.com/jclark/de25-nano-debian) gets from `apt` have the patch.

Patches are by James Clark unless the table says otherwise.

## Where to get it

| | Upstream base | Has |
|---|---|---|
| Linux integration branch [`de25-nano-mainline/v7.4`](https://github.com/jclark/linux/tree/de25-nano-mainline/v7.4) | Linux 7.4 | The Linux patches, as marked on the [Linux page](linux.md) |
| U-Boot integration branch [`de25-nano-mainline/next`](https://github.com/jclark/u-boot/tree/de25-nano-mainline/next) | U-Boot `next` | All 18 U-Boot patches |
| APT repo and SD card image, [de25-nano-debian v0.5](https://github.com/jclark/de25-nano-debian/releases/tag/v0.5) | See below | A working system, with source and build scripts |

The kernel in the APT repo is built from the Linux integration branch.
The U-Boot there is not yet built from upstream:
it is Terasic's U-Boot 2025.01 and Altera's TF-A 2.15.0, with a few patches added.

## People

James Clark ([jclark](https://github.com/jclark)) maintains this repository.
Alexandra Østermark wrote the board's Linux device tree.
Some fixes come from [nixos-fpga](https://github.com/A-H-Technology/nixos-fpga), which runs NixOS on this board.

The work is done with AI assistance, under James's supervision.
