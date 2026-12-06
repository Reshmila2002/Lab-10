# Campus Study Pods - Lab 10

React + TypeScript + Vite application for COSC 32133 / BECS 32263, following the supplied lab examples.

## Run locally

Install a current Node.js LTS release. Open a terminal inside this folder:

```sh
npm install
npm run dev
```

Open the URL printed by Vite (normally http://localhost:5173). Internet access is required for the Bootstrap 5.3.3 CDN links specified in the lab.

## Verify

```sh
npm run lint
npm run build
```

Use `npm run preview` after building to serve the production build locally.

## Task coverage

- Task 1: Vite React/TypeScript setup and Bootstrap links in `index.html`.
- Task 2: `src/types/pod.ts` defines the model; `src/data/pods.ts` contains four sample pods.
- Task 3: `Navbar`, `PodCard`, and `PodDetailModal` use typed props and Bootstrap classes.
- Task 4: `src/App.tsx` manages the active view, category filter, and selected pod with React state.
- Task 5: Verify with the browser Network panel that navigation, filtering, and opening details do not request another HTML document.

The specification table mentions `StepSelector.tsx`, but the detailed Task 3 instructions and App imports use `PodCard.tsx`. This project follows the detailed instructions.

## Expected behavior

All Pods shows four cards. Solo Pods shows POD-101 and POD-102; Group Pods shows POD-201 and POD-202. Badges distinguish Available, Occupied, and Maintenance. View Details displays the selected pod's location, category, capacity, status, and equipment. Both X and Close dismiss the modal. SPA Guide switches views without reloading the page. The Bootstrap grid adapts to screen width.

This is a static frontend with mock data, as required by the lab.

## Copy into your cloned repository

Copy this folder's contents into the clone's root, including `.gitignore` and `package-lock.json`. Keep the clone's existing `.git` folder. Do not copy `node_modules` or `dist`.

If this folder is already inside your clone, keep this layout and run commands from `study-pod-spa`.

After committing and pushing, GitHub displays the code. Publishing a running website requires separate hosting.

See `SCREENSHOT-CHECKLIST.md` for submission evidence and PDF order.
