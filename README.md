# Arduino Automatic Irrigation System

![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?logo=arduino&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-Soil%20Moisture%20FC--28-6D4C41)
![Display](https://img.shields.io/badge/Display-16x2%20I2C%20LCD-1565C0)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An **Arduino UNO** system that keeps a plant's soil moist by itself. A **soil moisture sensor** checks the soil, and when it is too dry the Arduino switches a **relay** that runs a small **DC water pump**. A **16×2 I2C LCD** with a **joystick** gives a menu for checking the moisture, watering by hand, switching between Auto and Manual mode, and seeing the days since the last watering. The mode and the day counter are kept in **EEPROM**, so they survive a power cut.

> 🎓 Team project (group 2E, 5 students) for **CIT-127: Introduction to Computer Maintenance**, Spring 2025

---

## 📸 Prototype

| Arduino UNO and breadboard power module | LCD start-up test |
|:---:|:---:|
| <img src="docs/photos/Fig2.png" width="420"> | <img src="docs/photos/Fig3.png" width="420"> |

**The whole prototype**: Arduino UNO, Elegoo breadboard power module, relay module (red LED on) and the sensor in a cup.

<img src="docs/photos/Fig3.5.png" width="700">

---

## 🧰 Components

| Component | Job |
|---|---|
| Arduino UNO (ATmega328P) | Reads the sensor and joystick, drives the LCD and relay, stores settings in its 1 KB EEPROM |
| Soil moisture sensor (FC-28) | Analog reading of how wet the soil is |
| 1-channel 5 V relay module | Switches the pump on and off |
| Submersible DC water pump (~5 V) | Pumps water from the reservoir to the plant |
| 16×2 LCD with I2C adapter (PCF8574) | Shows the menu screens |
| Analog joystick module | Moves between screens (X/Y) and selects (button) |
| Elegoo Power MB V2 | Gives 5 V and 3.3 V on the breadboard rails |
| Breadboard and jumper wires | Connect everything without soldering |

---

## 🔌 Wiring

| Arduino pin | Connected to |
|---|---|
| A0 | Soil sensor analog output |
| A1, A2 | Joystick X and Y |
| A digital input | Joystick button |
| A4 (SDA), A5 (SCL) | LCD I2C |
| D7 | Relay input |
| 5 V, GND | Power rails for the LCD, sensor, joystick and relay |

The relay's COM and NO contacts are between the 5 V supply and the pump's positive lead; the pump's negative lead goes to ground.

<img src="docs/images/wiring-diagram.png" alt="Wiring illustration" width="640">

*Illustration from the report. Use the pin table above for the actual connections.*

---

## 🖥️ How It Works

**LCD screens** (joystick up/down moves between them, the button selects):

| Screen | Shows / does |
|---|---|
| Moisture | Soil moisture (%) and whether the pump is ON or OFF |
| Irrigation | Turns the pump on or off by hand |
| Settings | Switches AUTO / MANUAL and sets the moisture threshold |
| Days | Days since the last watering; resets to 0 after watering |

**Program flow**

1. `setup()`: start the LCD (`lcd.init()`, `lcd.backlight()`), set the pins, and read the saved mode, threshold and day counter from EEPROM.
2. `loop()`:
   - read the joystick and change screen or setting
   - in **AUTO** mode, compare the sensor reading with the threshold: below it, the relay turns the pump on; above it, the pump turns off
   - in **MANUAL** mode, the pump runs only when the user turns it on
   - update the LCD
   - write to EEPROM only when the mode or day counter changes, to avoid wearing it out

---

## ✅ Testing

From the team's report:

| Test | Condition | Expected result |
|---|---|---|
| Dry soil, Auto mode | Sensor in dry soil | Pump ON, moisture rises, days reset to 0 |
| Wet soil, Auto mode | Sensor in wet soil | Pump stays OFF, days count up |
| Manual watering | Manual mode, user starts the pump | Pump ON at once, whatever the moisture |
| Power cut | Restart the board | Mode and day counter restored from EEPROM |
| Threshold change | Raise the threshold in Settings | Pump starts at the new level |

---

## 👥 Team Roles

| Member | Role |
|---|---|
| Mohammed Khalil Al Saeed | Team leader; project management and integration |
| Asem Abdulaziz AlSabt | Hardware setup (wiring, assembly) |
| Mohammad Alharbi | Software development (Arduino code) |
| Hadi Ali Alsafwani | LCD display and UI design |
| Abdullah Alhammad | Testing and documentation |

### 📅 Project schedule

Planned timeline from the proposal (weeks are **weeks of the semester**):

| Week | Task | Responsible member |
|---|---|---|
| Week 11 | Research components, finalize design, and assign roles | Mohammed Khalil Al Saeed |
| Week 12 | Procure components and set up hardware (sensor, pump, wiring) | Asem Abdulaziz AlSabt & Abdullah Alhammad |
| Week 13 | Develop Arduino code for moisture sensing and pump activation | Mohammad Alharbi |
| Week 14 | Test system under different soil conditions; debug errors | Hadi Ali Alsafwani |

---

## 📑 Documents

| File | Contents |
|---|---|
| [`docs/Project Proposal.docx`](docs/Project%20Proposal.docx) | Idea, components, roles and weekly plan |
| [`docs/CIT-127 Automatic Irrigation System Report.docx`](docs/CIT-127%20Automatic%20Irrigation%20System%20Report.docx) | Final report: components, design, UI, implementation, tests, challenges |
| [`docs/Automatic Irrigation System.pptx`](docs/Automatic%20Irrigation%20System.pptx) | 16-slide presentation |
| [`docs/photos/`](docs/photos) | Photos of the prototype |

In the published documents, the students' **ID numbers** and the instructor's name were removed and the document properties anonymized; the students appear there as Member 1–5. Their **names and roles are credited in the [Team Roles](#-team-roles) section above**. Nothing else was changed.

| Title slide | Team contributions |
|:---:|:---:|
| <img src="docs/images/slide01-title.png" width="420"> | <img src="docs/images/slide02-team.png" width="420"> |

---

## ⚠️ Known Issues

The documents are published as they were submitted.

- **No source code.** The project folder has no Arduino sketch (`.ino`), and the report describes the code without listing it.
- **The wiring picture is only an illustration.** Its labels can't be read and it doesn't show the real pins; the pin table in the report text is the reference.
- **Some slides use pictures from other sources** (for example LCD screens with website watermarks), not photos of this prototype.
- **Report formatting:** the reference list still has placeholder text such as `:contentReference[oaicite:29]{index=29}`, the Team Contributions section contains a stray file ID, the cover has a stray "/3%", and the lists of figures and tables don't match the figures in the report.

---

## 🔮 Possible Improvements

- Add the Arduino sketch to the repository
- A real-time clock (RTC) for an exact day counter
- Several sensors and pumps for more plants
- Wi-Fi alerts or app control (for example ESP32 or Blynk)

---

## 📚 Course Information

| | |
|---|---|
| **Course** | CIT-127: Introduction to Computer Maintenance |
| **Project** | Electronic circuit project with a breadboard and Arduino (at least one sensor) |
| **Semester** | Spring 2025 |
| **Advisor** | Dr. Muhammad Faisal |
| **Author** | [Gakbo](https://github.com/Gakbo) and team |

---

## 📄 License

The team's own text, photos and documents are licensed under the [MIT License](LICENSE). Pictures in the presentation that come from other sources belong to their owners.
