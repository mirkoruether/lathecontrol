# v3 review

Checked: netlist, ERC, DRC, part numbers, and v1/v2 for comparison.
Not checked: anything on real hardware. The calculations are by hand.

## Status

| Area | State |
|---|---|
| RP2040 core, flash, crystal, USB | drawn; layout copied from `moba-hausbeleuchtung` |
| Power | drawn, 3.3 V headroom too small |
| 4 caliper channels | drawn, small fixes needed |
| Connections from peripherals to RP2040 | **missing (25 signals)** |
| VFD interface | drawn, untested |
| Board | RP2040 block done, everything else to be placed and routed |
| Firmware | not started |

ERC: 12 errors, 7 of them open GPIOs and 5 power inputs without a power flag.

## Must fix

1. **25 signals do not reach the RP2040.** Buttons, encoder, display, calipers
   and ROT1 were connected to the STM32 and never reconnected. `LED` (GPIO11)
   goes nowhere either.
2. **Not enough GPIOs.** 25 signals + 3 VFD + 2 I2C + 2 UART + 1 LED = 33; the
   RP2040 has 30. See the pin map below.
3. **JP1/JP2 can defeat the VFD isolation.** JP2 connects the VFD's COM to board
   GND, and through USB to the PC. COM may be at mains potential. Leave both
   off the assembled board and mark them "BENCH ONLY", or remove them.
4. **3.3 V headroom.** D2/D3 are ordinary silicon diodes (SM4007PL, 1.1 V max at
   1 A). 5 V minus about 0.8 V leaves 4.2 V, but the AMS1117 is specified for up
   to 1.3 V dropout, so it needs up to 4.6 V. `moba-hausbeleuchtung` uses the
   same diodes with a low-dropout XC6206P332MR (C5446) and works. Use that here
   too. It is a 200 mA part, enough because the display runs from 5 V.
5. **J7 does not work with the planned spindle sensor.** An open-collector
   sensor that pulls low once per turn never turns Q3 on. Remove Q3 and R21 and
   let the sensor sink the opto LED directly: pin 4 -> R17 -> U5 LED -> pin 3.
   ROT1 then goes low once per turn, like the sensor. The sensor also needs a
   supply on pin 4; the board provides none today.

## Should fix (small)

| # | Issue | Fix |
|---|---|---|
| 6 | ILI9488 modules often keep driving SDO when deselected, which blocks touch. J2.2 and J2.6 are joined | put a 0R in series with J2.6 (display SDO), not fitted |
| 7 | DAT and CLK share one threshold: each output moves the other's threshold by about 0.2 V (0.69 / 0.88 / 1.08 V) | R29/R33 and the matching pairs from 100k to 470k (0.75 / 0.80 / 0.85 V), or one divider per comparator |
| 8 | LM393 outputs rely on the RP2040's weak pull-ups. Worst case high is 2.2 V, the limit is 2.0 V | 10k to 3V3 on each output (8 resistors) |
| 9 | Crystal caps are 22p, the note on the sheet calculates 30p | optional: 30p, C1570. The same crystal runs with 22p on `moba-hausbeleuchtung` |
| 10 | LDO input has only 100n | add 10 uF at U11 pin 3 |
| 11 | `Chassis` (USB-A shields) is connected to nothing | connect to GND, e.g. 0R or 1M parallel to 4n7 |
| 12 | J1 has a 5-pin symbol on a 6-pin footprint | use the 5-pin footprint |
| 13 | D6 is only a power LED | fine as is, or drive it from a GPIO |
| 14 | I2C header supplies 5 V, but the RP2040 pins are not 5 V tolerant | supply 3V3, or allow only 3.3 V modules |
| 15 | The VFD speed output goes to 10 V when the RP2040 is off or in reset (opto off, R3 pulls up). Only the run signal then stops the spindle | swap the opto to the high side: collector to 10 V, emitter through 4k7 to COM. Opto off then means 0 V |
| 16 | 1k / 220p barely filters motor noise | consider 1-10 nF after measuring the caliper clock on v1 |
| 17 | USB-A caliper sockets invite USB devices | silkscreen "CALIPER, NOT USB" |

## Assembly and reuse

The goal is SMD assembly by the fab, as with `moba-hausbeleuchtung`. The RP2040,
flash, USB-C, ESD and auto-bootsel circuits here match that working board
(the flash there is a W25Q128JVS from another stock number), and the placement
and routing around the RP2040 are copied from it.

- The parts that existed before the VFD block was drawn were in stock on
  2026-12-24. The VFD parts have not been checked yet. Q3 has no stock number; it
  is the same MMBT3904 as Q2 (C20526), or goes away with fix 5.
- The through-hole headers and the four USB-A sockets are cheapest to solder by
  hand. J1-J3 and J7 have no stock numbers yet.

## VFD: speed and start/stop

Decision: control both, using what forum users reported for this VFD. That is
P10 = 2 with an analog voltage on VL1/COM, and P11 = 2 with a contact from X4
to COM. The schematic already does this.

The forum confirms it only partly: one user had external start/stop working,
another could change the frequency but the motor did not start, and nobody
reported both together. **Before ordering, test on the real VFD** with a 10k
potentiometer on VL1 and a switch from X4 to COM. Also measure there whether
the terminals give 15 or 24 V and 5 or 10 V, and COM against protective earth.

- F1 (50 mA PTC) has no stock number yet.
- Toggle the run pin from the main loop. Free-running PWM or PIO keeps going
  after a crash and would defeat the watchdog.
- Keep a clear isolation gap, ideally with a slot, under U1, U4 and U6.
- Set P06 (maximum frequency, default 100 Hz) to what motor and lathe allow.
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

1. Test speed and start/stop on the real VFD (see above). Verify the spindle
   sensor type and its supply.
2. Connect the GPIOs with the pin map above and apply the fixes.
3. Get ERC to zero errors.
4. Place the remaining parts, VFD block first because of the isolation gap,
   then route and get DRC to zero.
5. Meanwhile, test the caliper input and display on a Raspberry Pi Pico. This
   also starts the firmware.
