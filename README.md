# Contomo desktop

Offline desktop version of your Contomo pomodoro timer (Electron).

## Run from source (Windows / Mac / Linux)
1. Install Node.js (https://nodejs.org) once.
2. In this folder: `npm install` then `npm start`

## Build an installer for your own system
`npm install` then `npm run dist` - the installer/app appears in `dist/`
(Windows: .exe installer + portable .exe, Mac: .dmg, Linux: .AppImage).

## Notes
- Fonts are bundled, so the timer, tasks, XP, themes and rain sound all work with no internet.
- Friends sync (PeerJS) and the AI task breakdown download their code online, so they only work when connected. Without internet the built-in local planner is used.
- Your data is saved on this computer inside the app's own storage.
