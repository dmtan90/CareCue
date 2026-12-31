# CareCue — Complete 2-Sheet Laser-Cut CAD Package (Rev 2.0)

Designed for **3 mm Clear Acrylic** (`Sheet 1/2`) + **3 mm MDF / Plywood** (`Sheet 2/2`) + **0.8–1.0 mm clear PET/PVC strips** for the cylindrical drum walls — **no 3D printer required**, scaled **1:1 in millimeters**.

> **Step-by-step assembly animation (20s HD MP4):** [`../assets/carecue_assembly_animation.mp4`](../assets/carecue_assembly_animation.mp4)

## Sheet 1/2 — 29-Slot Circular Carousel, Fixed Drop Plate & Hinged Lid (3 mm Clear Acrylic)

![CareCue Sheet 1/2 — Carousel & Lid](./carecue_sheet1_preview.png)

- [`carecue_sheet1_carousel.dxf`](./carecue_sheet1_carousel.dxf) — AutoCAD DXF (R12, mm)
- [`carecue_sheet1_carousel.svg`](./carecue_sheet1_carousel.svg) — 1:1 mm vector SVG (red = cut lines)
- **Parts:**
  1. **Fixed Drop Plate** (`Ø224 mm`, ×1) — single `13.5°` wedge drop chute, `28BYJ-48` mount, Hall `HOME` sensor notch.
  2. **Carousel Bottom Ring** (`Ø222 mm`, ×1) — **no bottom**, `29` dual radial tab slots (slides smoothly over Fixed Drop Plate).
  3. **Carousel Top Ring + 4-Spoke Hub** (×1) — **4 solid spokes** connecting to a central `5 mm` D-shaft hole that couples directly to the `28BYJ-48` stepper!
  4. **Clear Acrylic Hinged Lid** (`Ø224 mm`, ×1) — rear hinge holes + front finger-lift hole.
  5. **Radial Divider Fins** (**×29 pcs**, `57 × 25 mm`, 3 mm) — interlocking **top & bottom tabs** that lock vertically between Ring #2 and Ring #3.
  6. **Cylindrical Wall Strips** *(cut from `0.8–1.0 mm` flexible clear PET/PVC sheet — no heat bending required!)*:
     - **Outer wall strip:** `685 × 25 mm` (wraps around `R = 109 mm`)
     - **Inner wall strip:** `327 × 25 mm` (wraps around `R = 52 mm`)

### How the 29-Slot Circular Drum Is Built
1. Slot all **29 divider fins (#5)** vertically into **Bottom Ring (#2)**.
2. Press **Top Ring + 4-Spoke Hub (#3)** down onto the top tabs of all 29 fins (add a drop of acrylic glue per joint).
3. Wrap the **outer PET/PVC strip (`685 × 25 mm`)** around the outside edge and the **inner strip (`327 × 25 mm`)** around the inside edge so pills can **never** spill sideways or inward.
4. Set the finished drum over the **Fixed Drop Plate (#1)** and connect the center D-shaft hub to the `28BYJ-48` stepper shaft!

---

## Sheet 2/2 — Complete Enclosure Box, Pickup Tray & Drop Chute (3 mm MDF / Acrylic)

![CareCue Sheet 2/2 — Enclosure Box](./carecue_sheet2_preview.png)

- [`carecue_sheet2_enclosure.dxf`](./carecue_sheet2_enclosure.dxf) — AutoCAD DXF (R12, mm)
- [`carecue_sheet2_enclosure.svg`](./carecue_sheet2_enclosure.svg) — 1:1 mm vector SVG
- **Parts:**
  1. **Bottom Base Plate** (`230 × 260 mm`, ×1) — finger-joints + internal PCB mounting holes (`ULN2003`, `DS3231`, `PAM8403`).
  2. **Top Surround Plate** (`230 × 260 mm`, ×1) — `Ø226 mm` circular opening for the recessed Carousel + rear hinge holes.
  3. **Left Side Wall** (`260 × 70 mm`, ×1)
  4. **Right Side Wall** (`260 × 70 mm`, ×1)
  5. **Back Wall** (`230 × 70 mm`, ×1) — `Ø11 mm` `5V 2A` DC jack hole + ventilation slots.
  6. **Front Bezel Panel** (`230 × 82 mm`, ×1) — `UNO R4 WiFi` 12×8 LED matrix cutout, `3W` speaker grille, lower pickup tray window.
  7. **Pickup Tray Sub-Assembly** — floor (`186 × 52 mm`, ×1), backstop (`186 × 24 mm`, ×1), side cheeks (`52 × 24 mm`, ×2).
  8. **35° Drop Chute Sub-Assembly** — chute floor (`62 × 52 mm`, ×1), triangular side walls (×2).

> **Laser-cutting note:** Test 1 slot-tab joint first to dial in your laser cutter's kerf (`~0.1–0.15 mm`).
