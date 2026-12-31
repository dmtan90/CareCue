# CareCue — Hackster "Apply for hardware" Form Answers

> [!IMPORTANT]
> **Critical Requirement on the Form:** Before submitting, you **must** create a starter project on **Hackster.io** and include the beginning of your **Bill of Materials (BOM)** with the **Arduino UNO R4 WiFi**. GitHub / Google Drive / personal website links are **NOT** accepted. Applications missing this Hackster project link will not be judged.
>
> **Deadlines:**
> - Hardware application: **Jan 10, 2027 at 11:59 PM PT** (Jan 11, 2027 at 14:59 ICT)
> - If unable to submit, email `help@hackster.io` by **June 12, 2027**
> - Final submission: **June 27, 2027 at 11:59 PM PDT** (June 28, 2027 at 13:59 ICT)
>
> **Limit:** 1 idea per user.

---

## 1. Title of your idea *(87 / 140 chars)*

CareCue: A Compassionate, Zero-Effort Medication Companion for Seniors with Memory Loss

---

## 2. What are you going to build?

I am building **CareCue**, a standalone, empathetic automated pill dispenser and medication companion powered by the **Arduino UNO R4 WiFi**. Designed specifically for older adults and people living with memory loss (dementia), it holds **28 pre-sorted weekly doses** (**4 times/day: Morning, Noon, Afternoon, Evening × 7 days**) inside a laser-cut **29-slot carousel** enclosure (28 dose slots + 1 sealed `Home` slot, no 3D printer required). A mobile-friendly **caregiver web app** hosted on the device lets family members configure exact times and reminders for **each individual slot** and view intake history. For the senior, interaction stays completely effortless: at each scheduled time, CareCue opens only the current dose, greets them with warm animated expressions on the built-in 12×8 LED matrix and a pre-recorded familiar family voice, detects pill pickup automatically with zero buttons or smartphone interaction, and alerts remote caregivers via Wi-Fi if a dose is missed.

---

## 3. What problem is it going to solve? How is it different from existing solutions? Why is it useful?

Older adults living alone or experiencing cognitive decline face two serious daily risks: **forgetting essential medication** and **accidentally double-dosing**. Existing solutions fail them in real life:
- **Smartphone reminder apps** assume the senior carries and understands a phone with small screens and complex menus.
- **Basic alarm pillboxes** emit cold, harsh beeps that create anxiety, cause confusion, or get ignored—and cannot tell caregivers whether a pill was actually taken.
- **Commercial automated dispensers** are expensive, rigid in scheduling, and lack emotional warmth or caregiver feedback.

**How CareCue is different:** Instead of building another generic timer box or home-automation gadget, CareCue cleanly separates **caregiver flexibility** from **senior simplicity**:
- **For the senior:** One zero-effort human action—**simply pick up the dispensed dose**. It prevents double-dosing by locking away the other 27 slots, replaces stressful beeps with a comforting family voice and gentle expressive animations, and requires no smartphone.
- **For the caregiver:** A clean, responsive **web/mobile interface** lets family members set the **exact hour and minute for every single slot** (Morning, Noon, Afternoon, Evening across Monday–Sunday), enable/skip individual slots, customize reminder messages, and monitor taken/missed logs.
- **Optional wearable layer:** Pairs with an existing long-battery smartband (such as a Xiaomi Smart Band 9 Pro, 15–21 days battery) for gentle wrist vibration alerts.

---

## 4. How will your project include emotion? How will it observe, compute, react, and/or respond to human emotions? Will you use voice activation, LLMs and/or VLMs?

CareCue focuses on **calm, privacy-first emotional intelligence** tailored to seniors with memory loss (no cameras or intrusive cloud surveillance):
- **Observe:** It tracks behavioral and timing cues—specifically how quickly the user responds to a reminder, whether a dose is picked up calmly or left untouched, and optional passive well-being context (heart rate/SpO2 alerts relayed from an existing wearable bridge).
- **Compute:** A lightweight **emotional state machine** running locally on the Renesas RA4M1 transitions across states (`IDLE → WARM_GREETING → GENTLE_WORRY → REASSURING_ESCALATION → CELEBRATING → CAREGIVER_ALERT`) based on response latency and missed-dose history.
- **React & Respond:**
  - **Built-in 12×8 LED Matrix:** Displays soft, expressive pixel faces (waking blink, warm smile, worried brow, celebratory heart) so the user feels greeted by a friendly companion rather than a machine.
  - **Familiar Family Voice (DFPlayer Mini):** Plays pre-recorded voice messages from children or grandchildren (e.g., *"Dad, it's time for your afternoon medicine"* and *"Thank you, Dad!"*). Hearing a loved one's voice reduces agitation and improves adherence far better than alarms.
  - **Adaptive Tone:** If ignored, CareCue shifts from a cheerful greeting to a gentle, worried expression and softer repeat reminder before escalating to caregivers—never punishing or scolding.
- **Voice / LLMs / VLMs:** The core build runs 100% offline/locally on the RA4M1 using pre-recorded voice clips for reliability, privacy, and zero latency. I intentionally avoid mandatory cloud LLMs or cameras so the device keeps working safely even if Wi-Fi drops and remains easy for any maker to reproduce.

---

## 5. How will your project include motion? Will your machine complete humanoid touch though play, help with tasks, or show off fine movements?

