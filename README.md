# 🚦 ESP32 Traffic Light Controller

An Embedded Systems mini-project that simulates a traffic light control system using ESP32 and Embedded C.

## 📌 Project Overview

This project demonstrates a basic traffic light sequence using three LEDs: Red, Yellow and Green. The ESP32 controls the LEDs through GPIO pins with programmed time delays.

**Note:** This project is currently developed as a software simulation. No physical hardware is used.

## 🎯 Project Objectives

- Understand ESP32 GPIO programming.
- Learn LED interfacing concepts.
- Practice Embedded C programming.
- Understand timing control using delay functions.
- Simulate a real-world traffic light system.

## 🛠️ Technologies Used

| Technology               | Purpose                                |
| ------------------------ | -------------------------------------- |
| ESP32                    | Microcontroller                        |
| Embedded C / Arduino C++ | Programming                            |
| Wokwi                    | Circuit simulation                     |
| GitHub                   | Project documentation and code hosting |

## 🔌 Circuit Connections

| LED          | ESP32 GPIO |
| ------------ | ---------- |
| Red LED      | GPIO 25    |
| Yellow LED   | GPIO 26    |
| Green LED    | GPIO 27    |
| LED cathodes | GND        |

Use a suitable current-limiting resistor for each LED.

## ⚙️ Working Principle

1. Green LED turns ON for 5 seconds.
2. Yellow LED turns ON for 2 seconds.
3. Red LED turns ON for 5 seconds.
4. The sequence repeats continuously.

## 💻 Source Code

Source code: `src/traffic_light.ino`

## 🧪 Live Simulation

**Platform:** Wokwi ESP32 Simulator

[▶ Click here to run the ESP32 Traffic Light Simulation](https://wokwi.com/projects/482089336544409601)

## 📸 Project Output

Add your Wokwi simulation screenshot below:

![ESP32 Traffic Light Controller Simulation](traffic-light-simulation.png.png)

## 📚 Concepts Learned

- GPIO configuration
- Digital output control
- `pinMode()`
- `digitalWrite()`
- `delay()`
- Continuous execution using `loop()`

## 🚀 Future Improvements

- Add pedestrian crossing control.
- Add a push-button system.
- Implement a countdown timer.
- Explore sensor-based traffic control.

## 👨‍💻 Developer

**Arun Indhu**

B.Tech – Electronics and Communication Engineering

Interested in Embedded Systems, ESP32 and IoT Development.

---

