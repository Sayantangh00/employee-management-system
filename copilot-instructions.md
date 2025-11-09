## Copilot / AI agent instructions for this repository

Quick overview
- This is a small React + Vite single-page app (SPA) using Tailwind + PostCSS and ESLint.
- Dev server: `npm run dev` (Vite). Build: `npm run build`. Lint: `npm run lint`.

What matters most to be productive
- App bootstraps in `src/main.jsx` which wraps `<App />` with `AuthProvider`.
- Authentication & primary app state are tiny and stored in browser localStorage. See: `src/context/AuthProvider.jsx` and `src/utils/localStorage.jsx`.
- Components are organized by feature under `src/components/` (e.g., `Auth/`, `Dashboard/`, `TaskList/`, `other/`). Use the same feature-folder convention for new UI code.

Key files and patterns (concrete examples)
- AuthProvider (src/context/AuthProvider.jsx)
  - On mount it calls `setLocalStorage()` then reads `getLocalStorage()` to set `userData`.
  - It exposes context value `[userData, setUserData]` (tuple) to children — follow that shape when reading or updating auth-related data.
- Local storage helpers (src/utils/localStorage.jsx)
  - `setLocalStorage()` seeds `employees` and `admin` keys in localStorage with JSON arrays.
  - `getLocalStorage()` returns `{ employees, admin }` by parsing those keys.
  - When mutating user or task data, update both localStorage and the `AuthContext` state:
    - `localStorage.setItem('employees', JSON.stringify(updatedEmployees))`
    - then call `setUserData(updatedEmployees)` (or a wrapper) so UI updates immediately.

Project conventions and gotchas (do not guess — follow these)
- Feature folders: put UI and subcomponents under `src/components/<Feature>/`. Example: task-related views live under `src/components/TaskList/`.
- Utilities go in `src/utils/` (e.g., `localStorage.jsx`). Context providers live in `src/context/`.
- The app expects `setLocalStorage()` to be called at startup to seed sample data. Be cautious removing or changing that behavior: some flows rely on those seeded keys.
- There is a commented-out `localStorage.clear()` in `AuthProvider.jsx` — agents should NOT enable it unless explicitly asked to reset data.

Build, run, lint (explicit commands)
- Start dev server (hot reload): `npm install` then `npm run dev` (defaults to Vite port, usually http://localhost:5173).
- Build for production: `npm run build`.
- Preview production build locally: `npm run preview`.
- Linting: `npm run lint`. The project uses ESLint with react/react-hooks plugins (fail on warnings as configured).

Integration points & external deps
- Vite (dev server and build)
- Tailwind + PostCSS (styling; config at `tailwind.config.js` and `postcss.config.js`).
- ESLint (config at `eslint.config.js`).

How to make common changes (examples)
- Add a new task UI: create `src/components/TaskList/MyNewTask.jsx`, export default, then import in `TaskList.jsx` and wire it into the existing lists.
- Update employee tasks: edit array returned by `getLocalStorage()`, write back with `localStorage.setItem('employees',JSON.stringify(...))`, and update `AuthContext` state using `setUserData(...)` so the UI reflects the change.

Testing & debugging
- No automated tests present. Rely on the dev server for fast iterations.
- Useful debug pattern: in the browser console inspect `localStorage.getItem('employees')` to verify seed data.

When you (the AI) modify files
- Prefer minimal, focused edits. Keep component and hook shapes intact (e.g., don't change `[userData,setUserData]` to an object without updating all consumers).
- Update or add ESLint-safe code; run `npm run lint` to validate changes.

If anything is unclear or you want the agent to take a specific action (add feature, migrate storage, add tests), tell me which task and I'll update these instructions or implement the change.

References (start here)
- `src/context/AuthProvider.jsx` — central app state provider
- `src/utils/localStorage.jsx` — seed and read helpers for employees/admin
- `src/components/` — feature-based UI structure
- `package.json` — scripts: `dev`, `build`, `lint`, `preview`
