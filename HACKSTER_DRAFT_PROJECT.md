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
  `A standalone, Arduino UNO R4 WiFi–powered 28-dose weekly pill companion that greets seniors with warm LED expressions and a familiar family voice, prevents double-dosing, and alerts caregivers if a dose is missed.`
- **Cover Image:** Upload **`assets/carecue_cover.jpg`**
- **Difficulty:** Intermediate
- **Tags:** `arduino`, `uno r4 wifi`, `renesas`, `robotics`, `assistive tech`, `elderly care`, `health`, `iot`

---

## 2. Things / Bill of Materials (`#things`)

> Keep **Arduino UNO R4 WiFi** listed **first** under *Hardware components*.

### Hardware components
1. **Arduino UNO R4 WiFi** × 1 *(Renesas RA4M1 + ESP32-S3 + built-in 12×8 LED matrix — requested contest hardware)*
2. **28BYJ-48 5V Stepper Motor + ULN2003 Driver Board** × 1 *(rotates the 29-slot carousel smoothly)*
3. **DS3231 Precision RTC Module (I²C, `0x68`)** × 1 *(offline backup timekeeping)*
4. **VL53L0X Time-of-Flight (ToF) Sensor (I²C, `0x29`)** *(or IR obstacle avoidance sensor)* × 1 *(automatic zero-effort pill pickup detection)*
5. **Hall-Effect Sensor Module (A3144 / KY-003)** *(or micro limit switch)* × 1 *(carousel `HOME` position calibration + Ø5×2 mm magnet)*
6. **DFPlayer Mini MP3 Player Module** × 1 *(plays pre-recorded family voice reminders)*
7. **MicroSD Card (FAT32)** × 1 *(stores family voice clips & gentle chimes)*
8. **3W 4Ω Mini Speaker** × 1 *(clear, warm audio output)*
9. **3 mm Clear Acrylic & MDF Sheets (Laser-Cut)** × 1 set *(29-slot carousel: 28 dose slots + 1 sealed `HOME` slot, Ø220 mm outer diameter)*
10. **5V DC / 2A Regulated Power Supply** × 1 *(stable power for MCU, stepper, and audio; peak draw ~1,035 mA)*
11. **1 kΩ Resistor** × 1 *(series protection on UNO `D1 (TX1)` → DFPlayer `RX`)*
12. **470 µF Electrolytic Capacitor** × 1 *(decoupling across DFPlayer `VCC–GND`)*
13. **M3 Brass Standoffs, Screws, Jumper Wires & Perfboard** × 1 kit *(assembly & wiring)*
14. *(Optional)* **Xiaomi Smart Band 9 Pro** *(or any existing commercial smartband, 15–21 days battery)* — for gentle wrist vibration alerts via an optional stationary home notification hub.

### Software apps and online services
1. **Arduino IDE 2.x** *(with Arduino UNO R4 Boards package)*
2. **CareCue Web UI** *(hosted directly by the onboard ESP32-S3 for per-slot time configuration)*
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
> - Insert **`assets/carecue_demo_animation.mp4`** under **Demo & Animation** *(Note: if Hackster Story only allows YouTube/Vimeo embeds for inline video, upload `assets/carecue_demo_animation.mp4` to YouTube as Unlisted first or link directly to the GitHub MP4: `https://github.com/dmtan90/emotion/blob/main/assets/carecue_demo_animation.mp4`).*
> - Insert **`cad/carecue_cad_preview.png`** under **Mechanical Design (4-Layer Laser-Cut)**.
> - Insert **`assets/carecue_schematic.png`** under **Electrical Schematic & Power**.

---

### Overview

Older adults living alone or experiencing memory loss (dementia) face two serious daily risks: **forgetting essential medication** and **accidentally double-dosing**. Existing phone apps assume seniors carry smartphones and navigate tiny menus, while harsh alarm pillboxes create anxiety and never tell caregivers whether a pill was actually taken.

**CareCue** is a calm, human-centered **28-dose weekly medication companion** powered by the **Arduino UNO R4 WiFi** (Renesas RA4M1 + ESP32-S3). It cleanly separates **caregiver flexibility** from **senior simplicity**:

- **For the senior:** Only **one zero-effort action** — pick up the dispensed dose. No buttons, menus, or smartphone required.
- **For the caregiver:** A responsive **web/mobile UI** hosted directly on the onboard ESP32-S3 to configure the **exact hour and minute for each of the 28 weekly slots** (Morning, Noon, Afternoon, Evening × 7 days), skip/enable slots, and view intake logs.

*(Image: `assets/carecue_cover.jpg` — CareCue laser-cut MDF & clear acrylic prototype concept)*

---

### Demo & Animation Video

Watch the 18-second HD animation illustrating CareCue's **4-layer laser-cut assembly** and **end-to-end daily workflow**:

- **Video file:** `assets/carecue_demo_animation.mp4` (1280×720, 20 fps, H.264, 564 KB)
- **Direct link:** `https://github.com/dmtan90/emotion/blob/main/assets/carecue_demo_animation.mp4`

*(Upload/embed video here in Hackster Story editor.)*

---

### How CareCue Works (End-to-End Workflow)

