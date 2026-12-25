# Goal
A digital readout for my dad's lathe: caliper positions on a display, zero/offset by buttons and encoder. v3 replaces the working hand-soldered Arduino v1 with a single RP2040 board.

# Parts
- Main board: `lathecontrol_v3.kicad_pro`, 4-layer board, schematic unfinished, to be ordered later
- Display: 4.0" 480x320 SPI module with touch (ILI9488, XPT2046), 14-pin header, AliExpress 1005003033828159. H1-H4 follow it; the board extends 12 mm to its left for connectors.
- Caliper sockets J9-J12: flat through-hole USB-A, C456018 (extended part, approved), on the bottom edge.

# Notes
- Do not route before the user confirms the new layout.
- Customer: everything that leaves the case in use (USB-C power, VFD, calipers, rotary input) is on the left or bottom edge, screw terminals turned to the left; the programming USB may be elsewhere (top edge). Keep the board narrow: RP2040 and flat parts stay under the display; no pin headers under the display except its own J2; clearance between the USB-A sockets; rotary input J7 is a screw terminal.
- VFD side (COM) is at mains potential: 6.5 mm to all other copper, new nets there go into net class VFD_ISO. It sits in the top left corner, under the display: check the gap, insulating sheet.
- v1 (Arduino Mega, isolation-milled, all through-hole) is in use on the lathe and is the working reference; probably three calipers connected.
- VFD on the lathe: XSY-AT1. The board controls speed (0-10 V on VL1) and start/stop (X4 to COM), isolated.
- RP2040 layout is copied from moba-hausbeleuchtung; keep it as is.
- KiCad files may use Backplane's newer format; opening them in stock KiCad 10 is not needed.
- Spindle sensor: probably open-collector, pulls low once per turn. To be verified.
- SMD assembly by the fab as far as possible, as with moba-hausbeleuchtung.