CareCue uses **purposeful, reassuring physical motion** to directly help with a critical daily task:
- **Precision 29-Slot Carousel Dispensing:** A **28BYJ-48 stepper motor** with a **Hall-effect / limit-switch homing sensor** rotates a 2D laser-cut acrylic/wood carousel (~220 mm outer diameter) to deliver exactly **1 of 28 weekly doses** (Morning, Noon, Afternoon, Evening × 7 days, plus 1 sealed `Home` position) while keeping the other 27 doses safely inaccessible.
- **Expressive Motion Curves (Easing):** Instead of abrupt robotic jerks that could startle a senior, the RA4M1 drives smooth acceleration/deceleration (*ease-in/ease-out*)—opening gently to present the dose, performing a subtle welcoming wiggle when waiting, and smoothly returning to its sealed `Home` state after pickup.
- **Optional Wrist Haptics:** Through an optional local Wi-Fi webhook to a stationary home hub (an unused Android phone plugged in near the dispenser—never carried by the senior), CareCue triggers gentle wrist vibration on an existing **Xiaomi Smart Band 9 Pro** so a senior in another room or with hearing loss still notices the reminder.

---

## 6. How does your solution work? What are the main features? Please specify how you will use the Arduino UNO R4 WiFi in your solution.

**Workflow:**
1. Once a week, a family member opens the transparent top lid, pre-loads **28 compartments** (Morning / Noon / Afternoon / Evening × 7 days), and uses the **CareCue Web App** (on any phone or PC browser) to set the **exact time, label, and active status for each slot**.
2. At each scheduled slot time (kept accurate offline by a **DS3231 RTC** and synced via **NTP**), CareCue smoothly rotates the carousel to open only that slot.
3. Simultaneously, the **12×8 LED matrix** displays a warm face, the **DFPlayer Mini** plays a family voice prompt matching the time of day, and (optionally) a local webhook triggers wrist vibration on the senior's **Mi Band 9 Pro**.
4. The senior performs **only one action**: picking up the medication. An **IR / VL53L0X ToF sensor** in the pickup tray automatically detects removal, stops reminders, triggers a happy smile/heart animation and thank-you voice clip, logs the timestamp, and returns the carousel to its safe `Home` position.
5. If uncollected after 15–30 minutes, CareCue gently escalates its reminder and sends a **Telegram alert** to remote caregivers.

**Main Features:**
- **28-dose weekly safe dispensing** (4 doses/day: Morning, Noon, Afternoon, Evening × 7 days) preventing double-dosing
- **Mobile-friendly Caregiver Web App** for exact per-slot time scheduling, skipping slots, and viewing taken/missed history
- **Zero-effort pickup detection** (no buttons, menus, or phone needed for the senior)
- **Family voice reminders** + expressive 12×8 LED matrix faces
- **Offline-first reliability** (DS3231 RTC backup) + Wi-Fi caregiver alerts (Telegram)
- **Accessible 2D laser-cut enclosure** (no 3D printer required)
- **Optional commercial smartband vibration bridge** (tested with Mi Band 9 Pro)

**How Arduino UNO R4 WiFi is used:**
- **Renesas RA4M1 (32-bit Arm Cortex-M4, 48 MHz):** Runs real-time scheduling across all 28 slots, smooth stepper easing/homing logic, sensor debouncing, audio triggers, and the emotional state machine.
- **Built-in 12×8 LED Matrix:** Renders CareCue's expressive face animations directly on the board—eliminating the cost and wiring of an external screen.
- **Onboard ESP32-S3 (Wi-Fi):** Hosts the lightweight responsive **caregiver web UI** for configuring per-slot times and viewing status, syncs NTP time, dispatches missed-dose **Telegram** alerts, and triggers the optional local webhook for wearable wrist vibration.
- **I²C, UART & GPIO:** Interfaces cleanly with the **DS3231 RTC** (I²C), **VL53L0X ToF / IR sensor**, **DFPlayer Mini** (UART audio), **ULN2003 stepper driver** (GPIO), and **homing sensor**.

---

## 7. Link to the Hackster project you have started *(with BOM including Arduino UNO R4 WiFi)*

> [!WARNING]
> **Action Required (Fill in your URL):**
> Go to Hackster.io → click **"Create Project"** → save a draft with at least:
> - Title: `CareCue: A Compassionate, Zero-Effort Medication Companion for Seniors with Memory Loss`
> - Short description (copy from section 2 above)
> - **Things / BOM** starting with **Arduino UNO R4 WiFi** (plus 28BYJ-48 stepper, ULN2003, DS3231 RTC, VL53L0X/IR sensor, DFPlayer Mini, speaker, Hall sensor, laser-cut 29-slot acrylic/MDF carousel, 5V 2A PSU).
> - Then paste that **Hackster project URL** (`https://www.hackster.io/...`) into this field!

---

## 8. Tell us about yourself. *(Customize the bracketed parts before submitting!)*

I am a [software/embedded developer / maker / student] based in Vietnam who is passionate about building practical, human-centered electronics that solve real problems for families and older adults. I spend most of my time working on [programming, prototyping with microcontrollers, and designing simple, maintainable hardware systems — customize to match your real background]. Seeing how hard it is for seniors with memory loss to manage daily medication without relying on smartphones motivated me to build CareCue. With experience in [C++/Arduino, IoT networking, and systematic documentation — customize], I am committed to building a working, laser-cut prototype that any beginner can reproduce, complete with schematics, BOM, commented firmware, and a clear video demo before the June 27, 2027 deadline.

---

## 9. Confirmation Checkboxes

- **I agree that if I am selected, I will submit a project to the Emotion in Motion contest by June 27, 2027 at 11:59 PM PDT.** → **`Yes, I agree`**
- **If I am not able to submit for any reason, I will contact the contest admins at help@hackster.io by June 12, 2027 in order to arrange a possible hardware return.** → **`Yes, I agree`**
