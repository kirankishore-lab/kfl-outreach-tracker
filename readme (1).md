# KFL Outreach & Task Tracker

A lightweight, single-file web application for tracking daily outreach volume and managing deadline-driven tasks—built for **Kiran Future Labs (KFL)** with zero dependencies, no backend required, and instant local persistence.

## Features

- **Clickable Outreach Counter Cards:** Track Cold Emails, LinkedIn DMs, Instagram DMs, Cold Calls, Follow-ups, Replies, Calls Booked, or any custom metric. Each click increments the count with visual pop and glow feedback.
- **Custom Metrics:** Add new outreach categories directly from the dashboard as your campaigns evolve.
- **Deadline-Aware To-Do List:** Add tasks with priority levels and exact due dates/times, complete with live countdowns and status filters (`All`, `Pending`, `Completed`, `Overdue`).
- **Triple-Layer Notifications:** Checks deadlines every 10 seconds while the tab is open and triggers:
  - Native **Browser/Desktop Notifications** (Notification API)
  - Synthesized **Audio Chime** (Web Audio API—no external audio files)
  - **In-App Visual Alerts & Toasts** highlighting due and overdue tasks
- **100% Local Persistence:** All data is saved automatically in your browser's `localStorage`. Nothing is sent to an external server.
- **JSON Backup & Restore:** One-click **Export JSON** and **Import JSON** to back up your stats or move them between browsers and devices.
- **High-Contrast Dark UI:** Designed in obsidian black (`#09090b`), dark zinc (`#18181b`), and electric lime (`#e3fb10`).

## Quick Start

1. Download or clone this repository:
   ```bash
   git clone https://github.com/kirankishore-lab/kfl-outreach-tracker.git
   ```
2. Open `kfl-outreach-tracker.html` (or rename it to `index.html`) directly in any modern browser.
3. Click **Enable Alerts** and select **Allow** when prompted for notification permissions so deadline alerts can pop up.

## Deploying to Vercel / GitHub Pages

Since the app is a single static HTML file, you can deploy it in seconds:
- Rename `kfl-outreach-tracker.html` to `index.html`.
- Push to GitHub and enable **GitHub Pages** (`Settings → Pages → Branch: main → / (root)`), or import the repo directly into **Vercel** with default settings.

## Notes on Data & Notifications

- **Privacy by Default:** Because data lives in `localStorage`, anyone else opening your deployed URL on their own device starts with a blank dashboard and cannot see your numbers.
- **Keep the Tab Open for Alerts:** Browser-based timers only run while the tab is open (minimized/background is fine). For alerts when the browser is closed, connect deadlines to a webhook (such as n8n → Telegram/Discord/Email).
- **Backups:** Clearing browser site data wipes `localStorage`. Use **Export JSON** regularly to keep a safe backup.

## License

This project is licensed under the [MIT License](LICENSE).