# CareCue — Starter Draft for Hackster.io ("Create Project")

Use the sections below to quickly create your **starter project draft** on [Hackster.io](https://www.hackster.io/), then copy the resulting Hackster project URL into **Question 7** of the *Apply for hardware* form.

---

## 1. The Basics

- **Project Name:**
  `CareCue: A Compassionate, Zero-Effort Medication Companion for Seniors with Memory Loss`
- **Elevator Pitch (short description):**
  `A standalone, Arduino UNO R4 WiFi–powered 28-dose weekly pill companion that greets seniors with warm LED expressions and a familiar family voice, prevents double-dosing, and alerts caregivers if a dose is missed.`
- **Difficulty:** Intermediate
- **Tags:** `arduino`, `uno r4 wifi`, `renesas`, `robotics`, `assistive tech`, `elderly care`, `health`, `iot`

---

## 2. Things (Bill of Materials — BOM)

> Make sure **Arduino UNO R4 WiFi** is listed **first** under Hardware components (required by Question 7).

### Hardware components
1. **Arduino UNO R4 WiFi** × 1 *(Renesas RA4M1 + ESP32-S3 + built-in 12×8 LED matrix — requested contest hardware)*
2. **28BYJ-48 5V Stepper Motor + ULN2003 Driver Board** × 1 *(rotates the 29-slot carousel smoothly)*
3. **DS3231 Precision RTC Module (I²C)** × 1 *(offline backup timekeeping)*
4. **VL53L0X Time-of-Flight (ToF) Sensor** *(or IR obstacle avoidance sensor)* × 1 *(automatic zero-effort pill pickup detection)*
5. **Hall-Effect Sensor Module** *(or micro limit switch)* × 1 *(carousel `Home` position calibration)*
6. **DFPlayer Mini MP3 Player Module** × 1 *(plays pre-recorded family voice reminders)*
7. **MicroSD Card (FAT32)** × 1 *(stores family voice clips & gentle chimes)*
8. **3W 4Ω Mini Speaker** × 1 *(clear, warm audio output)*
9. **3 mm Acrylic or MDF Sheets (Laser-Cut)** × 1 set *(29-slot carousel: 28 dose slots + 1 sealed `Home` slot, ~220 mm outer diameter)*
10. **5V 2A Regulated Power Supply** × 1 *(stable power for MCU, stepper, and audio)*
11. **Jumper Wires, M3 Standoffs/Screws, Perfboard** × 1 kit *(assembly & wiring)*
12. *(Optional)* **Xiaomi Smart Band 9 Pro** *(or any existing commercial smartband)* — for gentle wrist vibration alerts via an optional stationary home notification hub.

### Software apps and online services
1. **Arduino IDE 2.x** *(with Arduino UNO R4 Boards package)*
2. **CareCue Web UI** *(hosted directly by the onboard ESP32-S3 for per-slot time configuration)*
3. **Telegram Bot API** *(optional missed-dose caregiver alerts)*
4. **Fritzing** *(for circuit schematics)*
5. **Inkscape / CAD (DXF/SVG)** *(for 2D laser-cut carousel enclosure)*

### Hand tools and fabrication machines
1. **Laser cutter service** *(local 2D acrylic/MDF cutting — no 3D printer required)*
2. **Screwdriver set & soldering iron** *(basic assembly)*

---

## 3. Story (Initial Draft — Copy into Hackster Story Editor)

### Overview
Older adults living alone or experiencing memory loss (dementia) face two serious daily risks: **forgetting essential medication** and **accidentally double-dosing**. Existing phone apps assume seniors carry smartphones, while harsh alarm pillboxes cause anxiety and never confirm whether a pill was actually taken.

**CareCue** is a calm, human-centered medication companion built around the **Arduino UNO R4 WiFi**. It separates **caregiver flexibility** from **senior simplicity**:
- **For the senior:** Only **one zero-effort action** — pick up the dispensed dose. No buttons, menus, or smartphone required.
- **For the caregiver:** A mobile-friendly **web app** hosted on the device configures the **exact time for each of the 28 weekly slots** (Morning, Noon, Afternoon, Evening × 7 days) and shows taken/missed history.

### How It Combines Emotion and Motion
- **Motion (Safe 29-Slot Carousel):** A laser-cut 2D acrylic/MDF carousel (**28 dose slots + 1 sealed `Home` position**) driven smoothly by a **28BYJ-48 stepper motor** opens only the scheduled dose while locking away the other 27 slots to prevent accidental double-dosing. Smooth easing curves keep movement gentle and non-startling.
- **Emotion (Warm Face & Family Voice):** The UNO R4 WiFi's built-in **12×8 LED matrix** displays expressive pixel animations (`WARM_GREETING`, `GENTLE_WORRY`, `CELEBRATING`, `ALERT`). A **DFPlayer Mini** plays comforting **pre-recorded voice messages from family members** rather than cold alarm beeps.
- **Zero-Effort Confirmation:** A **VL53L0X ToF / IR sensor** detects automatically when the dose is lifted from the tray, stops reminders, displays a smiling heart animation, plays a thank-you clip, and returns the carousel safely to `Home`.
- **Optional Wearable Alert:** For households with a long-battery smartband (such as a **Xiaomi Smart Band 9 Pro**, 15–21 days battery), an optional local Wi-Fi webhook to a stationary Android hub can trigger gentle wrist vibration alerts — the senior never needs to carry or operate a phone.

### Planned Hardware Architecture
- **Renesas RA4M1 (Arduino UNO R4 WiFi main MCU):** Real-time 28-slot schedule engine, stepper homing & easing, sensor debouncing, audio playback control, and local emotional state machine.
- **Built-in 12×8 LED Matrix:** Expressive companion face.
- **Onboard ESP32-S3 (Wi-Fi):** Responsive caregiver web UI for per-slot scheduling, NTP time sync, Telegram missed-dose alerts, and optional wearable webhook.
- **DS3231 RTC (I²C):** Offline-first accurate timekeeping backup.

### Build Status & Next Steps
This starter project documents the initial architecture and Bill of Materials for the **Emotion in Motion** hardware application. Once hardware is secured, I will publish:
1. 2D laser-cut DXF/SVG files (no 3D printer required)
2. Complete Fritzing schematics and wiring photos
3. Commented Arduino firmware + embedded caregiver Web UI
4. Multi-day testing results and full demo video before **June 27, 2027**.
