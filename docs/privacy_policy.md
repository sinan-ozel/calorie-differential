# Privacy Policy — Calorie Differential

**App:** Calorie Differential (iOS / Android)  
**Report date:** 2026-05-21  
**Status:** DRAFT — requires legal review before publication

---

## 1. What data the app collects and stores

All data is stored exclusively on the user's device. The app has no servers, no user accounts, and no telemetry pipeline.

### 1.1 Data stored locally

| Data element | Storage | Source |
|---|---|---|
| Food entries (name, min/likely/max calories, serving size, timestamp) | `nutrition.db` SQLite | User input or AI-assisted |
| Heart rate records (BPM + timestamp) | `health.db` SQLite | HealthKit / Health Connect |
| Weight records (kg + timestamp) | `health.db` SQLite | HealthKit / Health Connect or user input |
| Step count (daily total) | `health.db` SQLite | HealthKit / Health Connect |
| Year of birth | `health.db` SQLite | HealthKit (iOS) or user input |
| Biological sex | `health.db` SQLite | HealthKit (iOS) or user input |
| Height (cm) | `health.db` SQLite | HealthKit / Health Connect or user input |
| LLM provider selection | `SharedPreferences` | User settings |
| LLM API keys (Mistral, Anthropic, self-hosted) | `SharedPreferences` | User settings |
| Selected graph time period | `SharedPreferences` | User settings |

### 1.2 Data transmitted off-device (user-initiated only)

The app never transmits data automatically. Data leaves the device only when the user explicitly triggers an AI-assisted food entry action.

| Feature | Data sent | Recipient |
|---|---|---|
| Camera / photo food entry | Cropped, compressed food photo (JPEG, ≤1024×1024) + calorie-estimation prompt | User-selected LLM provider (Mistral, Anthropic, or self-hosted) |
| AI Guess (text) | Food name string + calorie-estimation prompt | User-selected LLM provider |
| Web-search-augmented AI Guess | Food name string, web search query | Ecosia, DuckDuckGo, Yahoo (search engines); Open Food Facts API; USDA FoodData Central API; then results + prompt sent to LLM provider |
| Apple Intelligence (on-device) | Text prompt only, processed on-device | None — Apple Foundation Models Framework runs locally |

**No health data (heart rate, weight, steps, height, age, biological sex) is ever sent off-device.**

### 1.3 Data not collected

The app does not collect:
- Name, email, or any contact information
- Device identifiers, advertising IDs, or IP addresses
- Usage analytics or crash reports
- Location data

---

## 2. Legal basis for processing (GDPR)

| Data category | Legal basis | Notes |
|---|---|---|
| Health metrics (heart rate, weight, steps) | Explicit consent (Art. 9(2)(a) GDPR) | User grants HealthKit / Health Connect permission; purpose clearly stated in iOS Info.plist permission strings |
| Demographic data (age, sex, height) | Explicit consent (Art. 9(2)(a)) | Same permission grant; used solely for on-device energy expenditure model |
| Food diary entries | Contract / legitimate interest | Entered by the user for personal tracking |
| LLM API keys | Necessary for service | Stored at user's request; never transmitted to any party other than the chosen LLM provider |

---

## 3. Data sharing

The app shares data only with the LLM provider the user explicitly configures and only when the user triggers an AI action. The app:
- Does **not** sell personal data
- Does **not** share data with advertisers or analytics services
- Does **not** share data with Anthropic, Mistral, or any other party except as described above

Third-party LLM providers have their own privacy policies governing how they handle API requests:
- Anthropic: https://www.anthropic.com/legal/privacy
- Mistral AI: https://mistral.ai/privacy-policy
- Self-hosted: user-operated; no third-party involvement

---

## 4. Data security

- All data is stored in SQLite databases on the device's private application storage, inaccessible to other apps without root access.
- API keys are stored in `SharedPreferences` (Android) and `NSUserDefaults` (iOS). **Action required:** Migrate API keys to the platform secure keychain (Android Keystore / iOS Keychain) for stronger protection. See [ssl_tls.md](ssl_tls.md) for further detail.
- All external HTTP calls use HTTPS (TLS 1.2+).

---

## 5. Data retention

See [data_retention.md](data_retention.md) for detailed retention analysis. Summary:
- Food entries: retained indefinitely; user can delete individual entries or clear all.
- Health records: `hr_records` and `weight_records` are append-only with no automated purge — indefinite accumulation.
- No automatic data expiry is currently implemented.

---

## 6. User rights

Users can:
- **Access** all data by reading it within the app.
- **Delete** individual food entries (swipe-left in the table).
- **Correct** entries (long-press to edit).

Users currently **cannot** from within the app:
- Export all their data in a portable format.
- Delete all health data in one operation without uninstalling the app.
- Revoke LLM-provider access for data already transmitted (governed by each provider's policy).

**Note:** Since all data is stored exclusively on the user's device, uninstalling the app fully satisfies GDPR Art. 17 and CCPA deletion rights — there is no server-side copy for the developer to be compelled to erase. A dedicated "Delete all data" button in Settings is good UX (reset without reinstalling) and simplifies App Store review, but is not legally required.

---

## 7. Children

See [coppa_compliance.md](coppa_compliance.md). The app currently has no age gate. Users under 13 (US) or 16 (EU default) should not use the app without parental consent.

---

## 8. Changes to this policy

Any change in data practices (e.g., adding analytics) requires updating this policy and re-obtaining consent where legally required.

---

## 9. Contact

For privacy inquiries: sinan.ozel@pm.me
