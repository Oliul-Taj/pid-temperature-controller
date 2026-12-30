# PID Temperature Controller

![MCU](https://img.shields.io/badge/MCU-Arduino%20Nano%20(ATmega328P)-00979D?logo=arduino&logoColor=white)
![Control](https://img.shields.io/badge/Control-Closed--Loop%20PID-0a66c2)
![Type](https://img.shields.io/badge/Type-Hardware%20Showcase-orange)

A closed-loop heater controller built around an Arduino Nano. A DS18B20 reads heater temperature, a potentiometer sets the target (0–100 °C), and an IRLB8721 MOSFET drives the heater with PWM from a PID loop. A 128x32 OLED displays current and target temperatures, and a button toggles set-temperature mode. Built as a teaching rig for heat-transfer experiments alongside a natural convection test board.

Circuit and PCB designed in July 2025; firmware and documentation finished in March 2026.

> The firmware source code is not public because this work was done for someone else. This repo shows what the project does, my part in it, hardware images, and documentation.

<p align="center">
  <img src="images/schematic.png" width="760" alt="PID Temperature Controller schematic">
</p>

## Status and comparison

- **Status:** Completed hardware teaching rig and PCB documentation; not deployed as a public service.
- **Collaboration:** Collaboration is invited — open an issue or pull request, or reach out via my [GitHub profile](https://github.com/Oliul-Taj).
- **Comparison:** Compared to closed off-the-shelf DIN controllers like [Inkbird](https://inkbird.com/) or library-only firmware like [Arduino-PID-Library](https://github.com/br3ttb/Arduino-PID-Library), this repo documents a full open hardware rig (Arduino Nano, DS18B20, IRLB8721 MOSFET PWM drive, OLED, and potentiometer setpoint) built for classroom heat-transfer experiments.

## Hardware details
| Part | Role |
|---|---|
| Arduino Nano (ATmega328P) | Main controller |
| DS18B20 | Heater temperature sensor, 12-bit, 1-Wire on D4 |
| IRLB8721 N-MOSFET | Heater switch, PWM on D5 |
| SSD1306 OLED 128x32 (I2C) | Status display |
| Potentiometer (A2) | Setpoint adjustment (0–100 °C) |
| Pushbutton (D2, interrupt) | Toggle set-temperature mode |

## Firmware notes
- Modular structure separating display, sensor, PID, and main loop, with all pins and constants in a single header.
- Integral term accumulates only within 1.5 °C of the setpoint to prevent warm-up overshoot.
- PID state resets on setpoint changes to eliminate derivative spikes.
- Sensor fault detection shuts off the heater if the DS18B20 stops responding.

| PCB top layer | Natural convection board |
|---|---|
| ![](images/pcb-top.png) | ![](images/heat-convection-schematic.png) |

## My part
Reworked and debugged the firmware, tuned the PID loop, designed the schematic and PCB, and wrote the documentation and troubleshooting guide.

## Documentation
- [Temperature PID controller: documentation and troubleshooting report (PDF, 10 pages)](docs/temperature-pid-documentation.pdf) — component list, firmware structure, PID tuning (`kp = 75`, `ki = 1.5`, `kd = 25`), bugs found and fixed, circuit safety recommendations, and Arduino upload troubleshooting on Linux.

## PCB layers
| Controller board, bottom copper | Controller board, silkscreen | Natural convection board, bottom copper | Natural convection board, silkscreen |
|---|---|---|---|
| ![](images/pcb-bottom-layer.png) | ![](images/pcb-silkscreen.png) | ![](images/natural-heat-bottom-layer.png) | ![](images/natural-heat-silkscreen.png) |

## Repository structure
```text
├── docs/
│   └── temperature-pid-documentation.pdf
├── images/                      # Schematics, controller PCB layers, natural convection PCB layers
└── README.md
```
