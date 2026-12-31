# Local Session Task — Submit CareCue Hardware Application on Hackster.io

> **For Local Agent / Browser Session:** Read this file together with [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md) and [`HARDWARE_APPLICATION.md`](./HARDWARE_APPLICATION.md) in the same repository.

## Objective

**Autonomously create and fill in the complete starter project on Hackster.io for Q7** using [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md), retrieve its resulting Hackster project URL, and **automatically paste that URL into Question 7** of the **Apply for hardware** form on the **Emotion in Motion** contest page (then fill Q1–Q6 from [`HARDWARE_APPLICATION.md`](./HARDWARE_APPLICATION.md)).

- **Contest page:** `https://www.hackster.io/contests/emotion-in-motion`
- **Hardware application deadline:** **January 10, 2027 at 11:59 PM PT** (**January 11, 2027 at 14:59 ICT**)
- **Final submission deadline (if selected):** **June 27, 2027 at 11:59 PM PDT**
- **Return/notification deadline (if unable to submit):** Email `help@hackster.io` by **June 12, 2027**
- **Limit:** 1 hardware application per user.

---

## Step 1 — Autonomously Create & Fill the Hackster.io Project (for Q7)

**Do this without asking the user to copy-paste manually:**

1. Ensure the user is logged into their Hackster.io account in the local browser (if not logged in, pause once for login and then continue).
2. Go to [Hackster.io](https://www.hackster.io/) and click **"Create Project"** (blue button in the top-right header).
3. Fill in **every section** of the project directly from [`HACKSTER_DRAFT_PROJECT.md`](./HACKSTER_DRAFT_PROJECT.md):
   - **Project Name:** `CareCue: A Compassionate, Zero-Effort Medication Companion for Seniors with Memory Loss`
   - **Elevator Pitch (short description):** Copy from Section 1 (`The Basics`).
   - **Cover Image:** Upload [`assets/carecue_cover.jpg`](./assets/carecue_cover.jpg) (concept render of the laser-cut CareCue enclosure).
   - **Schematics (optional during draft, great bonus):** Upload [`assets/carecue_schematic.png`](./assets/carecue_schematic.png) (and reference [`SCHEMATICS.md`](./SCHEMATICS.md)).
   - **Tags:** `arduino`, `uno r4 wifi`, `renesas`, `robotics`, `assistive tech`, `elderly care`, `health`, `iot`
   - **Things / BOM (CRITICAL):** Add **`Arduino UNO R4 WiFi`** **first** under *Hardware components*, then add the remaining core components (28BYJ-48 + ULN2003, DS3231 RTC, VL53L0X/IR sensor, Hall-effect sensor, DFPlayer Mini, microSD card, 3W speaker, 3 mm laser-cut acrylic/MDF, 5V 2A PSU, jumper wires/standoffs, and optional Xiaomi Smart Band 9 Pro).
   - **Software apps & online services:** Add Arduino IDE 2.x, CareCue Web UI, Telegram Bot API, Fritzing, Inkscape/CAD.
   - **Story:** Copy the initial draft from Section 3 (`Story`).
4. Save the draft (or publish if required for the link to be accessible to judges—verify the URL opens properly when logged in; note whether the link is public/shareable).
5. Copy the resulting **Hackster project URL** (`https://www.hackster.io/...`).
   - **Important:** Do **NOT** use GitHub, Google Drive, or a personal website link.

---

## Step 2 — Fill Out the "Apply for hardware" Form

1. Navigate to `https://www.hackster.io/contests/emotion-in-motion` and open the **"Apply for hardware"** tab.
2. Fill in each field verbatim from [`HARDWARE_APPLICATION.md`](./HARDWARE_APPLICATION.md):
   1. **Title of your idea** *(87 / 140 chars)* → Section 1
   2. **What are you going to build?** → Section 2
   3. **What problem is it going to solve? How is it different from existing solutions? Why is it useful?** → Section 3
   4. **How will your project include emotion? ...** → Section 4
   5. **How will your project include motion? ...** → Section 5
   6. **How does your solution work? What are the main features? Please specify how you will use the Arduino UNO R4 WiFi in your solution.** → Section 6
   7. **Hackster project link (with BOM including Arduino UNO R4 WiFi):** → Paste the URL copied in **Step 1**.
   8. **Tell us about yourself. ...** → Use Section 8 as a template, **STOP and ask the user** to confirm/fill the bracketed placeholders (`[...]`) with their real background, skills, and experience!
   9. **Confirmation Checkbox 1** (submit by June 27, 2027 11:59 PM PDT) → Ask user to confirm, then select **`Yes, I agree`**.
   10. **Confirmation Checkbox 2** (email `help@hackster.io` by June 12, 2027 if unable to submit) → Ask user to confirm, then select **`Yes, I agree`**.

---

## Step 3 — Pause for User Review Before Submitting

- **Do NOT click `"Submit idea"` automatically without the user's explicit final confirmation** (use `"Save for later"` if needed while waiting).
- Show the user:
  - The created **Hackster project URL** and confirm **`Arduino UNO R4 WiFi`** is present in its BOM.
  - The completed **"Tell us about yourself"** text.
  - Confirm all fields match [`HARDWARE_APPLICATION.md`](./HARDWARE_APPLICATION.md) and both checkboxes are reviewed.
- Once the user approves, click **`Submit idea`**.

---

## Step 4 — Post-Submission Record (Optional)

- Record the Hackster project URL and submission date/status in this repository (e.g., update `README.md`) and commit/push if desired.

---

## Acceptance Checklist

- [ ] Starter project created on **Hackster.io** (not GitHub/Drive).
- [ ] **`Arduino UNO R4 WiFi`** is listed in the starter project's **Things / BOM**.
- [ ] Project design reflects **28 doses** (`Morning / Noon / Afternoon / Evening × 7 days`), **29-slot laser-cut carousel** (no 3D printer), **caregiver web UI** for exact per-slot times, **zero-effort senior UX**, and **optional Xiaomi Smart Band 9 Pro** companion.
- [ ] All 8 text fields on the *Apply for hardware* form are completed in **English**.
- [ ] `"Tell us about yourself"` bracketed placeholders are replaced with the user's actual info.
- [ ] Both commitment checkboxes reviewed and confirmed by the user.
- [ ] Form submitted (or saved for later pending final click) before **Jan 10, 2027 at 11:59 PM PT**.
