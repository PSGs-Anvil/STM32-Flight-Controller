# STM32 Flight Controller · PSG Rev A

A four-layer flight controller with two STM32 processors on a 100 × 60 mm board. The STM32F405 handles navigation sensors and GPS. The STM32H753 handles flight control and communicates with the F405 over UART.

This is my KiCad 10 adaptation of [the original design by Philip Salmony](https://github.com/pms67/HadesFCS/tree/master/Hardware/Hades). I kept the original board layout and most of the routing. The main circuit change fixes the barometer reset and interrupt wiring.

[Six-sheet schematic](docs/Hades.pdf) · [Board layout](Hades.kicad_pcb) · [Bill of materials](BOM.csv) · [Design checks](#design-checks)

![Front 3D view of the dual-STM32 flight controller](docs/FRONT-PSG.png)

*Front preview with proposed STM32 lettering. The PCB source retains its original silkscreen.*

## Board layout

The XT60 input, current shunt and buck converter occupy the left side. The eight PWM outputs sit along the top edge. The F405 sits near the sensor cluster, with the GPS module and SMA connector in the lower left. The larger STM32H753 on the right has its own debug header, flash and EEPROM.

![Full KiCad layout showing the copper pours and routed signals](docs/BOARD.svg)

| Circuit | Parts | Schematic |
| --- | --- | --- |
| Power and current sensing | MIC26903, LD39200, INA219 | [Power](Hades.kicad_sch) |
| Flight control | STM32H753VI, PCA9685, W25N01GV | [Processor](FCC.kicad_sch) · [Peripherals](FCCPeripherals.kicad_sch) |
| Navigation | STM32F405RG, BMI088, IIS2MDC, TMP100, MPRLS, MAX-8Q | [Processor](NAVC.kicad_sch) · [Sensors](NAVCPeripherals.kicad_sch) |
| Programming and diagnostics | Separate SWD headers, Micro-USB and USB-to-UART interfaces | [Connections](Connections.kicad_sch) |

## Barometer correction

The original [V1 notes](https://github.com/pms67/HadesFCS/blob/master/Hardware/Hades/HADES%20V1%20Bugs.txt) flag a swap between reset and end-of-conversion on U7. Rev A changes both the schematic and the traces at the sensor. The 10 kΩ pull-up now holds reset high.

| U7 pin | Rev A signal | STM32F405 pin |
| --- | --- | --- |
| 8 · End of conversion | `INT_BAR_NAVC` | PA7 · pin 23 |
| 9 · Reset | `BAR_NRST_NAVC` | PB0 · pin 26, pulled up by R37 |

Check for a software workaround in any V1 firmware before using it with Rev A. Firmware is outside the scope of this repository.

## Opening the project

Download or clone the full repository and open [the project file](Hades.kicad_pro) in KiCad 10. Start with the power sheet and follow the five sheet links. The project includes a [symbol library](HadesPSG.kicad_sym) and [45 local footprints](HadesPSG.pretty). Keep the library tables and model files with the project. Some 3D models are illustrative or missing.

## Design checks

KiCad 10.0.3 reported **zero DRC violations, zero unconnected pads and zero schematic mismatches**. The electrical check also returned zero errors and warnings. See the [DRC report](docs/DRC.txt) and [ERC report](docs/ERC.txt) for the checks performed and exclusions.

The migration also corrected mounting-hole ground connections, removed redundant tracks and adjusted the USB and PWM courtyards. Five 0.40 mm vias use 0.20 mm drills. The project assumes 0.175 mm minimum trace width, 0.15 mm copper spacing and 0.25 mm copper-to-edge clearance.

**Hardware status — untested.** Before fabrication, confirm the stackup, USB and GPS impedance, regulator thermal limits and connector fit. Check REG1 against the MIC24054-named footprint and U10 against the MAX-7Q library reference. The BOM is a design inventory. Bench testing and flight validation are still pending.

## Credits

Original hardware © 2019 Philip Salmony, distributed under the [BSD 3-Clause license](LICENSE). Adapted by Parthsarthi Ghosh.

[Phil’s Lab #1](https://www.youtube.com/watch?v=rLDqQ2L_mUQ) covers the [processor split](https://www.youtube.com/watch?v=rLDqQ2L_mUQ&t=428s) and the [PCB layout](https://www.youtube.com/watch?v=rLDqQ2L_mUQ&t=1214s).
