# Lathecontrol docs

Reverse-engineered from the KiCad files, netlists, firmware and git history.
Statements that are guesses are marked **(assumed)**.

| File | What it covers |
|---|---|
| [v1.md](v1.md) | The Arduino Mega version running on the lathe |
| [v3.md](v3.md) | How the RP2040 board is meant to work, as drawn today |
| [v3-review.md](v3-review.md) | What is missing or wrong in v3, next steps |
| [vfd-xsy-at1.md](vfd-xsy-at1.md) | The inverter: terminals, parameters, error codes, test before ordering |

## Versions

| | v1 | v2 | v3 |
|---|---|---|---|
| Folder | `v1_arduino_mega` | `v2_stm32` | `v3_rp2040` |
| Controller | Arduino Mega 2560 | STM32F103RB | RP2040 |
| Build | 2 single-sided milled boards, through-hole | one SMD board | one 4-layer SMD board |
| Calipers | 3 | 4 | 4 |
| Display | 3.5" parallel shield, ILI9486 | 3.5" SPI + touch, ILI9488 | same as v2 |
| Spindle speed input | no | opto-isolated | opto-isolated |
| VFD control | no | started (6N137, not finished) | drawn, untested |
| Firmware | complete | display test only | none |
| State | **in use** | abandoned | schematic unfinished, board started |
