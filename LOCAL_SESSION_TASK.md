# Local Session Task — Update Existing CareCue Project on Hackster.io

> **For Local Agent / Browser Session:** Pull the latest `main` branch of `dmtan90/emotion`, then read this file together with [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md).

## Objective

Update the existing Hackster.io draft project **`https://www.hackster.io/projects/a0cd3e/edit`** with **all completed descriptions, images, animation video, workflow, CAD files, and electrical schematic**, then verify the **Apply for hardware** form uses this URL for **Question 7**.

- **Existing Hackster Draft Edit URL:** `https://www.hackster.io/projects/a0cd3e/edit`
- **Public GitHub Repo:** `https://github.com/dmtan90/emotion`
- **Hardware application deadline:** **January 10, 2027 at 11:59 PM PT** (**January 11, 2027 at 14:59 ICT**)

---

## Step 1 — Pull Latest Repo Assets

Ensure the local workspace has the latest `main` branch with:
- `assets/carecue_cover.jpg` (cover image)
- `assets/carecue_schematic.png` & `assets/carecue_schematic.svg` (electrical schematic)
- `assets/carecue_demo_animation.mp4` (18s HD assembly & workflow animation, 564 KB)
- `cad/carecue_laser_cut.dxf`, `cad/carecue_laser_cut.svg`, `cad/carecue_cad_preview.png` (1:1 mm laser-cut CAD)
- `HACKSTER_DRAFT_PROJECT.md`, `DESIGN_AND_ASSEMBLY.md`, `SCHEMATICS.md`

---

## Step 2 — Update Every Tab on `hackster.io/projects/a0cd3e/edit`

Ensure the user is logged into Hackster.io, then update and click **`Save changes`** on each tab:

1. **The Basics (`#basics`):**
   - Confirm **Project Name**, **Elevator Pitch**, **Difficulty**, and **Tags** match Section 1 of [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md).
   - Confirm **Cover Image** is uploaded: `assets/carecue_cover.jpg`.

2. **Things / BOM (`#things`):**
   - Confirm **`Arduino UNO R4 WiFi`** is listed **first** under *Hardware components*.
   - **Remove** `DFPlayer Mini` and `MicroSD Card` if still present from the previous draft!
   - Add/verify the complete Hardware, Software, and Hand Tools lists from Section 2 of [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md) (including **`PAM8403 3W Class-D Audio Amplifier`**, **`1 µF capacitor`**, **`470 µF capacitor`**, `VL53L0X ToF`, `DS3231 RTC`, `Hall A3144`, `28BYJ-48 + ULN2003`, `5V 2A PSU`, laser-cut acrylic/MDF, and optional `Xiaomi Smart Band 9 Pro`).

3. **Attachments & Code (`#attachments`):**
   - **Schematics and circuit diagrams:** Upload **`assets/carecue_schematic.png`** *(and optionally `assets/carecue_schematic.svg`)*.
   - **CAD - Enclosures and custom parts:** Upload **`cad/carecue_laser_cut.dxf`** and **`cad/carecue_cad_preview.png`**.
   - **Code:** Click **`Link existing repository`** → `https://github.com/dmtan90/emotion`.

4. **Story (`#story`):**
   - Replace/update the Story editor with the complete content from **Section 4 (`Story`)** of [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md), including:
     - Overview & Caregiver vs Senior design philosophy
     - **End-to-End Workflow** diagram (Weekly setup → Dispense → Pickup → Missed-dose escalation)
     - **Emotional State Machine** table
     - **4-Layer Laser-Cut Mechanical Design & Assembly Steps**
     - **Electrical Pin Mapping & Power Budget**
     - **Optional Xiaomi Smart Band 9 Pro** integration
     - **Build Status & Roadmap**
   - **Embed images inside Story** where indicated:
     - `assets/carecue_cover.jpg`
     - `cad/carecue_cad_preview.png`
     - `assets/carecue_schematic.png`
   - **Video (`assets/carecue_demo_animation.mp4`):**
     - If Hackster's editor allows direct MP4 upload, upload `assets/carecue_demo_animation.mp4`.
     - If Hackster only supports YouTube/Vimeo embeds inline, keep the direct GitHub video link `https://github.com/dmtan90/emotion/blob/main/assets/carecue_demo_animation.mp4` in the Story and notify the user that they can upload the MP4 to YouTube (Unlisted) if they want an inline player.

5. Click **`Save changes`** after editing each tab!

---

## Step 3 — Verify Hardware Application Form (If Not Submitted Yet)

Open `https://www.hackster.io/contests/emotion-in-motion` → **Apply for hardware** tab:
- Verify **Q7** contains the Hackster project link (`https://www.hackster.io/projects/a0cd3e` or its published slug).
- Verify **Q1–Q6** match [`HARDWARE_APPLICATION.md`](./HARDWARE_APPLICATION.md).
- **Pause and ask the user** before clicking **`Submit idea`** if personal details in **Q8 (`Tell us about yourself`)** or the two confirmation checkboxes still need user review.

---

## Verification Checklist

- [ ] Cover image (`assets/carecue_cover.jpg`) visible on project `#basics`.
- [ ] `Arduino UNO R4 WiFi` listed first in **Things / BOM** (`#things`).
- [ ] Schematic (`assets/carecue_schematic.png`) uploaded under **Schematics and circuit diagrams**.
- [ ] CAD files (`cad/carecue_laser_cut.dxf`, `cad/carecue_cad_preview.png`) uploaded under **CAD - Enclosures and custom parts**.
- [ ] GitHub repo (`https://github.com/dmtan90/emotion`) linked under **Code**.
- [ ] Story updated with full description, workflow, embedded images, video link/embed, pin mapping, and roadmap.
- [ ] All tabs saved (`Save changes`).
