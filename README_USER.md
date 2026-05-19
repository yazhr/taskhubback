# TaskHub — User Documentation

This document explains how to access and use TaskHub, login instructions, important assumptions, known limitations, important notes/warnings, and setup instructions.

1) How to access and use the application
- Access the running app in your browser at the frontend URL shown when you start the frontend server (default: `http://localhost:5173`).
- The app has three main screens: Tasks (manage tasks), Insights (summary and completion rate), and Calendar (view tasks by date). Use the header tabs to switch between them.
- Create a task by entering a title in the "Add task" input and pressing Enter or clicking "Add task". Change a task's status using the status dropdown on each task card.

2) Login instructions
- Sign in using Google auth. Click the "Sign in with Google" button on the Login screen.
- The app uses Firebase Authentication. Required Firebase config values are read from environment variables: `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, and `VITE_FIREBASE_APP_ID` (see `src/firebase.js`).

3) Important assumptions made
- Each user is uniquely identified by their Google account and task data is scoped to the signed-in user.
- Tasks in the Calendar use each task's `createdAt` timestamp. If you want tasks to be scheduled by due date, the backend and UI must be extended.
- Frontend expects API at `http://localhost:4000` by default (see `src/components/Dashboard.jsx` which reads `VITE_API_BASE`).

4) Known limitations
- No offline sync — the UI requires the backend to be available to load/save tasks.
- No per-task due-date or scheduling (createdAt is used for calendar grouping).
- No role-based access control or multi-user sharing — tasks are private to a Google user.
- The calendar is a simple month view and not a full-featured scheduler.

5) Important notes / warnings for users
- Do not commit or share sensitive Firebase API keys publicly. Use environment variables or secrets management for production.
- If port `5173` is already in use, the frontend server will try the next port automatically (up to 10 attempts). Check the console to see which port it bound to.
- The repository originally contained `node_modules`; these were removed from tracking and added to `.gitignore`. If you contributed by copying files in, run `npm install` in the relevant folders.

6) Setup instructions (developer / local run)
- Prerequisites: Node.js (recommended LTS), npm, and Git installed.

- Backend (taskhub-backend):
  ```powershell
  cd taskhub-backend
  npm install
  node server.js
  ```
  The backend listens on port `4000` by default.

- Frontend (taskhub-frontend):
  ```powershell
  cd taskhub-frontend
  npm install
  npm run dev
  ```
  The frontend serves files and logs the URL and port it uses (default `http://localhost:5173`). If 5173 is busy, it will try the next port.

- Environment variables
  - Create a `.env` or use your environment to set:
    - `VITE_FIREBASE_API_KEY`
    - `VITE_FIREBASE_AUTH_DOMAIN`
    - `VITE_FIREBASE_PROJECT_ID`
    - `VITE_FIREBASE_APP_ID`
    - (Optional) `VITE_API_BASE` to point the frontend to a different backend host.

- Stopping the servers
  - On Windows PowerShell: find and stop the process using the port (example):
    ```powershell
    netstat -ano | Select-String ":5173"
    Stop-Process -Id <PID> -Force
    ```

Additional notes
- Repository: https://github.com/yazhr/kovai.co_TaskHub.git
- File references in this project you may want to inspect:
  - `src/components/Dashboard.jsx` — main UI and API calls
  - `src/firebase.js` — Firebase configuration (reads environment variables)
  - `serve.js` / `start-server.js` — simple local static server used by the frontend

If you'd like, I can:
- Generate a README.md that replaces this file and add badges.
- Add a short Quick Start (one-command script) to start both servers concurrently.
- Add instructions for deploying to a simple host.

---
_Prepared on May 19, 2026_
