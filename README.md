# PID Temperature Controller

A closed-loop heater controller built around an Arduino Nano. A DS18B20 reads the heater temperature, a potentiometer sets the target (0–100 °C), and an IRLB8721 MOSFET drives the heater with PWM from a PID loop. A 128x32 OLED shows the current and target temperature, and a button switches into set-temperature mode. It was made as a teaching rig for heat-transfer experiments, together with a natural convection test board.

Circuit and PCB designed in July 2025, firmware and documentation finished in March 2026.

The firmware source code is not public because this work was done for someone else. This repo only shows what the project does, my part in it and some images.

![Schematic](images/schematic.png)

## Details
| Part | Use |
|---|---|
| Arduino Nano (ATmega328P) | controller |
| DS18B20 | heater temperature, 12-bit, 1-Wire on D4 |
| IRLB8721 N-MOSFET | heater switch, PWM on D5 |
| SSD1306 OLED 128x32 (I2C) | status display |
| Potentiometer on A2 | setpoint 0–100 °C |
| Button on D2 (interrupt) | set mode |

Firmware notes:
- Split into separate files for display, sensor, PID and main loop, with all pins and constants in one header
- Integral term only builds up in the last 1.5 °C before the setpoint, which stops overshoot on warm-up
- PID state resets when the setpoint changes, so there is no derivative spike
- Sensor fault detection turns the heater off if the DS18B20 stops answering

| PCB top layer | Natural convection board |
|---|---|
| ![](images/pcb-top.png) | ![](images/heat-convection-schematic.png) |

## My part
Reworked and debugged the firmware, tuned the PID loop, drew the schematic and PCB, and wrote the documentation and troubleshooting guide.

## Documentation
- [Temperature PID controller: documentation and troubleshooting report (PDF, 10 pages)](docs/temperature-pid-documentation.pdf): component list, firmware structure, PID tuning (kp = 75, ki = 1.5, kd = 25), the bugs found and fixed, circuit safety recommendations and Arduino upload troubleshooting on Linux.

## PCB layers
| Controller board, bottom copper | Controller board, silkscreen | Natural convection board, bottom copper | Natural convection board, silkscreen |
|---|---|---|---|
| ![](images/pcb-bottom-layer.png) | ![](images/pcb-silkscreen.png) | ![](images/natural-heat-bottom-layer.png) | ![](images/natural-heat-silkscreen.png) |
