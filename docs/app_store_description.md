# App Store Description — Calorie Differential

## App Name
Calorie Differential

## Subtitle (30 characters max)
Calories in vs. out, honestly

## Description (4000 characters max)

Calorie Differential shows you the gap between the calories you eat and the energy your body burns — that's the differential. Unlike most calorie apps, it doesn't pretend the numbers are exact. Every estimate comes with a shaded uncertainty band so you always know how much to trust what you're seeing.

**What it tracks**

- Calories from the food you log (manually or by photo)
- Calories your body burns, estimated from your weight, age, biological sex, and heart rate
- The running difference between the two — updated throughout the day

**Heart rate integration**

Connect an Apple Watch or any HealthKit-compatible heart rate monitor. The app reads your heart rate every 15 minutes and adds activity calories on top of your resting metabolic rate. The more you move, the more the expenditure line rises.

**AI food logging — your choice of provider**

- **Apple Intelligence** — runs entirely on your iPhone 16 or later. No data ever leaves your device. Nutrition labels only.
- **Mistral or Anthropic** — cloud AI with your own API key. Reads both nutrition labels and food photos.
- **Local model server** — any llama.cpp-compatible endpoint on your own hardware.
- **No AI** — manual entry always works.

**Privacy first**

Your health data — heart rate, weight, steps, height — never leaves your phone. The app only contacts external services when you explicitly use a cloud AI feature or web nutrition search, and those actions are marked with a globe icon so you always know.

**Honest uncertainty**

The expenditure model combines seven peer-reviewed resting metabolic rate equations and the Keytel (2005) heart-rate activity formula. Results are shown as 68% and 95% credible intervals, not a single number. You can see at a glance whether your intake and expenditure lines overlap or are clearly separated.

**For personal wellness only**

Calorie Differential is a personal tracking tool, not a substitute for medical or nutritional advice. Calorie tracking is not suitable for everyone. If you are concerned about your relationship with food or your body, please speak with a qualified health professional before using this app.

---

## Keywords (100 characters max)
calorie,deficit,tracker,heart rate,HealthKit,AI,nutrition,diet,weight,expenditure,TDEE,BMR

## Support URL
*(Add your support URL here)*

## Privacy Policy URL
*(Add your hosted privacy policy URL here — see docs/privacy_policy.md)*

## Age Rating
- Apple App Store: **17+** (recommended given health data and dietary content)
- Google Play: Target audience **13+**

Answer **Yes** to:
- "Does the app collect health or medical data?" → Yes (HealthKit)

## What's New (version 0.3.1)

- Medical and eating disorder safety notices added to first launch
- Age verification gate (COPPA compliance)
- Improved search: Yahoo removed, USDA FoodData now uses a registered API key

---

*Last updated: 2026-05-22*
