<img src="screenshots/banner.png" alt="Uptake: Peptide & Diet Tracker">

# Uptake: Peptide & Diet Tracker

A private tracker for food, macros, supplements, injections and daily routines. One codebase ships as an Android app and a desktop app for Windows and Linux. Everything stays on the device: no account, no cloud, no ads, no tracking.

**Status:** live on the [Microsoft Store](https://apps.microsoft.com/detail/9PG60TF5P0MQ); Google Play release in progress.

> The source code is private because Uptake is a paid app. This repo shows what it does and how it's built.

<p>
  <img src="screenshots/01-today.png" width="200">
  <img src="screenshots/02-peptide.png" width="200">
  <img src="screenshots/03-macros.png" width="200">
  <img src="screenshots/04-week.png" width="200">
</p>

## Features

- **Daily checklist** of meals, pills, injections and habits, one tap each
- **Food and macros** to the gram: calories, protein, carbs, fat, sodium and micronutrients
- **Supplement stacks** for morning and night
- **Injection log** with your own schedule and site history
- **Reconstitution calculator** (vial amount + water → units) and a week-by-week **titration planner**
- **Reminders** that fire at exact times, even with the app closed
- **Multiple profiles** on one device
- **Export and import** a backup file to move to a new phone

## How it's built

| Part | Tech |
|------|------|
| App | Single-page vanilla JavaScript app, data in `localStorage` with versioned migrations |
| Android | Capacitor, scheduled local notifications, Android Auto Backup |
| Desktop | Electron with a tray icon so reminders keep firing; MSIX package for the Microsoft Store built on GitHub Actions |
| Privacy | No network calls and no analytics, so the store data-safety label is "no data collected" |

Privacy policy: https://jeiku5.github.io/uptake-privacy/
