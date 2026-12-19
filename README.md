# KeyPlay — Complete Release

A responsive, browser-based virtual keyboard and typing academy. This release runs without API keys or a backend and saves guest progress in the browser's localStorage.

## Run on Windows
1. Extract the ZIP.
2. Open the `keyplay-complete` folder in VS Code.
3. Open Terminal → New Terminal. If PowerShell blocks npm scripts, open Command Prompt (Win+R → `cmd`) and `cd` into this folder.
4. Run `npm install`
5. Run `npm run dev`
6. Open the Local URL shown by Vite (usually http://localhost:5173).

## Included
- Dashboard, XP, levels, session history, practice time, best WPM and streak
- Interactive PC-style virtual keyboard with key explanations, Shift/Caps Lock, symbols, and typing area
- Beginner/intermediate/advanced typing passages, live WPM/accuracy/errors, free practice and timed tests
- Daily challenges, XP rewards and achievement badges
- Searchable shortcut library with learned tracking and quiz
- Exam preparation section and checklist
- Profile name, dark/light theme, sound toggle, export/import progress and reset
- Responsive layout and basic PWA manifest/service worker

## Important limitations
- Progress is saved locally in this browser on this device. It does not sync across devices.
- Cloud login/registration requires a Supabase project, URL and anon key. No credentials are included in this project.
- The virtual keyboard is a simulator inside the webpage; browser security does not let it type into other apps or control the operating system.
- The sound toggle is a simple generated key tone; availability depends on browser audio permissions.
