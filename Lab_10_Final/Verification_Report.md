# Lab 10 verification report

Prepared on 6 December 2026 for PS/2022/107.

## Project and requirements

- Project location: `C:\Users\kawis\Desktop\Lab-10\study-pod-spa`.
- Primary requirements: the supplied 10-page COSC 32133 / BECS 32263 Lab Sheet 10 PDF.
- Existing project inspected; it was not recreated or redesigned during this verification request.
- Task 1: verified React, TypeScript and Vite configuration, Bootstrap 5.3.3 CDN CSS and bundle JS, React root entry, and successful startup. Historical scaffold output was not fabricated.
- Task 2: verified PodCategory, PodStatus and StudyPod contracts; all four original sample entries and their equipment match the lab.
- Task 3: verified typed Navbar, PodCard and PodDetailModal props, Bootstrap classes, green/yellow/grey badges and detail/close callbacks.
- Task 4: verified activeTab, filter and selectedPod state; All/Solo/Group filtering, keyed cards, guide navigation, all four modal contents, both close buttons and responsive layout.
- Task 5: verified the actual Chrome Network panel with recording active and Keep log enabled. The initial load was recorded, then startup requests were cleared before the demonstrated interaction sequence. The All request filter remained selected.
- The specification table's StepSelector.tsx inconsistency was resolved by following the detailed PodCard.tsx instructions. No duplicate component was created.

## Commands and results

- `npm run build`: executed successfully; TypeScript and Vite production build passed.
- `npm run lint`: executed successfully; zero warnings and zero errors.
- Actual development startup: `npm run dev -- --host 127.0.0.1`.
- Actual server URL: `http://127.0.0.1:5173/`.
- Integrated terminal startup: Vite 7.2.2 reported ready in 798 ms, captured in screenshot 05.
- Existing browser verification script rerun successfully: filters, modal display, both close buttons, guide navigation, mobile overflow check, Bootstrap computed background, no JavaScript page errors and only one initial document request during that independent test.
- Visible-browser verification: all four modal contents and both close methods were exercised. The document counter remained at two during the Network evidence sequence: the original browser launch plus one deliberate setup reload. No document requests were added by the subsequent SPA interactions.
- The Network panel shows one `data:image/svg+xml` resource when the modal opens. Its initiator is Bootstrap CSS; it is the close icon and is not an HTML document reload. No requests were hidden or recording stopped to create the screenshots.
- JavaScript `pageerror` events: none. The initial DevTools view showed an error indicator before the deliberate setup reload; its historical message was not captured, so this report does not certify that every startup console message was empty.

## Inspected files

- `index.html`, `package.json`, `package-lock.json`.
- `src/main.tsx`, `src/App.tsx`.
- `src/types/pod.ts`, `src/data/pods.ts`.
- `src/components/Navbar.tsx`, `src/components/PodCard.tsx`, `src/components/PodDetailModal.tsx`.
- `vite.config.ts`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `.oxlintrc.json` and `.gitignore`.

## Screenshot evidence and document checks

- Project/configuration/source evidence: 16 screenshots, plus 1 actual integrated-terminal screenshot.
- Browser UI evidence: 9 screenshots.
- Actual DevTools Network evidence: 6 screenshots.
- Total: 32 screenshots embedded in the Word document and PDF.
- Each screenshot was captured natively with Windows PrintWindow and saved as PNG. No source code, browser chrome or DevTools interfaces were simulated.
- A screen-capture trial containing the desktop pointer overlay was discarded and replaced by direct application-window capture. No pointer was erased or hidden by application CSS.
- All retained screenshots were visually checked for pointers, readability, relevant content and accidental unrelated information.
- All browser images contain the real tab showing PS/2022/107 and the real address bar. The full tab title was independently read from the browser.
- Long code files have overlapping captures covering every line. App.tsx coverage: lines 1-36, 32-62 and 57-86; the final brace is visible. The original editor sticky-scope lines are genuine VS Code UI.
- DOCX structural check: 32 inline images. All original PNG hashes match embedded media; Word deduplicates identical screenshots but preserves all 32 figure placements.
- PDF structural check: 33 pages, one portrait A4 cover and 32 landscape A4 evidence pages. Each evidence page contains its expected sequential figure caption and page number.
- PDF export: Microsoft Word native fixed-format export. The packaged render_docx.py was attempted first but could not find LibreOffice on Windows; the Word-exported PDF was rasterized with Poppler for visual review.
- Typography: Times New Roman, 2 cm margins, black academic headings, embedded screenshots with original aspect ratios and sequential captions.
- Source code and screenshot content were not altered for the document. No artificial evidence or historical creation output was added.

## Changes and limitations

- Only application source change during this verification request: `index.html` title changed to `PS/2022/107 | Campus Study Pods`, as explicitly requested.
- No dependency installation or upgrade was performed during this verification request.
- VS Code initially blocked its terminal with a workspace-trust prompt. The user manually selected Trust Folder & Continue; the genuine terminal screenshot was then captured.
- No Git commit or push was performed. Existing uncommitted project changes were preserved.
- No required screenshot is missing. The optional build-output screenshot was not added; successful build and lint execution are recorded above.
- The app requires internet access for the Bootstrap CDN resources specified by the lab.

## Deliverables

- Word document: `C:\Users\kawis\Desktop\Lab-10\Lab_10_Final\Lab_10_PS_2022_107.docx`.
- PDF: `C:\Users\kawis\Desktop\Lab-10\Lab_10_Final\Lab_10_PS_2022_107.pdf`.
- Screenshots: `C:\Users\kawis\Desktop\Lab-10\Lab_10_Final\Screenshots`.
- Checklist: `C:\Users\kawis\Desktop\Lab-10\Lab_10_Final\Screenshot_Checklist.md`.
- Package: `C:\Users\kawis\Desktop\Lab-10\Lab_10_Final.zip`.