```text
[Weekly Setup by Caregiver]
  Open hinged clear top lid → load 28 doses (Morning / Noon / Afternoon / Evening × 7 days)
  Open CareCue Web UI on phone/PC → set exact time & active status for each slot
        │
        ▼
[1. Scheduled Dose Time (DS3231 RTC + NTP)]
  28BYJ-48 stepper smoothly rotates 29-slot carousel to open ONLY the current slot
  (other 27 slots stay safely locked to prevent double-dosing!)
  • Built-in 12×8 LED matrix blinks & smiles warmly
  • DFPlayer Mini plays pre-recorded family voice ("Dad, time for your morning medicine!")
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

Instead of relying on intrusive cameras or cloud surveillance, CareCue uses **calm, privacy-first local intelligence** on the Renesas RA4M1:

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
4. **Layer 1 — Electronics Base (`230 × 260 × 55 mm`):** Houses `28BYJ-48` stepper, `ULN2003`, `DS3231 RTC`, `DFPlayer Mini`, and `5V 2A` power rail. Angled front bezel (`~70°`) exposes the **Arduino UNO R4 WiFi 12×8 LED matrix**, `3W` speaker grille, and recessed pickup tray.

*(Image: `cad/carecue_cad_preview.png` — 1:1 mm laser-cut CAD sheet; download `cad/carecue_laser_cut.dxf` & `.svg` in repo)*

#### Quick Assembly Steps
1. Mount the **Arduino UNO R4 WiFi** onto the angled front bezel using 4× M3 brass standoffs (add a thin frosted acrylic diffuser over the 12×8 matrix if desired) and mount the `3W` speaker behind the grille.
2. Secure the `ULN2003`, `DS3231`, `DFPlayer Mini`, and 5V/GND distribution protoboard inside Layer 1; bolt the `28BYJ-48` stepper centered beneath Layer 2.
3. Attach the 35°–40° acrylic drop chute from Layer 2's cutout down to the front pickup tray and angle the `VL53L0X ToF` sensor into the tray.
4. Mount the `A3144` Hall sensor beneath Layer 2, glue a Ø5×2 mm magnet on the `HOME` slot wall, and seat the 29-slot carousel on the stepper shaft with smooth glide pads around the rim.
5. Wire everything cleanly, run unit tests (I²C scan `0x68`/`0x29` → homing & 29-slot indexing → dummy pill drop → audio → LED matrix & Web UI).
6. Attach the hinged Layer 4 clear acrylic top lid.

---

### Electrical Schematic & Pin Mapping

*(Image: `assets/carecue_schematic.png` — vector SVG available at `assets/carecue_schematic.svg`)*

| Module | Pins | Arduino UNO R4 WiFi | Notes |
|---|---|---|---|
| **ULN2003 (28BYJ-48)** | `IN1–IN4` | `D8–D11` | Half-step easing; **external 5V rail** |
| **Hall Sensor (A3144)** | `OUT` | `D2 (INT)` | `INPUT_PULLUP` for `HOME` calibration |
| **DFPlayer Mini** | `TX` / `RX` | `D0 (RX1)` / `D1 (TX1)` via **1 kΩ resistor** | Dedicated `Serial1`; **470 µF cap** on 5V/GND |
| **DS3231 RTC** | `SDA` / `SCL` | `A4` / `A5` | I²C **`0x68`**, CR2032 offline backup |
| **VL53L0X ToF** | `SDA` / `SCL` | `A4` / `A5` | I²C **`0x29`**, 3.3V *(alt: IR → `D3`)* |
| **12×8 LED Matrix** | Built-in | Internal (`Arduino_LED_Matrix.h`) | Zero external wiring |

**Power Budget:** Average ~170 mA, Peak ~1,035 mA → **`5V DC / 2A` adapter** provides nearly 2× headroom. **Common GND** must be shared across UNO R4 WiFi, ULN2003, and DFPlayer Mini.

---

### Optional Wearable Layer (Xiaomi Smart Band 9 Pro)

A DIY wristband requiring daily charging is impractical for seniors with memory loss. CareCue therefore treats commercial long-battery wearables as an **optional companion module**:
- Tested target: **Xiaomi Smart Band 9 Pro** (**15–21 days battery**, waterproof).
- Via an optional **stationary Android hub** plugged in near the dispenser (the senior never touches or carries the phone), the ESP32-S3 sends a local Wi-Fi webhook to trigger gentle wrist vibration and large-icon alerts when a dose is ready.

---

### Build Status & Roadmap

- [x] Architecture & 28-dose/29-slot mechanical concept (`assets/carecue_cover.jpg`)
- [x] 1:1 mm laser-cut CAD files (`cad/carecue_laser_cut.dxf`, `.svg`, `carecue_cad_preview.png`)
- [x] Electrical schematic, netlist & power budget (`assets/carecue_schematic.png`, `.svg`, `SCHEMATICS.md`)
- [x] 4-layer assembly & operation animation video (`assets/carecue_demo_animation.mp4`)
- [ ] Order remaining parts & cut 3 mm acrylic/MDF sheets (Feb 2027)
- [ ] Assemble hardware, validate homing & anti-jam drop chute (Mar 2027)
- [ ] Firmware: RA4M1 state machine, 12×8 animations, DFPlayer voice, ESP32-S3 Web UI & Telegram alerts (Apr 2027)
- [ ] Optional Mi Band 9 Pro bridge + multi-day testing (May 2027)
- [ ] Final Fritzing polish, real hardware photos, demo video & submission before **June 27, 2027**
