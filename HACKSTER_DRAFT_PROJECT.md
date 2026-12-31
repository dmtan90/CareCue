# CareCue — Complete Hackster.io Project Content (Ready to Update)

- **Existing Hackster Draft URL:** `https://www.hackster.io/projects/a0cd3e/edit`
- **Public GitHub Repo:** `https://github.com/dmtan90/emotion`
- **Target Contest:** [Emotion in Motion](https://www.hackster.io/contests/emotion-in-motion)

Use this file to update **every tab** of the existing Hackster.io project (`a0cd3e`).

---

## 1. The Basics (`#basics`)

- **Project Name:**
  `CareCue: A Compassionate, Zero-Effort Medication Companion for Seniors with Memory Loss`
- **Elevator Pitch (short description):**
  `A standalone, Dual-MCU Arduino UNO R4 WiFi 28-dose pill companion with in-browser voice recording, warm 12×8 LED expressions, double-dose protection, dual-chip OTA, and missed-dose caregiver alerts.`
- **Cover Image:** Upload **`assets/carecue_cover.jpg`**
- **Difficulty:** Intermediate
- **Tags:** `arduino`, `uno r4 wifi`, `renesas`, `esp32-s3`, `robotics`, `assistive tech`, `elderly care`, `health`, `iot`

---

## 2. Things / Bill of Materials (`#things`)

> Keep **Arduino UNO R4 WiFi** listed **first** under *Hardware components*. **No DFPlayer Mini, no microSD card, and no extra ESP32 board needed!**

### Hardware components
1. **Arduino UNO R4 WiFi** × 1 *(Dual-MCU on 1 board: **ESP32-S3-MINI-1-N8** with 8 MB Flash + **Renesas RA4M1** with 12-bit DAC & built-in 12×8 LED matrix — requested contest hardware)*
2. **28BYJ-48 5V Stepper Motor + ULN2003 Driver Board** × 1 *(rotates the 29-slot carousel smoothly)*
3. **DS3231 Precision RTC Module (I²C, `0x68`)** × 1 *(fail-safe offline timekeeping backup)*
4. **VL53L0X Time-of-Flight (ToF) Sensor (I²C, `0x29`)** *(or IR obstacle avoidance sensor)* × 1 *(automatic zero-effort pill pickup detection)*
5. **Hall-Effect Sensor Module (A3144 / KY-003)** *(or micro limit switch)* × 1 *(carousel `HOME` position calibration + Ø5×2 mm magnet)*
6. **PAM8403 3W Class-D Audio Amplifier Module** × 1 *(amplifies audio from RA4M1 `DAC A0` — replaces DFPlayer & SD card!)*
7. **3W 4Ω Mini Speaker** × 1 *(clear, warm family voice output)*
8. **1 µF Capacitor** × 1 *(AC coupling on `A0 (DAC)` → `PAM8403 IN_L`)*
9. **470 µF Electrolytic Capacitor** × 1 *(power decoupling across `PAM8403 VCC–GND`)*
10. **3 mm Clear Acrylic & MDF Sheets (Laser-Cut)** × 1 set *(29-slot carousel: 28 dose slots + 1 sealed `HOME` slot, Ø220 mm outer diameter)*
11. **5V DC / 2A Regulated Power Supply** × 1 *(stable power for MCU, stepper, and audio; peak draw ~1,035 mA)*
12. **M3 Brass Standoffs, Screws, Jumper Wires & Perfboard** × 1 kit *(assembly & wiring)*
13. *(Optional)* **Xiaomi Smart Band 9 Pro** *(or any existing commercial smartband, 15–21 days battery)* — for gentle wrist vibration alerts via an optional stationary home notification hub.

### Software apps and online services
1. **Arduino IDE 2.x** *(Renesas RA4M1 real-time firmware)* & **ESP-IDF / Arduino-ESP32 + `esptool`** *(onboard ESP32-S3 host firmware & OTA)*
2. **CareCue Web UI** *(hosted directly on onboard ESP32-S3 for per-slot scheduling & **in-browser voice recording**)*
3. **Telegram Bot API** *(missed-dose caregiver alerts)*
4. **Inkscape / AutoCAD / LightBurn** *(2D laser-cut DXF/SVG files)*
5. **Fritzing** *(optional final circuit diagram polish)*

### Hand tools and fabrication machines
1. **Laser cutter service** *(2D cutting for 3 mm acrylic/MDF — **no 3D printer required**)*
2. **Screwdriver set & soldering iron** *(basic assembly)*

---

## 3. Attachments & Code (`#attachments`)

| Hackster Section | Action / Files to Upload or Link |
|---|---|
| **Schematics and circuit diagrams** | Upload **`assets/carecue_schematic.png`** *(optional bonus: `assets/carecue_schematic.svg`)* |
| **CAD - Enclosures and custom parts** | Upload **`cad/carecue_laser_cut.dxf`** and **`cad/carecue_cad_preview.png`** *(optional: `cad/carecue_laser_cut.svg`)* |
| **Code** | Click **`Link existing repository`** → `https://github.com/dmtan90/emotion` |

---

## 4. Story (`#story` — Copy into Hackster Story Editor)

> **Media placement reminders while editing Story:**
> - Insert **`assets/carecue_cover.jpg`** at the top (or rely on Cover Image).
> - Insert **`assets/carecue_demo_animation.mp4`** under **Demo & Animation** *(Note: if Hackster Story only allows YouTube/Vimeo embeds for inline video, link directly to `https://github.com/dmtan90/emotion/blob/main/assets/carecue_demo_animation.mp4` or upload it to YouTube Unlisted).*
> - Insert **`cad/carecue_cad_preview.png`** under **Mechanical Design (4-Layer Laser-Cut)**.
> - Insert **`assets/carecue_schematic.png`** under **Dual-MCU Electrical Schematic & Power**.

---

### Overview

Older adults living alone or experiencing memory loss (dementia) face two serious daily risks: **forgetting essential medication** and **accidentally double-dosing**. Existing phone apps assume seniors carry smartphones and navigate tiny menus, while harsh alarm pillboxes create anxiety and never tell caregivers whether a pill was actually taken.

**CareCue** is a calm, human-centered **28-dose weekly medication companion** powered by a **single Arduino UNO R4 WiFi** using a clean **Dual-MCU architecture** (zero extra ESP32 boards, zero DFPlayer, zero microSD cards):

- **For the senior:** Only **one zero-effort action** — pick up the dispensed dose. No buttons, menus, or smartphone required.
- **For the caregiver:** A responsive **web/mobile UI** hosted directly on the onboard **ESP32-S3-MINI-1-N8** to configure the **exact hour and minute for each of the 28 weekly slots** (Morning, Noon, Afternoon, Evening × 7 days), **record & upload family voice reminders directly from the browser**, view intake logs, and push **remote OTA firmware updates** to both chips.

*(Image: `assets/carecue_cover.jpg` — CareCue laser-cut MDF & clear acrylic prototype concept)*

---

### Why Dual-MCU on a Single UNO R4 WiFi?

Most projects treat the UNO R4 WiFi's onboard **ESP32-S3** purely as a passive Wi-Fi modem. CareCue unlocks **both** microcontrollers working together over the internal `TXB0108DQSR` logic-level UART bridge:

- **`ESP32-S3-MINI-1-N8` (Host / Network / Storage / OTA Brain):** Runs the responsive CareCue Web UI, stores uploaded voice reminders directly in **8 MB Quad SPI Flash (LittleFS)**, syncs NTP time, sends **Telegram** alerts and optional **Mi Band 9 Pro** webhooks, and manages **dual-chip remote OTA** (updating both itself and the RA4M1!). Because it interacts with zero external GPIO modules, no extra breakout pins are needed.
- **`Renesas RA4M1` (Real-Time Motion, Sensor & Safety Controller):** Drives the **29-slot stepper carousel** with smooth easing, reads `Hall HOME`, `VL53L0X ToF`, and `DS3231 RTC`, renders **12×8 LED matrix** expressions, streams voice audio out via its **12-bit `DAC (A0)` → `PAM8403` amp**, and continues dispensing safely **even if Wi-Fi drops or the ESP32-S3 is restarting during an OTA update**.

---

### Demo & Animation Video

Watch the 18-second HD animation illustrating CareCue's **4-layer laser-cut assembly** and **end-to-end daily workflow**:

- **Video file:** `assets/carecue_demo_animation.mp4` (1280×720, 20 fps, H.264, 564 KB)
- **Direct link:** `https://github.com/dmtan90/emotion/blob/main/assets/carecue_demo_animation.mp4`

---

### How CareCue Works (End-to-End Workflow)

```text
[Weekly Setup by Caregiver]
  Open hinged clear top lid → load 28 doses (Morning / Noon / Afternoon / Evening × 7 days)
  Open CareCue Web UI on phone/PC → set exact time per slot + record family voice clip
  (stored directly in ESP32-S3 8 MB Flash — no SD card removal!)
        │
        ▼
[1. Scheduled Dose Time (DS3231 RTC + NTP)]
  ESP32-S3 triggers RA4M1 over internal UART (or RA4M1 fires offline via RTC backup)
  28BYJ-48 stepper smoothly rotates 29-slot carousel to open ONLY the current slot
  (other 27 slots stay safely locked to prevent double-dosing!)
  • Built-in 12×8 LED matrix blinks & smiles warmly
  • ESP32-S3 streams voice clip → RA4M1 DAC (A0) → PAM8403 → 3W speaker
  • Optional: Wi-Fi webhook → stationary Android hub → Xiaomi Smart Band 9 Pro vibrates gently
        │
        ▼
[2. Automatic Dispensing]
  Medication drops through the single 13.5° wedge chute into the front pickup tray
  • VL53L0X ToF sensor detects: DOSE READY IN TRAY
        │
        ▼
[3. Zero-Effort Pickup (Only 1 Action)]
  Senior simply picks up the medication — no buttons, no phone
  • VL53L0X ToF sensor confirms removal → stops reminders
  • 12×8 LED matrix shows a happy GREEN HEART + chime ("Thank you, Dad!")
  • Dose logged as TAKEN → carousel smoothly returns to sealed HOME slot
        │
        ▼
[4. Missed-Dose Safety Fallback (> 30 min)]
  If uncollected after configurable timeout:
  • Gentle worry face + soft repeat reminder (never harsh or scolding)
  • ESP32-S3 sends Wi-Fi Telegram alert to remote family caregivers
```

---

### Emotional State Machine (`Emotion in Motion`)

| State | Trigger | 12×8 LED Matrix | Audio / Motion |
|---|---|---|---|
| `IDLE` | Between doses | Subtle sleeping/blinking eyes | Carousel sealed at `HOME` |
| `WARM_GREETING` | Slot time reached | Warm smiling face | Smooth rotation to slot + family voice prompt + optional wrist vibration |
| `GENTLE_WORRY` | Uncollected after ~10–15 min | Soft worried brow | Gentle repeat voice reminder |
| `CELEBRATING` | Dose lifted from tray | Glowing heart / smile | *"Thank you!"* clip + smooth return to `HOME` |
| `CAREGIVER_ALERT` | Uncollected after ~30 min | Alert icon | Sends Telegram alert via ESP32-S3 Wi-Fi |

---

### Mechanical Design: 4-Layer Laser-Cut (No 3D Printer Required)

All structural parts are cut from flat **3 mm Clear Acrylic** and **3 mm MDF/Plywood** using finger-joints, interlocking slot-tabs, and M3 brass standoffs:

1. **Layer 4 — Clear Acrylic Top Lid (`Ø 220 mm`, 3 mm):** Hinged lid for weekly 28-dose refills; transparent so caregivers see remaining doses at a glance.
2. **Layer 3 — 29-Slot Rotating Carousel (no bottom):** Two concentric rings (`R_in = 55 mm`, `R_out = 105 mm`) joined by **29 radial slot-tab divider fins** (`50 × 25 mm`, `12.41°` per slot → `~14.3 mm` mid-width clearance, comfortably fitting 3–6 pills per dose).
3. **Layer 2 — Fixed Drop Plate (`Ø 220 mm`, 3 mm):** Stationary base with a **single `13.5°` wedge drop chute** leading down a 35°–40° acrylic chute into the front tray, plus Hall sensor (`HOME`) mount.
4. **Layer 1 — Electronics Base (`230 × 260 × 55 mm`):** Houses `28BYJ-48` stepper, `ULN2003`, `DS3231 RTC`, `PAM8403` audio amp, and `5V 2A` power rail. Angled front bezel (`~70°`) exposes the **Arduino UNO R4 WiFi 12×8 LED matrix**, `3W` speaker grille, and recessed pickup tray.

*(Image: `cad/carecue_cad_preview.png` — 1:1 mm laser-cut CAD sheet; download `cad/carecue_laser_cut.dxf` & `.svg` in repo)*

---

### Electrical Schematic & Pin Mapping

*(Image: `assets/carecue_schematic.png` — vector SVG available at `assets/carecue_schematic.svg`)*

| Module | Pins | Arduino UNO R4 WiFi | Notes |
|---|---|---|---|
| **ULN2003 (28BYJ-48)** | `IN1–IN4` | `D8–D11` | Half-step easing; **external 5V rail** |
| **Hall Sensor (A3144)** | `OUT` | `D2 (INT)` | `INPUT_PULLUP` for `HOME` calibration |
| **PAM8403 Audio Amp** | `IN_L` | **`A0 (DAC)`** via **1 µF cap** | Streams voice from ESP32-S3 LittleFS; **470 µF cap** on 5V/GND |
| **DS3231 RTC** | `SDA` / `SCL` | `A4` / `A5` | I²C **`0x68`**, CR2032 offline backup |
| **VL53L0X ToF** | `SDA` / `SCL` | `A4` / `A5` | I²C **`0x29`**, 3.3V *(alt: IR → `D3`)* |
| **12×8 LED Matrix** | Built-in | Internal (`Arduino_LED_Matrix.h`) | Zero external wiring |

**Power Budget:** Average ~165 mA, Peak ~1,035 mA → **`5V DC / 2A` adapter** provides nearly 2× headroom. **Common GND** must be shared across UNO R4 WiFi, ULN2003, and PAM8403. *(Pins `D0/D1` remain completely free!)*

---

### Optional Wearable Layer (Xiaomi Smart Band 9 Pro)

A DIY wristband requiring daily charging is impractical for seniors with memory loss. CareCue therefore treats commercial long-battery wearables as an **optional companion module**:
- Tested target: **Xiaomi Smart Band 9 Pro** (**15–21 days battery**, waterproof).
- Via an optional **stationary Android hub** plugged in near the dispenser (the senior never touches or carries the phone), the ESP32-S3 sends a local Wi-Fi webhook to trigger gentle wrist vibration and large-icon alerts when a dose is ready.

---

### Build Status & Roadmap

- [x] Dual-MCU architecture & 28-dose/29-slot mechanical concept (`assets/carecue_cover.jpg`)
- [x] 1:1 mm laser-cut CAD files (`cad/carecue_laser_cut.dxf`, `.svg`, `carecue_cad_preview.png`)
- [x] Dual-MCU schematic, netlist & power budget (`assets/carecue_schematic.png`, `.svg`, `SCHEMATICS.md`)
- [x] 4-layer assembly & operation animation video (`assets/carecue_demo_animation.mp4`)
- [ ] Cut 3 mm acrylic/MDF sheets & order remaining parts (Feb 2027)
- [ ] Assemble hardware, validate homing, anti-jam chute & `DAC A0` + `PAM8403` audio (Mar 2027)
- [ ] Firmware: ESP32-S3 Web UI + voice upload (LittleFS) + Dual-MCU OTA + RA4M1 state machine (Apr 2027)
- [ ] Optional Mi Band 9 Pro bridge + multi-day testing (May 2027)
- [ ] Final Fritzing polish, real hardware photos, demo video & submission before **June 27, 2027**
