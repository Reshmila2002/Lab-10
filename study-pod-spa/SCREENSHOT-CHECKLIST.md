# Lab 10 screenshot and PDF checklist

Submission: a PDF containing code and UI screenshots. Deadline in the sheet: 9 December 2026.

Capture your own project after copying it into your cloned repository. Keep the file name visible in code screenshots and the address bar visible in browser screenshots. Split long code files across readable screenshots rather than shrinking the font.

## Recommended PDF order

Start with a cover containing the lab title, your name, student number, and GitHub repository URL. Add these screenshots with short captions:

1. **Task 1 - Setup:** VS Code Explorer showing the folder structure, `package.json`, and terminal after successful `npm install`. Do not rerun the scaffold command inside an existing project for a screenshot.
2. **Task 1 - Bootstrap:** entire `index.html`, including CSS and bundle JS CDN links and the React entry script.
3. **Task 2 - Types:** entire `src/types/pod.ts`.
4. **Task 2 - Data:** all of `src/data/pods.ts`, including all four entries.
5. **Task 3 - Navbar:** all of `src/components/Navbar.tsx`.
6. **Task 3 - Cards:** all of `src/components/PodCard.tsx`, including typed props, badge helper, and button handler.
7. **Task 3 - Modal:** all of `src/components/PodDetailModal.tsx`, including typed props, null check, details, and close buttons.
8. **Task 4 - App:** all of `src/App.tsx`, split across overlapping screenshots. Include state, filtering, navigation, card mapping, guide, and modal.
9. **Task 4 - Entry:** `src/main.tsx` mounting App.
10. **Task 4 - Server:** successful `npm run dev` terminal output with its local URL.
11. **Task 4 - All Pods:** directory with All Pods selected and all four cards visible.
12. **Task 4 - Solo Pods:** Solo Pods selected; only Quiet Corner Pod A and Focus Booth B visible.
13. **Task 4 - Group Pods:** Group Pods selected; only Seminar Pod North and Project Pod South visible.
14. **Task 4 - Details:** View Details for Seminar Pod North, showing ID, Level 2, Group, capacity 6, Available, equipment, and Close. Also verify both X and Close work.
15. **Task 4 - Guide:** SPA Guide selected, with its explanation visible.
16. **Task 5 - Network:** app and DevTools Network panel, using the procedure below.
17. **Validation (recommended):** successful output of `npm run lint` and `npm run build`.
18. **GitHub (recommended):** pushed repository with code files and latest commit. This supplements the required code and UI evidence.
19. **Responsive layout (optional):** narrow browser view with stacked cards and no horizontal overflow.

The lab does not specify an exact screenshot count. Long source files need extra screenshots.

## Task 5: show no document reload

1. Open the running app in Chrome or Edge.
2. Press F12 or Ctrl+Shift+I and select Network.
3. Ensure recording is enabled (red indicator). Enable Preserve log.
4. Select the **Doc** request filter and reload once. The original HTML document request should appear, normally named `localhost` or `/`.
5. Keep recording. Click SPA Guide, return to Pods Directory, select Solo Pods, and open View Details. Do not reload during these interactions.
6. Capture the app with the modal open and the Network panel still showing only the original document request. The document count should not increase during the interactions.
7. Caption: "After the initial load, navigation, filtering, and pod details update React state without requesting another HTML document."

An empty panel with recording disabled does not demonstrate SPA behavior. Startup Bootstrap requests and Vite development connections are expected; the check concerns additional HTML page loads.

## Create the PDF

In Word or Google Docs, add headings for each task, insert screenshots in the order above, and caption each image. Use landscape pages for wide screenshots where needed. Export as PDF and reopen it to check readability, order, and clipped images.

Suggested filename: `Lab10_YourStudentNumber.pdf`. Use your own student number and follow any naming rule your lecturer provided separately.
