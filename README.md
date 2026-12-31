# CareCue — Emotion in Motion (Hackster.io × Renesas × Arduino)

![CareCue concept device](./assets/carecue_cover.jpg)

A standalone, empathetic **28-dose weekly medication companion** powered by the **Arduino UNO R4 WiFi** (Renesas RA4M1), designed for older adults and people living with memory loss (dementia).

- **Contest:** [Emotion in Motion](https://www.hackster.io/contests/emotion-in-motion)
- **Key Deadlines:**
  - Hardware application: **Jan 10, 2027 at 11:59 PM PT** (Jan 11, 2027 at 14:59 ICT)
  - Final submission: **Jun 27, 2027 at 11:59 PM PDT** (Jun 28, 2027 at 13:59 ICT)

## Core Design Highlights
- **Dual-MCU on 1 board (`Arduino UNO R4 WiFi`):** **`ESP32-S3-MINI-1-N8`** (8 MB Flash, LittleFS) acts as the host/web/storage/OTA brain, while **`Renesas RA4M1`** handles real-time motion, sensors, LED matrix, 12-bit DAC audio, and offline fail-safe scheduling
- **28 weekly doses** (Morning, Noon, Afternoon, Evening × 7 days) in a **29-slot 2D laser-cut carousel** (28 dose slots + 1 sealed `Home` slot, no 3D printer required)
- **Caregiver Web UI & Voice Upload:** configure exact per-slot times, view intake logs, and record family voice reminders directly from a browser (**no DFPlayer Mini or SD card needed!**)
- **Zero-effort senior UX:** pick up the dispensed medication — no buttons, menus, or smartphone needed
- **Emotion in Motion:** built-in **12×8 LED matrix** expressions + **`DAC (A0)` → `PAM8403` audio amp** family voice reminders + smooth stepper easing
- **Offline-first & remote OTA:** DS3231 RTC backup + Telegram caregiver alerts + dual-chip remote OTA updates
- **Optional wearable layer:** integrates with an existing long-battery smartband (e.g., **Xiaomi Smart Band 9 Pro**, 15–21 days battery) via a stationary home notification bridge

## Repository Files
- [`HARDWARE_APPLICATION.md`](./HARDWARE_APPLICATION.md) — Complete English answers matching every field of the *Apply for hardware* form.
- [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md) — Copy-paste starter content (Basics, BOM, Story) for Hackster.io's *Create Project* page.
- [`DESIGN_AND_ASSEMBLY.md`](./DESIGN_AND_ASSEMBLY.md) — 4-layer laser-cut acrylic/MDF mechanical design, Arduino UNO R4 WiFi wiring pinout, and step-by-step assembly guide.
- [`SCHEMATICS.md`](./SCHEMATICS.md) — Electrical schematic diagram, complete netlist, and 5V 2A power budget.
- [`cad/`](./cad/) — Complete 2-sheet 1:1 mm laser-cut CAD package (Rev 2.0):
  - **Sheet 1/2 (Carousel, Drop Plate & Lid):** [`carecue_sheet1_carousel.dxf`](./cad/carecue_sheet1_carousel.dxf) / [`preview.png`](./cad/carecue_sheet1_preview.png)
  - **Sheet 2/2 (Enclosure Box, Tray & Chute):** [`carecue_sheet2_enclosure.dxf`](./cad/carecue_sheet2_enclosure.dxf) / [`preview.png`](./cad/carecue_sheet2_preview.png)
- [`LOCAL_SESSION_TASK.md`](./LOCAL_SESSION_TASK.md) — Step-by-step handoff instructions for a local browser session to create the Hackster draft and complete the hardware application.
- [`assets/carecue_cover.jpg`](./assets/carecue_cover.jpg) — Concept cover image for the Hackster.io project page.
- [`assets/carecue_schematic.png`](./assets/carecue_schematic.png) / [`.svg`](./assets/carecue_schematic.svg) — Electrical schematic diagram.
- [`assets/carecue_demo_animation.mp4`](./assets/carecue_demo_animation.mp4) — 18s HD (1280×720, H.264) animation video illustrating 4-layer laser-cut overview and end-to-end CareCue operation.
- [`assets/carecue_assembly_animation.mp4`](./assets/carecue_assembly_animation.mp4) — 20s HD (1280×720, H.264) step-by-step animation showing how to assemble the **29-slot circular drum (Sheet 1/2)** and **full MDF enclosure box (Sheet 2/2)**.
- [`LICENSE`](./LICENSE) — Repository license.
