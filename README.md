# FocusFlow

A calm, responsive study session tracker built for the GDSC Web Development induction task. FocusFlow helps students organise subjects, stay with one task at a time, and see their study habits build over time.

## Features

### Core requirements

- Create, rename, recolor, and remove study subjects.
- Start, pause, resume, reset, and complete a session for a selected subject.
- Review completed sessions with subject, duration, date, and time.
- See today's focus time, session count, and time by subject.
- Keep subjects, settings, and history after refresh with browser `localStorage`.
- Responsive layouts for desktop and mobile.

### Bonus features

- Configurable Pomodoro focus, short break, long break, and cycle intervals.
- Open focus mode with an elapsed timer.
- Configurable daily focus goal and progress indicator.
- Weekly focus-time charts on the dashboard and insights page.
- Optional browser notifications when focus and break intervals end.
- Light and dark themes.
- Export session history to CSV.
- A clear **Finish session** control to save focus early, with a small celebration for saved sessions and completed daily goals.
- Colorful progress accents, animated chart bars, responsive timer glow, and hover feedback. Motion follows the device's reduced-motion preference.

## Run locally

No build step, dependencies, API keys, or backend are required. Open `index.html` in a modern browser. For the installable app manifest and future service worker support, serve the folder from a local static web server (for example, VS Code Live Server or `python -m http.server`).

## How it works

The app is split into a small HTML shell, CSS design system, and plain JavaScript application logic. `src/app.js` owns the app state and renders the subject list, timer, totals, charts, and history. State is serialized to one versioned `localStorage` key (`focusflow.v1`); it never leaves the browser.

The Pomodoro timer uses a one-second interval for display and persists completed focus sessions with the chosen subject and actual interval duration. Break intervals are not counted as study time. The open focus timer tracks elapsed time across pauses. Weekly totals are calculated from completed session dates, beginning Monday in the user's local timezone.

Browser notifications are opt-in and use the standard Notifications API. If the browser does not support notifications or permission is declined, in-app completion messages still appear. CSV export is generated in the browser from the saved session list.

## Project structure

```text
.
├── index.html              # App screens and accessible controls
├── manifest.webmanifest    # Installable app metadata
├── public/
│   └── favicon.svg
├── src/
│   ├── app.js              # State, timer, charts, and interactions
│   └── styles.css          # Responsive light and dark themes
└── README.md
```

## Data and privacy

FocusFlow has no account system or server. Subjects, preferences, and sessions are stored in the current browser profile on this device. Clearing browser site data removes them. The Settings panel includes a **Clear all local data** action. CSV export downloads a local file when requested.

## Technical notes

- Stack: HTML, CSS, and vanilla JavaScript.
- Persistence: browser `localStorage`.
- Charts: responsive CSS bars rendered from locally calculated daily totals.
- Notifications: browser Notifications API; requires user permission.
- External services and paid APIs: none.

## Development notes

### Decisions

- **Plain HTML, CSS, and JavaScript:** The brief permits this stack, and it keeps the project easy to run and review without installing packages or configuring a backend.
- **Browser-local storage:** Subjects, preferences, and session history stay in the user's browser. This meets the brief's local persistence requirement and avoids collecting personal study data on a server.
- **CSS charts and animations:** The dashboard visuals use CSS and locally calculated session totals, so the app does not depend on a paid service or a charting API.
- **Opt-in notifications:** The app asks for browser permission only when the user enables timer notifications.

### Setup and implementation notes

- Open `index.html` directly for the basic app, or serve the project folder with a static local server to test the web app in a browser.
- No build command or package installation is needed.
- GitHub Pages hosts the same static files from the repository. The app has no server-side component.

### Challenges addressed

- The Settings panel did not open correctly during an earlier version. The modal lookup was corrected and the deployed Settings control was checked again.
- After visual updates, the page could show cached files. The asset version query was updated so browsers request the latest CSS and JavaScript.

### Manual review checklist

- Add, rename, recolor, and remove a subject.
- Start, pause, resume, finish, and reset a focus session.
- Refresh and confirm subjects, settings, and session history remain saved.
- Check the dashboard and Insights page at desktop and mobile widths.
- Enable notifications and confirm the browser permission prompt appears. Allow it, then let a focus or break interval finish to see the browser notification.

## GDSC requirement mapping

| Brief requirement | FocusFlow implementation |
| --- | --- |
| Add, edit, and delete subjects | Subject list and subject editor |
| Start, pause, and complete a session | Focus timer controls; completed intervals are saved |
| Select a subject before starting | Subject selector in the focus card |
| Session history | Insights page with subject filter and removal controls |
| Daily and subject totals | Today at a glance card |
| Persistent local data | `localStorage` |
| Responsive interface | CSS breakpoints for tablet and mobile |
| Pomodoro bonus | Configurable focus and break cycle |
| Daily goal bonus | Configurable goal and progress bar |
| Weekly chart bonus | Dashboard and insights charts |
| Notifications bonus | Opt-in browser notifications |

## Suggested walkthrough

1. Add or rename a subject.
2. Select it, adjust the focus interval in Settings, and start the timer.
3. Pause and resume to see the timer preserve remaining time.
4. Finish an interval and view the saved subject, duration, and timestamp in Insights.
5. Change the daily goal and Pomodoro cycle, then observe the dashboard progress and weekly chart.
6. Optionally enable notifications and export the session history as CSV.

## License

This project is provided for the GDSC Web Development induction task. Add a license if you plan to distribute or reuse it publicly.

