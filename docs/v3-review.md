# v3 review

Checked: netlist, ERC, DRC, part numbers, and v1/v2 for comparison.
Not checked: anything on real hardware. The calculations are by hand.

## Status

| Area | State |
|---|---|
| RP2040 core, flash, crystal, USB | drawn; layout copied from `moba-hausbeleuchtung` |
| Power | drawn; 3.3 V regulator as on `moba-hausbeleuchtung` |
| 4 caliper channels | drawn |
| Connections from peripherals to RP2040 | done, see the pin map in [v3.md](v3.md) |
| VFD interface | drawn, untested |
| Board | all parts placed, only the RP2040 block is routed |
| Firmware | not started |

ERC: 5 errors, all power inputs without a power flag.

## Must fix

1. **J7 does not work with the planned spindle sensor.** An open-collector
   sensor that pulls low once per turn never turns Q3 on. Remove Q3 and R21 and
   let the sensor sink the opto LED directly: pin 4 -> R17 -> U5 LED -> pin 3.
   ROT1 then goes low once per turn, like the sensor. The sensor also needs a
   supply on pin 4; the board provides none today.

## Should fix (small)

| # | Issue | Fix |
|---|---|---|
| 2 | Crystal caps are 22p, the note on the sheet calculates 30p | optional: 30p, C1570. The same crystal runs with 22p on `moba-hausbeleuchtung` |
| 3 | D6 is only a power LED | fine as is, or drive it from a GPIO |
| 4 | I2C header supplies 5 V, but the RP2040 pins are not 5 V tolerant | supply 3V3, or allow only 3.3 V modules |
| 5 | 1k / 220p barely filters motor noise | consider 1-10 nF after measuring the caliper clock on v1 |
| 6 | USB-A caliper sockets invite USB devices | silkscreen "CALIPER, NOT USB" |
| 7 | J4, J5 and J8 are upright headers inside the display outline, so a plug may hit the display | measure the gap under the display, or use them only with the display removed |

## Assembly and reuse

The goal is SMD assembly by the fab, as with `moba-hausbeleuchtung`. The RP2040,
flash, USB-C, ESD and auto-bootsel circuits here match that working board
(the flash there is a W25Q128JVS from another stock number), and the placement
and routing around the RP2040 are copied from it.

- The parts that existed before the VFD block was drawn were in stock on
  2026-12-24. The VFD parts have not been checked yet. Q3 has no stock number; it
  is the same MMBT3904 as Q2 (C20526), or goes away with fix 1.
- The through-hole headers and the four USB-A sockets are cheapest to solder by
  hand. J1-J3 and J7 have no stock numbers yet. The USB-A sockets are C456018, an
  extended part at the fab (approved).

## VFD: speed and start/stop

Decision: control both, using what forum users reported for this VFD. That is
P10 = 2 with an analog voltage on VL1/COM, and P11 = 2 with a contact from X4
to COM. The schematic already does this.

The forum confirms it only partly: one user had external start/stop working,
another could change the frequency but the motor did not start, and nobody
reported both together. **Before ordering, test on the real VFD** with a 10k
potentiometer on VL1 and a switch from X4 to COM, see
[vfd-xsy-at1.md](vfd-xsy-at1.md#test-before-ordering). Also measure there whether
the terminals give 15 or 24 V and 5 or 10 V, and COM against protective earth.

- F1 (50 mA PTC) has no stock number yet.
- Toggle the run pin from the main loop. Free-running PWM or PIO keeps going
  after a crash and would defeat the watchdog.
- The isolation gap and the slots under U1, U4 and U6 are on the board, see
  [v3.md](v3.md#mains-side).
- Set P06 (maximum frequency, default 100 Hz) to what motor and lathe allow.
- Planning both costs little. If only speed works, leave X4 unwired and keep the
  panel's start/stop (P11 = 0). If only start/stop works, leave VL1 unwired and
  keep the panel knob (P10 = 1).
- This is not a safety function. Emergency stop must work without this board.

## Next steps

**On hold (2026-12-25):** routing starts only after the customer's feedback on
board layout and connectors. Connector types and positions may still change.

1. Test speed and start/stop on the real VFD (see above). Verify the spindle
   sensor type and its supply.
2. Apply the fixes above.
3. Get ERC to zero errors.
4. Route the board, tidy up the silkscreen and get DRC to zero. Fix 1 changes the
   circuit, so apply it before routing the area around J7.
5. Meanwhile, test the caliper input and display on a Raspberry Pi Pico. This
   also starts the firmware.
