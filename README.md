# Hi, I’m Sivaji 👋

I study Electrical and Electronics Engineering at **CBIT, Hyderabad**. I write embedded C and test how microcontrollers respond when a sensor reading goes out of range.

I’m looking for **embedded software and firmware internships**. [Connect on LinkedIn](https://www.linkedin.com/in/venkata-sivaji-myla-0a33203a2/)

## [Intelligent BMS Simulator](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator)

I built a battery management simulator for a virtual 12 V, 10 Ah pack. Five FreeRTOS tasks run the battery model, sample the sensors, control charging and discharging, supervise the system and send data to a Python dashboard.

**When can the battery discharge again after an overcurrent fault?**

[![STM32 simulation trace. The fault starts at 9.6 s and clears at 10.6 s. The latch clears at 12.1 s and discharge is permitted at 12.2 s.](assets/overcurrent.svg)](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator/blob/main/evidence/arm/regression.csv)

In this run, the current reading returned to normal at **10.6 s**. The controller kept discharge blocked until it had seen ten stable samples and received a reset. It allowed discharge again at **12.2 s**, one control cycle after the reset.

The same C logic runs on Windows and on an STM32F401RE emulated in Renode. Across **11 fault scenarios** and **36,000 endurance steps per platform**, all **857 compared records** matched.

[Protection logic](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator/blob/main/src/control.c) · [Dashboard](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator/blob/main/docs/images/dashboard-overcurrent.png) · [Test results](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator/blob/main/TEST-RESULTS.md) · [Raw trace](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator/blob/main/evidence/arm/regression.csv)

## More projects

| Project | What I worked on |
| --- | --- |
| **Joystick-controlled robotic arm** | Mapped the analog inputs from two joysticks to four servo angles on an Arduino Uno using C++. |
| **Environmental monitoring** | Wired temperature, water level, soil moisture and light sensors to Arduino and ESP32 boards. Monitored readings remotely with ThingSpeak and Blynk. |
| [**Smart room energy manager**](https://github.com/mylavenkatasivaji25-pixel/adaptive-smart-room-energy-manager) | Planned a progression from a C prototype to sensor input, PWM fan control and an STM32 implementation. The repository currently contains the roadmap. |

## Tools I use

- **Firmware** · C, C++, FreeRTOS tasks and queues, state machines, watchdogs
- **Hardware and interfaces** · Arduino Uno, ESP32, ADC, PWM, UART, I²C, SPI
- **Simulation and testing** · Renode, Python, Tkinter, CMake, MinGW, Git
