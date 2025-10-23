# TabSINT Protocol Operation Manual
**Project:** Auditory Tests to Predict Alzheimer’s Disease

**Prepared by:** Space Medicine Innovation Lab

**Last Updated Version:** 79ceb081

**WAHTS device for Montreal:**
- E0010036 (ChaFileSystem dolphin_6 and Firmware 2025-10-17_dolphin_7 installed)
- high-output headset：C3310341

## Table of Contents
1. [Turning On and Preparing the WAHTS Headset](#1-turning-on-and-preparing-the-wahts-headset)
   - [Power On (Shipping Switch)](#power-on-shipping-switch)
   - [Charging the WAHTS](#charging-the-wahts)
   - [Sleep and Wake Behavior](#sleep-and-wake-behavior)
2. [Preparation](#2-preparation)
   - [Tablet Setup](#tablet-setup)
   - [Battery Checks](#battery-checks)
3. [Starting the Test Session](#3-starting-the-test-session)
4. [Test Sequence](#4-test-sequence)
5. [Test Menu Overview](#5-test-menu-overview)
6. [Critical Instructions](#6-critical-instructions)
   - [Manual Audiometry](#manual-audiometry)
   - [Hearing in Noise Test (HINT)](#hearing-in-noise-test-hint)
7. [Administrative Guidelines](#7-administrative-guidelines)
   - [Uploading Data from TabSINT](#uploading-data-from-tabsint)
   - [Updating Protocols via GitLab](#updating-protocols-via-gitlab)
8. [Troubleshooting](#8-troubleshooting)


## 1. Turning On and Preparing the WAHTS Headset

### Power On (Shipping Switch)
Each **WAHTS headset** has a **shipping switch** located inside the **right (red) ear cup**.  
<img width="589" height="306" alt="image" src="https://github.com/user-attachments/assets/89bf889d-9628-4813-9163-5f2bc7edd7c8" />

- Slide the switch **to the right** to **turn the WAHTS on**. 
- Slide the switch **to the left** to **disconnect the battery** (used only for long-term storage or shipping).  
- Once the WAHTS is turned on, the shipping switch should remain in the on position. The WAHTS only needs to be turned off prior to shipping.

### Charging the WAHTS
<img width="439" height="309" alt="image" src="https://github.com/user-attachments/assets/c0fcd3db-ba9a-44a2-a52d-9a155fd1d78c" />

1. Plug the **micro-USB charger** into the **port located on the left (blue) ear cup**, and connect to a wall charger.  
2. Ensure the **shipping switch is ON** while charging — the WAHTS will **not charge** if the switch is off.  
3. The **micro-USB cable has a specific orientation** — insert carefully to avoid damaging the port.  
4. The headset has **no LED indicator** for charging status or completion.  
5. A **2–3 hour charge** is typically sufficient for a full battery.  
6. Battery levels can later be checked through **CHAMI** or **TabSINT Admin View → Setup → WAHTS**.  

### Sleep and Wake Behavior
The WAHTS will enter a low-power idle state automatically after 15 minutes of inactivity. Bluetooth communication with the WAHTS is impossible in the idle state.

To wake the WAHTS from idle, tap the blue ear cup robustly. This will activate the “shake-to-wake” feature. Looking closely through the black cloth inside the blue ear cup, flashing green and blue lights will be visible after the headset has booted up and is ready for operation.


## 2. Preparation

### Tablet Setup
- **Tablet Password:** `0000`
- Unlock the tablet and **swipe up** from the blank screen to display all applications.
- Locate and open the **TabSINT** application.
- **Admin Password:** `7114`

### Battery Checks
Before beginning any test session, ensure both the **tablet** and **headset** batteries are fully charged.

#### - Tablet Battery
1. View the **battery icon** in the **upper right corner** of the screen.
2. Confirm it is fully charged (full green bar).

#### - Headset Battery (WAHTS)
1. In **Admin View**, select **Setup**.  
   ><img width="533" height="130" alt="image" src="https://github.com/user-attachments/assets/a513cae4-cb8c-4b8e-8c68-baeb0a64d633" />

2. Navigate to the **WAHTS** section.  
3. Confirm that the **preferred headset** listed under *Preferred* is the one you intend to use.  
   - If not, click **Remove**, then **Connect**, and select the correct headset serial number from the list.  
4. **Regardless of current connection status**, disconnect and reconnect the headset to check the actual battery level **when the headset is not charging**.  
   - When the headset **is charging**, the battery level will always appear as a **full green bar (100%)**, which does not reflect the real charge state.  
     ><img width="489" height="511" alt="image" src="https://github.com/user-attachments/assets/671ad3a2-d153-4e0b-9757-86e44a29b70b" />

5. Charge the headset **overnight if needed**, but **avoid charging for more than two consecutive nights**.  
   - ⚠️ <mark>Low battery can cause errors or interruptions during testing.</mark>
     ><img width="523" height="831" alt="image" src="https://github.com/user-attachments/assets/2235dc51-9404-450e-90c8-7fe7b1ea0f20" />



## 3. Starting the Test Session
1. From the **Admin View**, select **Exam View**.  
2. Tap **Begin** to start the test session.  
3. Select the **participant’s preferred language**.  
   - The language chosen determines the language of all subsequent media.



## 4. Test Sequence
The protocol automatically runs the following exams **in order**:

1. Manual Audiometry  
2. Most Comfortable Level
3. Fixed Level Frequency Threshold Technique
4. Triple Digit Test — Energetic Noise 
5. Staggered Spondaic Words Test
6. Triple Digit Test — Two-Talker Babble
7. Dichotic Digits Test
8. Hearing in Noise Test — Energetic Noise
9. Gap Detection Test
10. Hearing in Noise Test — Two-Talker Babble

> **Note:**  
> Each test (except Most Comfortable Level) includes a **practice session** before the formal test.

## 5. Test Menu Overview

### Practice Exams
- Practice: Manual Audiometry  
- Practice: Fixed Level Frequency Threshold Technique  
- Practice: Triple Digit Test — Energetic Noise  
- Practice: Staggered Spondaic Words Test  
- Practice: Triple Digit Test — Two-Talker Babble  
- Practice: Dichotic Digits Test  
- Practice: Hearing in Noise Test — Energetic Noise  
- Practice: Gap Detection Test  
- Practice: Hearing in Noise Test — Two-Talker Babble  

### Formal Exams
- Manual Audiometry  
- Most Comfortable Level  
- Fixed Level Frequency Threshold Technique  
- Triple Digit Test — Energetic Noise  
- Staggered Spondaic Words Test  
- Triple Digit Test — Two-Talker Babble  
- Dichotic Digits Test  
- Hearing in Noise Test — Energetic Noise  
- Gap Detection Test  
- Hearing in Noise Test — Two-Talker Babble  

> **Note:**  
> Some *Formal Exams* still contain **practice components** integrated within the protocol.

### Alternative Test (as needed)
- High Frequency Audiometry Test (10–16 kHz)



## 6. Critical Instructions
- ⚠️**Do not skip** *Manual Audiometry* or *Most Comfortable Level (MCL)*, even for administrative or test runs.  
  - All subsequent tests (except *High Frequency Manual Audiometry, 10–16 kHz*) use these results to determine their **starting levels**.  
  - Skipping them will cause later tests to use **default values**, which may invalidate the session.

- If *Manual Audiometry* or *MCL* need to be **repeated**, you must **restart the entire exam**:
  - Tap the **menu icon (four horizontal bars)** in the upper-right corner.  
  - Choose one of the following:
     - **Reset Exam and Submit Partial Results** – saves the current *Subject ID* data before restarting.  
     - **Reset Exam and Discard Results** – restarts the exam and discards all data for the current subject.  
  -  Do **not** simply return to the main menu to rerun individual tests.

### Manual Audiometry
<details>
<summary>Click to expand</summary>

- The **Manual Audiometry** test requires **administrator assistance**. 
  ><img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/08f350fa-dbed-4913-b943-571658c209ff" />
 
Follow the steps below carefully:
1. The admin should **control playback** by clicking <img width="80" height="20" alt="image" src="https://github.com/user-attachments/assets/81e41f22-7318-45f1-a23e-1e3683da2f23" />.
2. After each tone presentation, **ask the participant** whether they can hear the sound.  
3. Gradually **lower the tone level** until the participant reports they can no longer hear it.  
4. Then, **increase the tone level slightly** and confirm again whether it is audible.  
5. Repeat this process several times to determine the **threshold** — the lowest level the participant can reliably detect.  
6. Once the final threshold is determined, **<img width="80" height="20" alt="image" src="https://github.com/user-attachments/assets/c38a61d2-ba54-49fe-a247-20a50966af37" /> immediately**.

> ⚠️ <mark>After entering each threshold value, verify that the data has been successfully recorded in the results table before proceeding.</mark>

</details>

### Hearing in Noise Test (HINT)
<details>
<summary>Click to expand</summary>

When running **HINT Presentation 1**, the test will only advance if the participant correctly identifies **all words** in the first sentence list.
- If the participant does **not** hear or correctly repeat all words in *Presentation 1*,  
  the system will **not proceed to the next presentation**.
- Repeat the trial until all words in *Presentation 1* are heard and correctly identified before continuing.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/03508416-97b5-4dcd-a977-8af3ed8bbf3d" />

> 💡 This ensures accurate calibration and prevents progression with incomplete data.

</details>


## 7. Administrative Guidelines
**Please Do not change** any settings in the **Admin page** unless explicitly instructed by **Suwen**; Suwen maintains a **backup copy** of the current default configuration.  

If the **TabSINT APK** or firmware is ever updated, **please run through the entire protocol** to verify all tests function correctly.

### Uploading Data from TabSINT
<details>
<summary>Click to expand</summary>

To export and upload test data collected through TabSINT:

1. Open **TabSINT** and go to the **Admin View** page.  
2. From the top navigation bar, select **Results**. 
   ><img width="557" height="139" alt="image" src="https://github.com/user-attachments/assets/d3334642-d62d-4f0a-949d-94b188191aca" />
 
3. Under the **Completed Tests** section, click the **blue “Export”** button to export **all completed tests** at once.
   ><img width="550" height="348" alt="image" src="https://github.com/user-attachments/assets/61b326fd-7300-423d-9a70-41351ba51eb8" />
4. The exported data will be automatically saved on the tablet at **My Files <img width="35" height="35" alt="image" src="https://github.com/user-attachments/assets/648cc57b-e9c7-4953-b7a0-29b3c12de4ff" />**: `Documents\MONTREAL\tabsint-results\Montreal-TabSINT-Protocol`
5. Next, **connect the tablet to your Windows computer** using a USB cable.  
- If a pop-up appears on the tablet asking to “Allow access to data”, select **Allow**.  
6. On your Windows computer, open **File Explorer <img width="35" height="35" alt="image" src="https://github.com/user-attachments/assets/90cf3327-3a0f-47b5-b3fb-808b1b54c200" />** and navigate to: `This PC\Galaxy Tab Active5\Internal storage\Documents\MONTREAL\tabsint-results\Montreal-TabSINT-Protocol`

   ><img width="585" height="381" alt="image" src="https://github.com/user-attachments/assets/a2c8f0f8-aa9d-49ea-acac-771ecf8f1a92" />
7. Locate the exported data files (JSON format) and **upload them to the designated folder on DartFS**.  
   
</details>

### Updating Protocols via GitLab
<details>
<summary>Click to expand</summary>

To update a protocol in **TabSINT** using **GitLab**:

1. Navigate to the **Protocols** tab in TabSINT.  
2. In the **Protocols** section, locate the **project** you wish to update.  
3. Ensure the <mark> **yellow highlight** </mark> is on the target project (indicating it is selected).  
4. Click the <img width="80" height="20" alt="image" src="https://github.com/user-attachments/assets/3e3e8390-997e-4872-bb8b-c31d5ea9e908" /> to apply the latest version of the protocol from GitLab.  
<img width="507" height="372" alt="image" src="https://github.com/user-attachments/assets/eaa8a8da-ac87-42b9-9b3e-94f31389eafd" />

> 💡 After updating, verify that all expected tests and media are present by running a full protocol check.

</details>


## 8. Troubleshooting

| **Issue** | **Possible Cause** | **Action** |
|------------|--------------------|-------------|
| During TDT Noise test, you hear **babble** with **beeps** | Incorrect media triggered from the headset| Exit to **Main Menu**, reselect **Triple Digit Test — Energetic Noise** test, and restart |
| During TDT 2 Talker Babble test, you hear **noise** with **beeps** | Incorrect media triggered from the headset| Exit to **Main Menu**, reselect **Triple Digit Test — Two-Talker Babble** test, and restart |
| Error messages appear during tests | Low headset battery | Reconnect or recharge headset |
| Sound not detected or inconsistent | Wrong headset connected | Verify and reconnect in **Admin → Setup → WAHTS** |
