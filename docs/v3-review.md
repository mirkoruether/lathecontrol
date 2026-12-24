# v3 review

Checked: netlist, ERC, DRC, every part number, and v1/v2 for comparison.
Not checked: anything on real hardware. The calculations are by hand.

## Status

| Area | State |
|---|---|
| RP2040 core, flash, crystal, USB | drawn, small fixes needed |
| Power | drawn, 3.3 V headroom too small |
| 4 caliper channels | drawn, small fixes needed |
| Connections from peripherals to RP2040 | **missing (25 signals)** |
| VFD interface | **missing**, 5 unwired chips |
| Board | not usable yet: most parts are outside the outline |
| Firmware | not started |

ERC: 43 errors, mostly from the unwired VFD parts and open GPIOs. DRC: 549
violations and 320 unconnected items. All tracks come from the old STM32 layout.

## Must fix

1. **25 signals do not reach the RP2040.** Buttons, encoder, display, calipers
   and ROT1 were connected to the STM32 and never reconnected. `LED` (GPIO11)
   goes nowhere either.
2. **Not enough GPIOs.** 25 signals + 3 VFD + 2 I2C + 2 UART + 1 LED = 33; the
   RP2040 has 30. See the pin map below.
3. **VFD speed sketch fails to full speed.** With the opto off (reset, crash,
   USB unplugged) the 4k7 pull-up drives the setpoint to 10 V. Move the opto to
   the high side: collector to +10 V, emitter through 4k7 to COM. Opto off then
   means 0 V. The VFD's default maximum is 100 Hz (P06), so "full speed" can be
   twice the motor's nominal speed.
4. **C9 and C20 do not fit.** C13585 is a 1206 part on an 0805 footprint.
   Use C15850 (10 uF, 25 V, 0805), or a 1206 footprint as on
   `moba-hausbeleuchtung`.
5. **3.3 V headroom.** D1/D2 are ordinary silicon diodes (SM4007PL, 1.1 V max at
   1 A). 5 V minus about 0.8 V leaves 4.2 V, but the AMS1117 is specified for up
   to 1.3 V dropout, so it needs up to 4.6 V. `moba-hausbeleuchtung` uses the
   same diodes with a low-dropout XC6206P332MR (C5446) and works. Use that here
   too. It is a 200 mA part, enough because the display runs from 5 V.
6. **J4 does not work with the planned spindle sensor.** An open-collector
   sensor that pulls low once per turn never turns Q1 on. Remove Q1 and R6 and
   let the sensor sink the opto LED directly: pin 4 -> R3 -> U2 LED -> pin 3.
   ROT1 then goes low once per turn, like the sensor. The sensor also needs a
   supply on pin 4; the board provides none today.

## Should fix (small)

| # | Issue | Fix |
|---|---|---|
| 7 | ILI9488 modules often keep driving SDO when deselected, which blocks touch. J2.2 and J2.6 are joined | put a 0R in series with J2.6 (display SDO), not fitted |
| 8 | DAT and CLK share one threshold: each output moves the other's threshold by about 0.2 V (0.69 / 0.88 / 1.08 V) | R20/R24 and the matching pairs from 100k to 470k (0.75 / 0.80 / 0.85 V), or one divider per comparator |
| 9 | LM393 outputs rely on the RP2040's weak pull-ups. Worst case high is 2.2 V, the limit is 2.0 V | 10k to 3V3 on each output (8 resistors) |
| 10 | Crystal caps are 22p, the note on the sheet calculates 30p | optional: 30p, C1570. The same crystal runs with 22p on `moba-hausbeleuchtung` |
| 11 | LDO input has only 100n | add 10 uF at U8 pin 3 |
| 12 | `Chassis` (USB-A shields) is connected to nothing | connect to GND, e.g. 0R or 1M parallel to 4n7 |
| 13 | J1 has a 5-pin symbol on a 6-pin footprint | use the 5-pin footprint |
| 14 | D4 is labelled `LED_STAT` but is a power LED | drive it from a GPIO or relabel |
| 15 | I2C header supplies 5 V, but the RP2040 pins are not 5 V tolerant | supply 3V3, or allow only 3.3 V modules |
| 16 | One of the seven 3V3 decoupling positions is empty | restore the 100n |
| 17 | 1k / 220p barely filters motor noise | consider 1-10 nF after measuring the caliper clock on v1 |
| 18 | USB-A caliper sockets invite USB devices | silkscreen "CALIPER, NOT USB" |

## Assembly and reuse

The goal is SMD assembly by the fab, as with `moba-hausbeleuchtung`. The RP2040,
flash, USB-C, ESD and auto-bootsel circuits here match that working board
(the flash there is a W25Q128JVS from another stock number), so its placement
and routing around the RP2040 can be copied.

- All chosen SMD parts were in stock on 2026-12-24. Q1 has no stock number; it
  is the same MMBT3904 as Q2 (C20526), or goes away with fix 6.
- The through-hole headers and the four USB-A sockets are cheapest to solder by
  hand. J1-J4 have no stock numbers yet.

## When drawing the VFD block

- Forum users report analog speed on VL1/COM and run contacts to COM with
  P10 = 2 and P11 = 2, as sketched. Skip RS-485: no register list was found, and
  one user only got garbage replies.
- Check on the real VFD whether its terminals give 15 or 24 V and 5 or 10 V.
  The manual lists both variants.
- Power the LM358 from the VFD's 15/24 V. From 10 V it only reaches about 8.5 V.
- Missing parts: connector, AO3400, PTC, diodes and all resistors and capacitors.
- Toggle the run pin from the main loop, not from PWM or PIO. Those keep
  running after a crash and would defeat the watchdog.
- Keep VFD COM separate from GND (the manual does not say COM is isolated from
  mains), with a clear isolation gap under the optos.
- This is not a safety function. Emergency stop must work without this board.

## Proposed pin map (30 of 30)

Drops three signals: display reset (use the RP2040 reset with an RC, or a
software reset), touch interrupt (poll instead) and the separate LED.

| GPIO | Signal | GPIO | Signal |
|---|---|---|---|
| 0 / 1 | debug UART TX / RX | 18 | display SCK (SPI0) |
| 2 / 3 | MS1 DAT / CLK | 19 | display MOSI (SPI0) |
| 4 / 5 | MS2 DAT / CLK | 20 | VFD speed PWM |
| 6 / 7 | MS3 DAT / CLK | 21 | VFD run |
| 8 / 9 | MS4 DAT / CLK | 22 | VFD status |
| 10 / 11 | encoder A / B | 23 | ROT1 (PWM counter input) |
| 12 | encoder button | 24 / 25 | I2C0 SDA / SCL |
| 13 / 14 / 15 | BTN1 / 2 / 3 | 26 | BTN4 |
| 16 | touch MISO (SPI0) | 27 | display DC |
| 17 | display CS | 28 / 29 | backlight PWM / touch CS |

Pins can be swapped to ease routing, but keep SPI0, I2C0 and each DAT/CLK pair
together. Dropping the debug UART (SWD remains) frees two pins.

## Next steps

1. Decide the open questions: exact spindle sensor and its supply, and VFD scope.
2. Connect the GPIOs, apply the fixes above, then draw the VFD block or delete
   its five parts.
3. Get ERC to zero errors.
4. Board: delete all old tracks and zones, update from the schematic, place,
   route, get DRC to zero.
5. Meanwhile, test the caliper input and display on a Raspberry Pi Pico. This
   also starts the firmware.
