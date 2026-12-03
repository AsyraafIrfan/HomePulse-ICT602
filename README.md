HomePulse — Athlete Home Training & Recovery Utility
Course: ICT602 Mobile Technology and Development
Assessment: Individual Assignment (Open Theme Mobile Utility Application — Health & Wellbeing)
Platform: Native Android (Kotlin, Minimum SDK API 26)
1. Overview & Problem Statement
 Athletes and active individuals who train at home across different sports (such as Volleyball, Badminton, Futsal, or Calisthenics) often struggle to structure their solo sessions safely—frequently overtraining without proper warm-ups, rest intervals, or post-workout hydration targets. HomePulse solves this problem by accepting a user's chosen sport, specific home drill, session duration, and perceived exertion level, then applying transparent rule-based calculations to generate an actionable training load score, strain tier, recovery window, hydration target, and live drill countdown timer.
2. Key Features & Rubric Alignment
Flexible Sport & Drill Inputs (AutoCompleteTextView, EditText, RadioGroup): Supports any custom sport or personal training interest (e.g., Volleyball, Badminton, Sepak Takraw, Calisthenics) alongside suggested presets.

Rule-Based Training & Recovery Engine (TrainingRuleEngine.kt):
1.Training Load Calculation: Computes session load ($\text{Duration} \times \text{Intensity Multiplier}$, where Light = 3, Moderate = 5, High = 8).
2.Strain Tier, Rest & Hydration Prescription: Classifies load into Light ($<100$ pts: 12h rest, +350 ml water), Moderate ($100\text{–}240$ pts: 24h rest, +600 ml water), or High-Strain ($>240$ pts: 48h rest, +900 ml water).Dynamic Warm-Up & Work-to-Rest Pacing: Allocates 15% of session time (minimum 3 mins) for 
3.Dynamic warm-up and sets an intensity-matched work-to-rest interval ratio.
Input Validation & Crash Prevention: Rejects blank sport/drill names, non-numeric values, and out-of-range durations (valid range: 5 to 180 minutes) with clear inline error guidance.
3-Destination Mobile Navigation (BottomNavigationView):
Train: Input form, rule-based output summary, live drill countdown timer, and Share button.
History: Full list of saved training sessions stored in SQLite (SessionStorageHelper.kt), plus automatic retrieval of the latest plan via SharedPreferences.
About: Student identity details, course metadata, wellness disclaimer, and clickable GitHub repository link.
Privacy-Safe Sharing (Intent.ACTION_SEND): Shares a concise summary of the generated workout and recovery targets without exposing student IDs or personal device data.
