# HALSPA - Hat Labs Spaghetti Board for PCB Testing

This repository contains the PCB design files of the HALSPA.
HALSPA is a board designed for creating PCB test fixtures. It acts as a
Raspberry Pi Pico 2 -powered functional glue between a device under test (DUT)
and test controllers running a Raspberry Pi.

## Fabrication

`prepare_assembly.sh` builds the panel and the JLCPCB fabrication and assembly
files. The Gerbers do not carry the stackup, so set it in the JLCPCB order:

- 4 layers, 1.6 mm, stackup **JLC04161H-7628**, impedance control on.
- The `Diff90ohm` netclass (USB D±, MHL± and USB_D±, routed on F.Cu over the
  In1.Cu ground plane) uses 0.2631 mm tracks with a 0.15 mm gap: 90 Ω
  differential on this stackup, from the JLCPCB impedance calculator. On another
  stackup the impedance is wrong; JLC04161H-3313 gives about 66 Ω.

The `JLCPCB_CORRECTION` values of bottom-side parts need a KiKit with
[yaqwsx/KiKit PR 953](https://github.com/yaqwsx/KiKit/pull/953), which applies
them in the component-side frame on both sides. KiKit 1.8.1 as released places
those parts 2×|Y| off, up to 48 mm.
