# HomePulse — Athlete Home Training & Recovery Utility

**Course:** ICT602 Mobile Technology and Development  
**Assessment:** Individual Assignment (Open Theme Mobile Utility Application — Health & Wellbeing)  
**Platform:** Native Android (Kotlin, Minimum SDK API 26)

---

## 1. Overview & Problem Statement
Athletes and active individuals who train at home across different sports (such as Volleyball, Badminton, Futsal, or Calisthenics) often struggle to structure their solo sessions safely—frequently overtraining without proper warm-ups, rest intervals, or post-workout hydration targets.

**HomePulse** solves this problem by accepting a user's chosen sport, specific home drill, session duration, and perceived exertion level, then applying transparent rule-based calculations to generate an actionable training load score, strain tier, recovery window, hydration target, and live drill countdown timer.

---

## 2. Key Features & Rubric Alignment
* **Flexible Sport & Drill Inputs (`AutoCompleteTextView`, `EditText`, `RadioGroup`):** Supports any custom sport or personal training interest (e.g., *Volleyball, Badminton, Sepak Takraw, Calisthenics*) alongside suggested presets.
* **Rule-Based Training & Recovery Engine (`TrainingRuleEngine.kt`):**
  1. **Training Load Calculation:** Computes session load ($\text{Duration} \times \text{Intensity Multiplier}$, where Light = `3`, Moderate = `5`, High = `8`).
  2. **Strain Tier, Rest & Hydration Prescription:** Classifies load into *Light* ($<100$ pts: `12h` rest, `+350 ml` water), *Moderate* ($100\text{–}240$ pts: `24h` rest, `+600 ml` water), or *High-Strain* ($>240$ pts: `48h` rest, `+900 ml` water).
  3. **Dynamic Warm-Up & Work-to-Rest Pacing:** Allocates `15%` of session time (minimum `3 mins`) for dynamic warm-up and sets an intensity-matched work-to-rest interval ratio.
* **Input Validation & Crash Prevention:** Rejects blank sport/drill names, non-numeric values, and out-of-range durations (valid range: `5` to `180` minutes) with clear inline error guidance.
* **3-Destination Mobile Navigation (`BottomNavigationView`):**
  * **Train:** Input form, rule-based output summary, live drill countdown timer, and Share button.
  * **History:** Full list of saved training sessions stored in **SQLite** (`SessionStorageHelper.kt`), plus automatic retrieval of the latest plan via **SharedPreferences**.
  * **About:** Student identity details, course metadata, wellness disclaimer, and clickable GitHub repository link.
* **Privacy-Safe Sharing (`Intent.ACTION_SEND`):** Shares a concise summary of the generated workout and recovery targets without exposing student IDs or personal device data.

---

## 3. Setup & Installation Instructions
1. **Prerequisites:**
   * Android Studio (Ladybug / Meerkat or newer)
   * JDK 17+
   * Android SDK with Minimum API 26 (Android 8.0) and Target API 35/36
2. **Clone the Repository:**
   ```bash
   git clone https://github.com/yourusername/HomePulse-ICT602.git
   ```
3. **Open & Sync in Android Studio:**
   * Launch Android Studio and select **Open**, then navigate to the cloned `HomePulse-ICT602` folder.
   * Allow Gradle to download dependencies and complete project sync.
4. **Run the Application:**
   * Connect an Android device via USB Debugging or start an Android Virtual Device (AVD) emulator (API 26+).
   * Click **Run (`▶`)** in the toolbar.

---

## 4. Screenshots
*(Replace the placeholder paths below after uploading your 3 screenshots to a `screenshots/` folder in your GitHub repository)*

| Train & Rule Output Screen | Saved History Screen | About & Repository Link |
| :---: | :---: | :---: |
| ![Train Screen](screenshots/screen_train.png) | ![History Screen](screenshots/screen_history.png) | ![About Screen](screenshots/screen_about.png) |

---

## 5. Known Limitations
* **Local-Only Persistence:** Training logs are stored locally on the device using SQLite and `SharedPreferences`; uninstalling the app clears saved records and there is no cross-device cloud sync.
* **General Wellness Estimates:** Training load scores, recovery hours, and hydration targets are rule-based educational estimates for general fitness planning and do not replace professional sports science or medical advice.
* **Foreground Timer:** The active session countdown timer operates while the app is open in the foreground and does not run as a background foreground-service notification if the app is force-closed.

---

## 6. Author & Academic Details
* **Student Name:** [Your Full Name]
* **Student Number:** [Your UiTM Student ID]
* **Group:** [Your Group, e.g., CS2406A]
* **Programme Code:** [Your Programme Code, e.g., CDCS240]
* **Course:** ICT602 Mobile Technology and Development (Session 20264)
