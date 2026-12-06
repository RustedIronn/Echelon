# Echelon

**A day planner set in a living 3D alpine valley, where the light follows the time of day.**

> Status: in development. The valley and the planning tools work; polish and deployment are ongoing.

| The valley, day | The valley, night |
|-----------------|-------------------|
| ![A 3D alpine valley in afternoon sun: a village and church below snow-capped peaks, a path through a flower meadow, cows grazing](docs/valley-day.jpg) | ![The same valley at night under a moon and stars, with lamplight in the village windows](docs/valley-night.jpg) |

## Why a valley

Planners are usually cramped, flat and loud. Echelon puts planning somewhere calm: a 3D valley that changes with the time of day, so the place you plan in tells you where you are in your day.

## What it does

- **Plan and Today** — a structured daily schedule with a timeline, task completion and a daily progress view.
- **Calendar** — look ahead and back across days.
- **Focus** — deep-work sessions with history, so you can see where your time went.
- **Habits** — a daily checklist with consistency tracking.
- **Insights** — reviews of past days to learn from them.
- **Money and workouts** — lightweight trackers alongside the daily plan.
- **Sync** — Google sign-in, with data stored in Cloud Firestore and synced across devices.
- **Desktop app** — a Tauri build with notifications, global shortcuts, autostart and deep links.

## Built with

React 19, Vite, Zustand, React Router, Framer Motion, Three.js with React Three Fiber (the valley), Firebase Authentication and Cloud Firestore, and Tauri for the desktop build.

## Run it locally

```bash
npm install
npm run dev
```

Firebase settings are read from environment variables; see `.env.desktop.example` for the desktop build.

## Project notes

Design and architecture notes live in [`docs/`](docs): `CODEMAP.md`, `WORLD-SPEC.md` and the redesign plans.

Built by [@RustedIronn](https://github.com/RustedIronn).
