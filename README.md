# 👋 Hi, I'm Sivaji

I'm a **3rd-year B.E. student in Electrical and Electronics Engineering at CBIT, Hyderabad**. My main interests are **embedded systems, firmware development and robotics**.

I write **C and C++** for microcontrollers and use **Python** to test and visualize how they behave. I especially enjoy tracing a sensor reading through the firmware to see how it changes a control decision.

---

## 🧠 Technical Skills

### 💻 Programming

* C and Embedded C
* C++
* Python

### ⚙️ Embedded Systems & Firmware

* FreeRTOS tasks and queues
* State machines and fault recovery
* Watchdog supervision
* Analog-to-digital conversion (ADC)
* Pulse-width modulation (PWM)
* UART, I²C and SPI

### 🔌 Microcontrollers & IoT

* STM32F401RE (simulated in Renode)
* ESP32
* Arduino Uno
* Sensor interfacing and servo control
* ThingSpeak and Blynk IoT

### 🛠️ Tools

* Arduino IDE
* GCC, CMake and MinGW
* Git and GitHub
* Renode and CoppeliaSim
* OpenCV, NumPy and Tkinter

---

## 🚀 Featured Projects

### 🔋 [Intelligent BMS Simulator](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator)

I built a simulator for a 12 V, 10 Ah battery that estimates charge, detects faults and controls recovery. The firmware passed [11 fault scenarios and 36,000 endurance steps](https://github.com/mylavenkatasivaji25-pixel/Intelligent-BMS-Simulator/blob/main/TEST-RESULTS.md) on both Windows and an emulated STM32. The [overcurrent trace](assets/overcurrent.svg) shows why discharge stays blocked after the current returns to normal.

**Tech** — Embedded C · FreeRTOS · STM32F401RE · Renode · Python · Tkinter

### 🌱 Real-Time Smart Environment Monitoring System

I wired four sensors to measure temperature, water level, soil moisture and light. I programmed Arduino and ESP32 boards to collect the readings and display them on live dashboards.

**Tech** — Arduino · ESP32 · Arduino IDE · ThingSpeak · Blynk IoT

### 🤖 [Joystick-Controlled Robotic Arm](https://github.com/mylavenkatasivaji25-pixel/Joystick-Controlled-Robotic-Arm)

I programmed an [Arduino Uno](https://github.com/mylavenkatasivaji25-pixel/Joystick-Controlled-Robotic-Arm/blob/main/RoboticArm/RoboticArm.ino) to control four servos with two joysticks. One stick rotates the base and moves the shoulder. The other moves the elbow and opens or closes the gripper. The sketch passed [4,096 simulated input tests](https://github.com/mylavenkatasivaji25-pixel/Joystick-Controlled-Robotic-Arm#host-tests) on Windows.

**Tech** — C++ · Arduino Uno · 10-bit ADC · Servo library · [Wiring diagram](https://github.com/mylavenkatasivaji25-pixel/Joystick-Controlled-Robotic-Arm/blob/main/docs/control-map.svg)

---

## 🔭 Current Focus

* Writing **STM32 firmware** and testing it in Renode
* Studying **FreeRTOS scheduling** and communication between tasks
* Using **UART logs** to trace timing and sensor faults
* Exploring **battery management** and fault recovery
* Practicing **data structures and problem-solving in C**

---

## 🏆 Experience & Activities

**Electronics Corporation of India Limited (ECIL) — Electrical and Electronics Engineering Intern**  
June 2026

I studied substation protection equipment and wrote a report comparing how current and potential transformers supply measurements to meters and protective relays.

**e-Yantra Robotics Competition — Niti Vahan**  
2026–2027

I simulated lane following with a Stanley controller in CoppeliaSim and used OpenCV to detect obstacles and classify four types of road signs.

---

## 📜 Certifications

* **Data Science Foundation Certification** — Infosys Springboard
* **AIoT and Machine Learning for Intelligent Engineering Applications** — CBIT, certificate of participation

---

## 📫 Connect With Me

* 💼 [LinkedIn](https://www.linkedin.com/in/venkata-sivaji-myla-0a33203a2/)
* 📧 **[mylavenkatasivaji25@gmail.com](mailto:mylavenkatasivaji25@gmail.com)**

---

⭐ *I'm looking for embedded software and firmware internships where I can work on microcontrollers, test control logic and debug hardware interfaces.*
