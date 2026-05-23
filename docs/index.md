# Calorie Differential — User Guide

**Calorie Differential** helps you track what you eat and how much energy your body uses.
It shows you the difference between the two — that's the "calorie differential."

I built this app for my own use, since I could not find exactly what I needed. I hope you find it useful.

🔒 **Your data stays on your device.** Health data (heart rate, weight, steps) never leaves your phone. The app only sends food photos or food names to whichever AI service you configure — nothing else.

- 🧮 Calorie expenditure is estimated from your weight, age, and biological sex.
- 💓 Connect a **heart rate monitor** and activity calories are added automatically.
- 🍎 **iPhone 16+ / Apple Intelligence** — analyses photos entirely on-device; nothing is ever sent anywhere. **Nutrition labels only** (not food photos).
- ☁️ **Mistral or Anthropic** — cloud AI; enter your own API key. Works with both **nutrition labels and food photos**.
- 🖥️ **Local model server** — any llama.cpp-compatible endpoint (e.g. Gemma4 e2b).

🏆 **Best setup:** cloud AI + heart rate monitor. **On-device only:** Apple Intelligence + HR monitor. **No AI:** manual logging still works fine.

⚖️ **About the shaded areas:** every body is different. The shaded bands around each line show the uncertainty in the estimates — you may sit near the top, near the bottom, or even slightly outside. Consistently logging food and tracking your morning weight over time will help you calibrate where you fall.

---

## What You See on the Main Screen

When you open the app, you see a **chart** and a **list of food items**.

![Main screen](images/IMG_4085.PNG)

### The Chart

The chart has two lines:

- **Orange line** — calories your body burned (Mnemonic: orange=fire=burn)
- **Blue line** — calories from the food you ate

When the orange line is higher than the blue line, your body burned more than you ate.
When the blue line is higher, you ate more than you burned.

### Shaded Areas on the Chart

The shaded areas around each line show that these numbers are estimates — not exact. Especially with the orange line, remember, everyone's body is different. Your metabolism and your daily routine might mean that you are on the lower end of the shaded area, upper end of the shaded area, or even outside it. Just heart rate + your health profile does not currently get any more precise than this. By consistently writing down each piece of food, and following your weight every day by taking measurement after waking up and using the washroom, you can get a sense of where you are on the shaded area.

![Chart close-up](images/IMG_4114.jpg)

### The Food List

Below the chart, you can see everything you ate.
Each row shows:

| Column | What it means |
|---|---|
| **Food Item** | What you ate |
| **Srv** | How many servings |
| **Min** | The lowest calorie guess |
| **Likely** | The most likely calorie amount |
| **Max** | The highest calorie guess |

---

## The Time Buttons

You can look at different time windows:

- **Today** — just today
- **24 h** — the last 24 hours
- **This Week** — the current week
- **7 Days** — the last 7 days

The button on the right (with **△**) shows your calorie differential for the chosen period —
how many more or fewer calories you burned compared to what you ate.

![Today view with calorie differential](images/IMG_4096.PNG)

---

## Adding Food (Manually)

Tap the **Add Food** button at the bottom of the screen.

A box will pop up. You can:

1. **Type the food name** in the "Food Name" field.
   - If you ate something before, start typing and it will show up as a suggestion.
2. **Type the calories** yourself in the Min, Likely, and Max boxes. You don't have to
3. **Use AI Guess** — tap the "AI Guess" button and the app will estimate calories for you. Long-press to choose from three options (see below).
4. Change the **serving count** (the number next to ×) if you had more than one serving.
5. Tap **Add** to save it.

![Add food dialog](images/IMG_4110.PNG)

When you start typing, the app shows past entries that match — tap one to fill it in fast.

![Autocomplete suggestions](images/IMG_4111.PNG)

Tap and hold the **AI Guess** button to see three options:

- **AI Guess** — uses your configured AI to estimate calories (no extra web traffic)
- **AI Guess + Web** 🌐 — searches the web first, then the AI summarises the results
- **Web search only** 🌐 — searches nutrition databases (USDA, Open Food Facts) and the web; you pick from the raw results yourself

![AI Guess result with options menu](images/IMG_4112.PNG)

---

## Taking a Photo to Add Food

Tap the **Camera** button at the bottom.

What you can point the camera at depends on your AI setting:

| AI provider | Nutrition label | Food photo |
|---|---|---|
| Apple Intelligence | ✅ Reads values exactly | ❌ Not supported |
| Mistral / Anthropic / llama.cpp | ✅ Reads values exactly | ✅ AI estimates calories |

A nutrition label always gives more precise results than a food photo.

Note: I have not tested the app with the metric nutrition labels, typically found in Europe. I am planning to get there, but currently, it works best with North American style nutrition labels, and photos of food.


---

## Settings

Tap the **Settings** button at the bottom.

Here you can choose which **AI assistant** the app uses to guess calories:

- **Apple** — Apple Intelligence, runs entirely on your iPhone 16+ (no API key needed). **Nutrition labels only.**
- **Mistral** — a cloud AI service (API key required). Nutrition labels and food photos.
- **Anthropic** — a cloud AI service (API key required). Nutrition labels and food photos.
- **llama.cpp** — runs on your own computer or server (no external service). Nutrition labels and food photos.

After you pick one, enter your **API key** (a secret password you get from the service)
and tap **Save**.

![LLM Settings](images/IMG_4113.PNG)

!!! note "Privacy"
    The app only sends food photos and food names to the AI service you choose.
    Your health data (heart rate, steps, weight) never leaves your phone.

---

## Tips

- The calorie numbers are **estimates**, not exact measurements. That is normal and expected.
- The more food you log, the more useful the chart becomes over time.
- To act on a food item in the list: **swipe left** to delete, **swipe right** to reuse, or **long-press** to edit.

---

[Privacy Policy](privacy_policy.md)
