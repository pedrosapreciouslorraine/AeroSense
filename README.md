# AeroSense: Breathe Smart 
**The Pokemon Air Quality Buddy**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![MCU: ESP32-S3](https://img.shields.io/badge/MCU-ESP32--S3-red)
![Firmware: C++](https://img.shields.io/badge/Firmware-C%2B%2B-00599C)
![IDE: Arduino](https://img.shields.io/badge/IDE-Arduino-00979D)

<img width="1536" height="2048" alt="2594849e-50de-4afc-a75a-0e7b50141504" src="https://github.com/user-attachments/assets/c6edf235-86c1-44bf-88a7-7ac5c8aab920" />


## Overview

AeroSense is a Pokémon-themed smart indoor air quality monitor powered by a TRIOE ESP32-S3 board and an MQ135 gas sensor. It displays estimated CO₂-equivalent levels, air quality ratings, and animated Pokémon reactions on a round LCD. Its live Wi-Fi dashboard shows the current air quality status, potential health effects, exposure duration, and historical readings in a chart.

The device is housed in a 3D-printed Pikachu-themed enclosure and is intended for bedrooms, classrooms, and study areas.

---

## Features

- **CO₂-Equivalent Monitoring:** The MQ135 reading is converted to an estimated CO₂-equivalent concentration from 400 to 5,000 ppm.
- **Five Air Quality Ratings:** Excellent, Good, Fair, Mediocre, and Bad, each with its own color and advisory message.
- **Pokémon Reactions:** The character on the screen changes between three images as the air quality worsens.
- **Arcade-Style Display:** A 20-block gauge, a large 3D ppm number, a rising or falling trend arrow, the time, and the date.
- **Exposure Tracking:** The device measures how long the air has stayed in the current rating and describes the likely effects so far.
- **Live Dashboard:** Readings, health effects, exposure time, and history are sent to the TRIOE Hub over Wi-Fi.
- **Automatic Time:** The time and date are taken from the internet (NTP) once Wi-Fi connects.

---

## Getting Started

### Step 1: Collect All the Needed Components

| Component | Qty | Notes |
|---|---|---|
| TRIOE Board (ESP32-S3) | 1 | Main controller with Wi-Fi |
| MQ135 gas sensor module | 1 | Analog output |
| GC9A01A 1.28" round TFT display (240×240) | 1 | SPI |
| Jumper wires | 10 | |
| Male pin headers | 30 | |
| USB Type-C cable | 1 | Power and programming |
| 3D-printed Pikachu case, sensor tower, and base | 1 set | |
| Soldering iron and solder | 1 | |

### Step 2: Solder the Male Pin Headers onto the TRIOE Board

Solder the headers so that the sensor and display can be connected with jumper wires.

### Step 3: Connect the MQ135 Sensor to the TRIOE Board

| MQ135 | TRIOE |
|---|---|
| VCC | 3.3V |
| GND | GND |
| AO | D2 (GPIO 2) |

### Step 4: Connect the Round LCD Display to the TRIOE Board

| GC9A01A | TRIOE |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SCL | D4 (GPIO 4) |
| SDA | D5 (GPIO 5) |
| DC | D6 (GPIO 6) |
| CS | D7 (GPIO 7) |
| RST | D8 (GPIO 8) |

### Step 5: Connect the TRIOE Board to the Computer

Connect the board with the USB Type-C cable and select the ESP32-S3 board and port in the Arduino IDE.

### Step 6: Compile and Upload the Code

1. Install these libraries through the Arduino Library Manager:
   - **Adafruit GFX Library**
   - **Adafruit GC9A01A**
   - **RTClib** by Adafruit
2. Install the **Trioe** library provided by the TRIOE platform.
3. Open `Firmware/AeroSense/AeroSense.ino`.
4. Replace `YOUR_WIFI_NAME`, `YOUR_WIFI_PASSWORD`, `YOUR_TRIOE_TELEMETRY_URL`, and `YOUR_TRIOE_API_KEY` near the top of the file with your own values.
5. Click **Upload**.

### Step 7: Verify the Display and Dashboard

After power-on, the screen shows a **GET READY!** countdown for 30 seconds while the sensor heater warms up, followed by a short calibration. Keep the device in fresh air during this time, because the calibration treats the current air as 400 ppm. The main screen then appears, and data begins to reach the dashboard.

### Step 8: Assemble the Device into the 3D-Printed Case

Mount the board, display, and sensor in the case, sensor tower, and base.

---

## Air Quality Ratings

| Rating | CO₂-Equivalent | Advisory | Health Effects | Pikachu |
|---|---|---|---|---|
| Excellent | 400–800 ppm | Air quality is excellent. | No health effects expected, even over a full day. | Normal |
| Good | 800–1,000 ppm | Air quality is good. | Mild stuffiness possible; no significant effects. | Normal |
| Fair | 1,000–1,500 ppm | Ventilation recommended. | Drowsiness and reduced focus possible. | Normal |
| Mediocre | 1,500–2,000 ppm | Ventilate the room. | Headache and fatigue likely with prolonged exposure. | Dangerous |
| Bad | 2,000–5,000 ppm | Ventilate immediately. | Headache, faster breathing, and poor decision-making likely. | Extreme |

From the Fair rating upward, the rating badge and the advisory banner flash as a warning. The expected effects become stronger after 30 minutes and again after 2.5 hours in the same rating.

---

## Live Dashboard

| Dashboard | Link |
|---|---|
| 💻 **Web Dashboard** | [Open the dashboard](https://hub.trioe.dev/shared/275fe2e9d205afccecaf930aaaa442da742988df0002e81b0bb868a2f4e71a8b) |

The device sends the following fields to the TRIOE Hub:

| Field | Description |
|---|---|
| `CARBON_DIOXIDE` | Estimated CO₂-equivalent concentration (ppm) |
| `Air_Quality` | Current rating |
| `Advisory` | Recommended action |
| `Exposure_Range` | ppm range of the current rating |
| `Health_Effects` | Possible effects at this range |
| `Effect_So_Far` | Likely effects based on time spent in the current rating |
| `Time_of_Exposure` | Time spent in the current rating (HH:MM:SS) |

---

## Credits

Designed and built by **Precious Lorraine G. Pedrosa**.
