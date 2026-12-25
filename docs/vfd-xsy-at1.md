# VFD: XSY-AT1

The inverter on the lathe. AT1 means single-phase 220 V in, three-phase 220 V
out; a 230/400 V motor must be connected in delta.

Source: the manual supplied with the device (`XsY-AT1_.pdf`, kept locally, not
in this repo). Wording is shortened. Rows marked **ours** say how v3 uses them.

## Control terminals

| Terminal | Manual says | ours |
|---|---|---|
| 15V/24V | supply output, 200 mA | feeds the isolated side of the board (J6 pin 5) |
| 5V/10V | reference output, 20 mA | speed reference (J6 pin 6) |
| VL1 | analog speed input, 0-5 V / 0-10 V | speed (J6 pin 1) |
| CI | current input, 4-20 mA | not used |
| COM | common for all control signals | J6 pin 2 |
| X1-X3 | preset speeds when shorted to COM | not used |
| X4 | forward run when shorted to COM | run (J6 pin 3) |
| X5 | reverse run when shorted to COM | not used |
| X6 | reversing switch when shorted to COM | not used |
| SP1, SP2 | open-collector outputs | SP1 is status (J6 pin 4) |
| TA/TB/TC | optional relay: TA-TB normally closed, TA-TC normally open; 250 VAC 5 A / 30 VDC 3 A | not used |
| 485+/485- | RS-485 | not used, the manual has no protocol |

The analog input is wired like a potentiometer between 10V/5V and COM, with the
wiper on VL1.

**The manual does not say** whether the terminals give 15 or 24 V and 5 or 10 V
on this unit, how to choose between them, or whether COM is isolated from
mains. Measure the first two and treat COM as live.

## Settings for v3

Change parameters only while the motor is stopped, otherwise they are not saved.

| Parameter | Meaning | Default | Set to |
|---|---|---|---|
| P10 | frequency source: 0 keys, 1 panel knob, 2 analog input, 3 RS-485 | 1 | **2** |
| P11 | start/stop source: 0 panel keys, 1 RS-485, 2 terminals | 0 | **2** |
| P53 | function of X4 | 5 (forward run) | 5 |
| P50-P52 | function of X1-X3 | 13, 14, 15 (preset speeds) | 0 (off) |
| P58 | function of SP1: 0 off, 1 running, 2 frequency reached, 3 fault, 5 emergency stop | 0 | 1 or 3 |
| P65 | at power-on: 0 normal, 1 error if the run signal is already on, 2 start forward, 3 start reverse | 0 | **1** |
| P06 | maximum operating frequency | 100 Hz | what motor and lathe allow, often 50 Hz |

To go back to the panel: P10 = 1, P11 = 0.

## Other useful parameters

| Parameter | Meaning | Default |
|---|---|---|
| P00 | maximum voltage | 220 V |
| P01 | reference frequency | 50 Hz |
| P05 / P07 | minimum frequency / minimum operating frequency | 0 / 0 Hz |
| P12 | stopping: 0 coast, 1 ramp down, 2 brake, 3 emergency brake | 1 |
| P13 / P14 | braking time / voltage | 0.5 s / 20 V |
| P21 | displayed rpm at 50 Hz | 2800 |
| P34 / P42 | acceleration / deceleration | 50 / 25 Hz/s |
| P62 | display: 0 set frequency, 1 actual frequency, 2 rpm, 3 current, 4 temperature, 5 time | 0 |
| P66 | input stabilisation time (terminal debounce, as we read it) | 60 ms |
| P73 / P74 | raw value of the analog input at maximum / minimum | 31440 / 2096 |
| P77 | 54321 resets all parameters | 0 |
| P08 / P09 | password / password entry | 33333 / 0 |
| P127 | remaining hours; 65535 = off. Below that it counts down and **stops the VFD at 0** | 65535 |

With the defaults, 0 to 50 Hz takes about 1 s and 50 Hz to 0 about 2 s.

Terminal functions for P50-P55: 0 off, 1 stop, 2 stop (push button), 3 run
(push button), 4 stop (push button), 5 forward, 6 reverse, 8 error reset,
9 reversing switch, 10-12 direction by push button, 13-15 preset speed 1-3,
16 external error, 17/18 jog forward/reverse, 19 emergency stop, 20 relay.

## Changing a parameter

1. PROG to enter programming.
2. Arrow keys and DISP/shift to select the parameter.
3. FUNC/DATA to open it, arrows and shift to change it.
4. FUNC/DATA to save, PROG to leave.

## Error codes

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| 1 | short circuit, overcurrent, power module | 6 | overcurrent |
| 2 | undervoltage | 7 | running hours expired (P127) **(assumed)** |
| 3 | overvoltage | 8 | heat sink too hot |
| 4 | driver circuit failure | 9 | external fault |
| 5 | run signal present at power-on (P65) | | |

## Test before ordering

With a 10k potentiometer (10V, VL1, COM) and a switch (X4 to COM):

1. Measure 15/24 V and 5/10 V against COM. Measure COM against protective earth.
2. Set P10 = 2, P11 = 2, P06, P65 = 1.
3. Switch closed: does the motor start? Knob: does the frequency follow?
4. Switch opened: does it stop? Does it stay stopped after power-off and on?

COM may be live: insulate the potentiometer and switch, and do not touch or
connect them to anything else.
