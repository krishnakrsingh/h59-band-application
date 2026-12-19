# h59-band-application

A Flutter BLE companion app for the screenless **H59** smart band (`H59_BA06`), built around a reverse-engineered GATT protocol and strict real-data-only reporting.

![Flutter](https://img.shields.io/badge/Flutter-3.35-02569B?style=flat-square&logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.9-0175C2?style=flat-square&logo=dart)
![Protocol](https://img.shields.io/badge/BLE-Reverse%20Engineered-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Why This Exists

Most budget screenless wearables lock users into noisy vendor apps. This project reverse-engineers the H59 band's Bluetooth Low Energy protocol and provides a clean, transparent Android companion that:

- **Never fabricates health readings** — unknown fields render as `—`.
- **Protects notification privacy** — only category bytes are sent over BLE; message text, titles, senders, and package names stay on the phone.
- **Reports real write state** — distinguishes phone BLE stack write acceptance from band acknowledgement.
- **Supports optional AI summaries** — opt-in Gemini insights over aggregated stats only (never raw sensor samples or notification text).

---

## App Structure

| Tab | What It Shows |
| :--- | :--- |
| **Today** | Heart rate, steps, sleep, battery, highlights & quick actions |
| **Insights** | Heart rate, steps, sleep & SpO₂ trends, statistics & optional Gemini report |
| **Track** | Band-derived activity, sleep, sport, naps & workouts |
| **Band** | Connection state, battery, firmware, find band & recent events |
| **Settings** | Controls, reminders, alerts, permissions, privacy, data & AI configuration |

---

## Documentation

- [`docs/README.md`](docs/README.md) — Documentation index
- [`docs/REALNESS.md`](docs/REALNESS.md) — Real-data honesty ledger
- `docs/RE_*.md` — BLE protocol reverse-engineering notes
- [`docs/UX_AUDIT.md`](docs/UX_AUDIT.md) — UI & navigation audit

---

## Build & Run

Requires **Flutter 3.35.7**, **Dart 3.9.2**, and **JDK 17**.

```bash
git clone https://github.com/krishnakrsingh/h59-band-application
cd h59-band-application
flutter analyze --no-pub
flutter test --no-pub
flutter build apk --debug --no-pub
```

Install on a connected Android device:
```powershell
adb devices
adb -s <device> install -r build\app\outputs\flutter-apk\app-debug.apk
adb shell am force-stop com.qcwireless.qcwatch   # releases vendor GATT lock
```

---

## License

[MIT](LICENSE) · [krishnakr.com](https://krishnakr.com)
