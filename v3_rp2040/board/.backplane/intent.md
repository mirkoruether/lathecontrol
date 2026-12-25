# Goal
A digital readout for my dad's lathe: caliper positions on a display, zero/offset by buttons and encoder. v3 replaces the working hand-soldered Arduino v1 with a single RP2040 board.

# Parts
- Main board: `lathecontrol_v3.kicad_pro`, 4-layer board, schematic unfinished, to be ordered later
- Display: 4.0" 480x320 SPI module with touch (ILI9488, XPT2046), 14-pin header, AliExpress 1005003033828159. Board outline and holes follow it.
- Caliper sockets J9-J12: flat through-hole USB-A, C456018 (extended part, approved), on the bottom edge.

# Notes
- Do not route yet: waiting for the customer's feedback on layout and connectors (since 2026-12-25).
- VFD side (COM) is at mains potential: 6.5 mm to all other copper, new nets there go into net class VFD_ISO. Corner under J6 rests on a plastic post; plastic hardware at H2.
- v1 (Arduino Mega, isolation-milled, all through-hole) is in use on the lathe and is the working reference; probably three calipers connected.
- VFD on the lathe: XSY-AT1. The board controls speed (0-10 V on VL1) and start/stop (X4 to COM), isolated.
- RP2040 layout is copied from moba-hausbeleuchtung; keep it as is.
- KiCad files may use Backplane's newer format; opening them in stock KiCad 10 is not needed.
- Spindle sensor: probably open-collector, pulls low once per turn. To be verified.
- SMD assembly by the fab as far as possible, as with moba-hausbeleuchtung.
