# CLAUDE.md

Daily-practice journal web app ("תרגול יומי לחיווט מחדש של המח הרגיש"). Static site served by GitHub Pages at https://ruthielax-pixel.github.io/HSP-Rewire-daily/ and installable as a PWA. No build step, no dependencies, no server.

Owner: ruthielax-pixel. Maya is a collaborator. The users communicate in Hebrew — reply in Hebrew unless asked otherwise.

## Files

- `index.html` – the whole app (HTML + CSS + JS in one file, ~2000 lines). Keep it a single self-contained file.
- `sw.js` – service worker: precaches app files, network-first (`cache: 'no-cache'`) for the page, cache-first for icons, runtime cache for Google Fonts.
- `manifest.webmanifest`, `icons/` – PWA install metadata and icons.

## Rules

- **Bump `VERSION` in `sw.js` on every change to any app file**, otherwise installed copies keep serving the old cache. Add any new app file to `APP_FILES` in `sw.js`.
- **`index.html` uses CRLF line endings.** Preserve them; a whole-file line-ending change makes the diff unreadable.
- UI text is Hebrew, `dir="rtl"`. Charts are drawn as inline SVG / CSS by hand — no chart libraries or CDNs (the app must work offline).
- Work on a branch and open a Pull Request; don't push to `main` directly. Owners also upload files through the GitHub web UI, so fetch the latest `main` before starting.
- Test changes in headless Chrome (Playwright with `executablePath: '/usr/bin/google-chrome'`): no page errors, and the flows you touched actually work.

## Data model (localStorage — real user data lives here, don't break it)

All keys start with `dailyRewire-`. Never rename or restructure existing keys/fields without a migration that still reads the old format.

- `dailyRewire-YYYY-MM-DD` – one daily entry (object with `date` + form fields). Only keys matching `/^dailyRewire-\d{4}-\d{2}-\d{2}$/` are daily entries; use `isDailyEntryKey()` / `getAllDailyEntries()` — never `startsWith('dailyRewire-')` for entries.
- An entry may be partial (e.g. only `anchor`, saved instantly when the anchor sentence is chosen). Averages and trend charts must skip missing values, not treat them as 0.
- `dailyRewire-draft-YYYY-MM-DD` – unsaved form draft; not counted anywhere. Removed on "שמור יומי".
- `dailyRewire-weekly-reflection-<Sunday date>`, `dailyRewire-monthly-reflection-YYYY-MM`, `dailyRewire-yearly-reflection-YYYY` – reflections. Legacy single keys `dailyRewire-monthly-reflection` / `dailyRewire-yearly-reflection` are still read as fallback.
- Settings: `dailyRewire-weekly-reminder-*`, `dailyRewire-last-backup`, `dailyRewire-install-dismissed`.
- `dailyRewire-routine` – the "היום שלי" routine: current `morning`/`day`/`evening` module ids (day always starts with the fixed `d-identify`, `d-stop`, `d-replace`), `mantras`, `futureVideoUrl`, and `history` = routine versions `{ from: 'YYYY-MM-DD', morning, day, evening }`. Past days are evaluated with the version in effect on that date (`routineForDate`); never recompute history from the current routine.
- `dailyRewire-custom-exercises` – personal exercises `{ id: 'c-…', name, description, timeSection, createdAt, updatedAt, isDeleted }`. Delete = `isDeleted: true` (keep the record so history still shows its name).
- `dailyRewire-cycles` – 21-day cycles `{ cycleId, cycleNumber, startDate, endDate, status: 'active'|'completed'|'planned', createdAt, completedAt }`. Only one active cycle; a cycle becomes completed once today > endDate. Starting a journey creates the active cycle plus 2 `planned` cycles chained day after day; a planned cycle becomes active on its startDate (`getCycles`). Users can add more planned cycles or remove the last planned one. `dailyRewire-cycles-planned-added` marks the one-time upgrade that gave journeys already in progress their 2 planned cycles.
- Practice data from "היום שלי" lives in the daily entry (saved instantly): counters `triggerCount`, `stopCount`, `identitySuccessCount`, `futureSelfCount`, `gratitudeThoughtCount`, `regulationCount`, `identifiedVoices`, `practiceNotes`; done marks `gratitudeSaid`, `mantraSaid`, `mantraToday`, `selfLoveExercise`, `practiceDone[moduleId]`; lists `proudOf`, `goodThings`, `gratefulFor` (for `e-proud`/`e-good`, "אמרתי בעל פה" = `practiceDone[id]`; the module counts as done if written or said). The 21-day board is computed from these — don't store completion twice.
- Day status in the journey: morning/evening modules and custom exercises count one each; during the day, identify, stop and replace count one each (replace = any of the 4 tools > 0).
- Backup file format: `{ app: 'hsp-rewire-daily', version: 1, exportedAt, data: { key: rawString } }`. Restore merges (overwrites same keys, keeps the rest). Keep restore compatible with existing backup files.

## Conventions

- Periods are calendar-based: week Sunday–Saturday, real month length, calendar year (`getCalendarPeriod`). The "daily trends" view uses rolling 14/30/90 days.
- Dates are local `YYYY-MM-DD` via `formatDate()`; don't use `toISOString()` for dates (UTC shifts the day in Israel).
- There is leftover unused code for 21/42/63-day summaries (no matching HTML) — unrelated to the new 21-day journey. Harmless; remove only if asked.
- The main tracking screen is "המסע שלי – 21 ימים" (`#journeyView`). The old weekly/monthly/yearly/trends screens, the detailed journal (`#dailyView`) and the dashboard anchor card are no longer reachable from the UI (their markup is kept hidden so old code keeps working); their stored data is untouched and still in backups.
- Removed modules stay in `routineModules` with `retired: true` (e.g. `m-anchor`) so past days still display correctly; they are not offered in the builder and are dropped from the saved routine as a new version from today (`removeRetiredModulesFromRoutine`).
- In "היום שלי", identify and stop have only +/− counters (no voice picker, no word notes); the 4 replacement tools keep optional word notes.
