# 💊 MedReminder

Android app that reminds people to take their medication on time and keeps a history of every dose.
Built for elderly users and the family members who help them.

## Features

- **Two account types**: the person taking the medication and a family member
- **Medication schedule** with dosage, time, frequency, start and end dates, and instructions
- **Exact alarms** with notifications at the time of each dose, even with the phone idle
- Alarms are **restored after the phone restarts**
- **Dose confirmation**: mark each dose as taken, skipped or late
- **History** of every confirmation

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java |
| UI | Android Views · Material Components · Navigation (fragments) |
| Data | Room (SQLite) · ViewModel · LiveData |
| Scheduling | AlarmManager · BroadcastReceiver · Notifications |

Minimum Android version: 7.0 (API 24). Target: Android 14 (API 34).

## Project structure

| Package | Content |
|---|---|
| `data` | Room entities (`User`, `Medication`, `History`), DAO and database |
| `ui` | Fragments for login, registration, home, adding and confirming medication, history and profile |
| `receiver` | Alarm receiver and boot receiver that reschedules alarms |
| `util` | Alarm scheduling helpers |

## Running

Open the project in **Android Studio** and run it on an emulator or device.
On Android 13 and later, allow notifications; on Android 12 and later, allow exact alarms.
