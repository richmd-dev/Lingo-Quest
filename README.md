# LingoQuest — Interactive Language Learning Web App

A responsive English-to-Spanish beginner vocabulary learning prototype created with HTML, CSS and vanilla JavaScript.

## Run the project
1. Extract `LingoQuest_Source_Code.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Choose **Lessons**, **Quiz**, **Word match**, or **Rewards**.

No installation, account, server, framework or API key is needed. An internet connection is optional; the custom Google font may fall back to your system font if offline. Text-to-speech depends on the device/browser voice engine.

## Main features
- 3 beginner topics, containing 18 Spanish vocabulary words in total
- Browser text-to-speech via the Web Speech API (`speechSynthesis`, `es-ES`)
- Randomized 5-question multiple-choice quizzes
- Randomized 5-pair matching game
- XP: +20 for a newly completed lesson, +10 for each correct quiz answer, +30 for a complete matching round
- 4 unlockable badges
- Persistent XP, badge prerequisites and completed lessons using `localStorage`
- Responsive mobile and desktop navigation

## File structure
- `index.html` — pages, navigation and semantic layout
- `styles.css` — visual styles and responsive layouts
- `app.js` — lesson data, quiz/game logic, scoring, speech and persistence

## Manual tests
1. Open all five pages from desktop and mobile navigation.
2. Click the speaker next to a Spanish word and check spoken output (when supported).
3. Finish a lesson; confirm +20 XP and that it cannot be claimed again.
4. Complete a quiz; verify +10 XP for each correct answer and result screen.
5. Match all five pairs; confirm +30 XP and the matching badge.
6. Refresh the page; XP, completed lessons and badges should persist.
7. Reset progress from Rewards; verify the confirmation dialog and cleared progress.

## Current limitations and future work
- Beginner Spanish only; vocabulary is a local sample, not an adaptive course.
- No user accounts, cloud synchronization, teacher dashboard or backend.
- Speech playback availability and voice quality vary across devices.
- No speech recognition, live pronunciation scoring, or audio downloads.
- Basic accessibility support; formal screen-reader and cross-browser testing is needed before deployment.
- XP represents engagement, not a validated assessment of language proficiency.

## Development considerations
The app reduces setup friction through a static site, uses a simple local data model for content, and avoids repeating XP for completed lessons. Browser speech differences, persisting progress without a backend, scoring correctness and mobile layouts are key technical design challenges. These are documented as **implementation considerations**, not as claims of problems observed during a real user study.
