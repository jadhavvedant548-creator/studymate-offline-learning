# StudyMate — Smart Offline Learning Tool | Phase 10

Complete English-only, non-AI educational prototype. No accounts, API keys, external libraries, remote fonts or backend. Original introductory sample lessons (not a verified college syllabus).

## Run locally
1. Extract the ZIP. Open the StudyMate_Phase10 folder in VS Code.
2. Install the Live Server extension if needed. Right-click index.html → Open with Live Server.
3. Wait for Offline library to display “Offline cache ready”. Disconnect internet and reload to test. Opening index.html directly supports basic functionality but not service-worker offline caching. Localhost or HTTPS is needed.
4. Open Accessibility studio using Aa to select an English speech rate, text size, high contrast, reading-friendly spacing and reduced motion. Read-aloud uses browser/device speech synthesis; audible output and offline voices depend on the device.

## Features by phase
1. Homepage, notes, practice, progress and feedback.
2. Responsive dashboard, CSS 3D-style book art, animations, themes.
3. Four subjects, 12 lessons, examples, search and filtering.
4. 24 flashcards, guided reading, glossary, formula/rule sheet.
5. English read-aloud with 5 speeds, pause/resume/stop, accessibility settings.
6. 24 questions, instant explanations, XP and eight badges.
7. Tasks, bookmarks, revision schedule with on-page due reminders.
8. Offline service worker, web app manifest, downloadable text notes and print/save PDF.
9. Progress charts, quiz history, downloadable reports and feedback, local storage.
10. Dependency-free architecture, HTML escaping for user-entered content, hosting security headers, syntax checks and isolated browser checks.

## Deploy with GitHub and Vercel
Create a repository, upload the contents of this folder at repository root (index.html must be at root), commit, import the repository into Vercel, choose Other/no framework, leave build command and output directory at defaults for a static site, and deploy. No environment variables needed. Verify the resulting HTTPS site and offline cache on your own devices. Vercel deployment has not been performed.

## Data and testing
All progress and feedback are local to the browser. They do not sync between devices or go to a teacher. Clearing browser data removes saved records. JSON/text exports are available; automatic import is not provided. Older V1.1 completion and feedback data can be migrated only when served from the same browser origin and storage remains available. Revision reminders are in-app only, not background notifications. See TEST_RESULTS.txt for tested and untested functions.

## Suggested final checks
Test all 8 navigation pages, quizzes, downloads, print PDF, speech output, theme persistence, offline reload after cache ready, and mobile usability on your actual browser. Keep this ZIP as a backup.

## Impact edition
English-only, no AI. Adds five practical scenarios, guided steps, answer feedback and locally saved activity completion. The logbook's late-stage feedback on simple notes, offline access, voice and usability informs this design. Early civic-service research and multilingual requirements are not implemented in this learning-focused edition. Activities are illustrative, not a validated curriculum. Browser and real-user testing remain pending. Run with VS Code Live Server; verify offline after first connected load. Previous version remains unchanged.
