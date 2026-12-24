# Goal
A digital readout for my dad's lathe: caliper positions on a display, zero/offset by buttons and encoder. v3 replaces the working hand-soldered Arduino v1 with a single RP2040 board.

# Parts
- Main board: `lathecontrol_v3.kicad_pro`, 4-layer board, schematic unfinished, to be ordered later

# Notes
- v1 (Arduino Mega, isolation-milled, all through-hole) is in use on the lathe and is the working reference; probably three calipers connected.
- VFD on the lathe: XSY-AT1.
- Spindle sensor: probably open-collector, pulls low once per turn. To be verified.
- SMD assembly by the fab as far as possible, as with moba-hausbeleuchtung.
