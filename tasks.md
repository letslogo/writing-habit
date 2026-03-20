# Writing Habit App — Task Breakdown

Each task is one discrete unit of work for an AI agent. Complete tasks in order within each phase. Do not begin a phase until all tasks in the previous phase are complete.

---

## 0. Design & Visual Direction

- [ ] **0.1** — Generate mockup: Editor View (title field, TipTap body, word count bar, goal progress indicator, menu button)
- [ ] **0.2** — Generate mockup: Sidebar (overlay drawer, notes list with title + date, New Note button, Stats + Settings nav)
- [ ] **0.3** — Generate mockup: Stats Screen (52-week heatmap, current streak, longest streak, total words, total days)
- [ ] **0.4** — Generate mockup: Settings Screen (dark mode selector, daily goal input, sound toggle, export button)
- [ ] **0.5** ⚠️ USER APPROVAL GATE — User reviews all 4 mockups and approves visual direction. Do not proceed to Phase 1 until approved.

### Required Design Deliverables (output of Phase 0)

All design files must be saved to a `/design` folder in the project root before Phase 1 begins:

```
/design/
  editor-view.png
  sidebar.png
  stats-screen.png
  settings-screen.png
  design-spec.md
```

**`design-spec.md` must include:**

| Section | What to capture |
|---|---|
| **Colors** | Hex/HSL values for every color — background, surface, text, accent, muted — for both light and dark mode |
| **Typography** | Font family, sizes per element (body, heading, caption, label), weights, line heights |
| **Spacing** | Base spacing unit and scale (e.g., 4px or 8px base) |
| **Border radius** | Values used on cards, inputs, buttons |
| **Shadows** | Any `box-shadow` values |
| **Transitions** | Duration + easing for all animations (sidebar slide, progress bar fill, etc.) |
| **Component notes** | Screen-by-screen notes on anything not obvious from images (e.g., sidebar width, progress bar direction) |

> Agents will use `design-spec.md` as the source of truth for all values in `tokens.css` and component CSS. No design decisions should be made during implementation.

---

## 1. Foundation

- [ ] **1.1** — Initialize Vite + React project in the project root (`npx create-vite@latest . -- --template react`)
- [ ] **1.2** — Install all dependencies:
  - [ ] **1.2.1** — `@tiptap/react`, `@tiptap/pm`, `@tiptap/starter-kit`, `@tiptap/extension-markdown`
  - [ ] **1.2.2** — `idb`, `vite-plugin-pwa`, `jszip`, `uuid`, `react-router-dom`
- [ ] **1.3** — Configure `vite.config.js` with `vite-plugin-pwa` (manifest: name, icons, display: standalone, theme color)
- [ ] **1.4** — Create `src/styles/tokens.css` — all CSS custom properties: colors (light + dark), typography, spacing, radius, shadows, transition durations
- [ ] **1.5** — Create `src/styles/global.css` — reset, base `body`/`html` styles, dark mode via `[data-theme="dark"]` on `<html>`
- [ ] **1.6** — Create `src/db/index.js` — initialize IndexedDB (`writing-habit-db`) with three object stores: `notes`, `dailyStats`, `settings`
- [ ] **1.7** — Create `src/db/notes.js` — implement:
  - [ ] **1.7.1** — `createNote()` — generates UUID, sets `createdAt`, `updatedAt`, `title: ''`, `content: ''`
  - [ ] **1.7.2** — `getNote(id)`, `getAllNotes()` (sorted by `updatedAt` desc)
  - [ ] **1.7.3** — `updateNote(id, changes)`, `deleteNote(id)`
- [ ] **1.8** — Create `src/db/dailyStats.js` — implement:
  - [ ] **1.8.1** — `getTodayStats()` — fetch record for today's date (YYYY-MM-DD)
  - [ ] **1.8.2** — `upsertTodayStats(wordCount)` — create or update today's record
  - [ ] **1.8.3** — `getAllStats()` — fetch all records
- [ ] **1.9** — Create `src/db/settings.js` — `getSetting(key)`, `setSetting(key, value)`; defaults: `{ goal: 200, darkMode: 'system', soundEnabled: true }`
- [ ] **1.10** — Create `src/context/SettingsContext.jsx` — loads settings from DB on mount, applies `data-theme` to `<html>`, exposes `updateSetting(key, value)`
- [ ] **1.11** - Create src/App.jsx - router with routes: / (conditional redirect: onboarding or recent note), /onboarding -> OnboardingPage, /note/:id -> EditorPage, /stats -> StatsPage, /settings -> SettingsPage
- [ ] **1.12** - Extend src/db/settings.js defaults with onboardingComplete: false; persist/read this value

---

## 2. Core Editor

- [ ] **2.1** — Create `src/pages/EditorPage.jsx` — on mount: load note by `:id`, or most recent, or create new and redirect; renders `Sidebar`, `NoteTitle`, `NoteEditor`, `WordCountBar`
- [ ] **2.2** — Create `src/components/NoteTitle.jsx`:
  - [ ] **2.2.1** — Large styled heading input (Apple Notes style), separate from body
  - [ ] **2.2.2** — Autosaves on change via `updateNote()`
  - [ ] **2.2.3** — Placeholder: truncated first body line if title empty, *"Untitled"* if body also empty
- [ ] **2.3** — Create `src/components/NoteEditor.jsx`:
  - [ ] **2.3.1** — TipTap instance with `StarterKit` + `Markdown` extension; stores content as Markdown string
  - [ ] **2.3.2** — Loads `note.content` on mount
  - [ ] **2.3.3** — Debounced autosave (500ms) on content change
- [ ] **2.4** — Create `src/components/WordCountBar.jsx` — displays current word count + daily goal progress (e.g., `"312 / 500 words today"`); subtle, non-distracting
- [ ] **2.5** — Create `src/components/Sidebar.jsx`:
  - [ ] **2.5.1** — Fixed overlay drawer, slides in from left, closes on backdrop click
  - [ ] **2.5.2** — New Note button (creates note, navigates, closes sidebar)
  - [ ] **2.5.3** — Notes list, Stats link `/stats`, Settings link `/settings`
- [ ] **2.6** — Create `src/components/NoteListItem.jsx` — title with fallback, relative `updatedAt` date, click opens note

---

## 3. Daily Goal System

- [ ] **3.1** — Create `src/hooks/useSessionWordCount.js`:
  - [ ] **3.1.1** — On mount: read today's cumulative total from `dailyStats` DB
  - [ ] **3.1.2** — On each TipTap update: increment session counter (words typed, deletions don't reduce count)
  - [ ] **3.1.3** — Write updated total to DB on each change; reset session delta at midnight
  - [ ] **3.1.4** — Returns `{ todayTotal, goalHit }`
- [ ] **3.2** — Wire `useSessionWordCount` into `NoteEditor.jsx`; pass `todayTotal` and `goalHit` to `WordCountBar` and `GoalCelebration`
- [ ] **3.3** — Update `WordCountBar.jsx` — animated progress bar that fills as words accumulate toward daily goal
- [ ] **3.4** — Create `src/components/GoalCelebration.jsx`:
  - [ ] **3.4.1** — Triggered once when `goalHit` becomes `true`
  - [ ] **3.4.2** — Subtle animation (confetti burst or radial glow); auto-dismisses after ~2 seconds
  - [ ] **3.4.3** — If `soundEnabled`: play short audio cue (Web Audio API tone)

---

## 4. Stats Screen

- [ ] **4.1** — Create `src/utils/streaks.js`:
  - [ ] **4.1.1** — `getCurrentStreak(stats)` — consecutive days with wordCount > 0 ending today
  - [ ] **4.1.2** — `getLongestStreak(stats)` — historical max consecutive days
- [ ] **4.2** — Create `src/utils/streaks.test.js` — unit tests:
  - [ ] **4.2.1** — Returns 0 with no data
  - [ ] **4.2.2** — Correct streak for consecutive days
  - [ ] **4.2.3** — Streak resets on missed day
  - [ ] **4.2.4** — Longest streak survives gaps
- [ ] **4.3** — Create `src/components/Heatmap.jsx`:
  - [ ] **4.3.1** — Trailing 52-week CSS grid (7 rows × 53 cols)
  - [ ] **4.3.2** — Cell color intensity mapped to quartile buckets (0, 1–99, 100–249, 250–499, 500+)
  - [ ] **4.3.3** — Hover tooltip: date + word count; current week highlighted
  - [ ] **4.3.4** — Horizontally scrollable on mobile
- [ ] **4.4** — Create `src/components/StatsSummary.jsx` — 4-card grid: current streak, longest streak, total words, total days
- [ ] **4.5** — Create `src/pages/StatsPage.jsx` — back nav header; renders `Heatmap` and `StatsSummary`

---

## 5. Settings & Export

- [ ] **5.1** — Create `src/utils/export.js` — `exportData(notes, stats)`:
  - [ ] **5.1.1** — Create JSZip; add one `{slug}.md` per note
  - [ ] **5.1.2** — Generate `stats.csv` (`date,wordCount` rows); add to zip
  - [ ] **5.1.3** — Trigger browser download of `writing-habit-export.zip`
- [ ] **5.2** — Create `src/pages/SettingsPage.jsx` — back nav; sections:
  - [ ] **5.2.1** — Dark mode selector (System / Light / Dark)
  - [ ] **5.2.2** — Daily goal number input (saves on blur)
  - [ ] **5.2.3** — Sound toggle
  - [ ] **5.2.4** — Export button (calls `exportData`)
- [ ] **5.3** - Create src/pages/OnboardingPage.jsx (single screen, first launch only):
  - [ ] **5.3.1** - Daily goal input (default 200), dark mode selector, and "Start Writing" CTA
  - [ ] **5.3.2** - On submit: save goal/theme, set onboardingComplete: true, and navigate to most recent note (or create one)

---

## 6. PWA & Polish

- [ ] **6.1** — Finalize `vite.config.js` PWA config — complete manifest, Workbox strategies (`CacheFirst` for assets, `NetworkFirst` for runtime)
- [ ] **6.2** — Generate and add app icons to `public/icons/` — 192×192 and 512×512 PNG
- [ ] **6.3** — Mobile layout pass:
  - [ ] **6.3.1** — Editor: use `dvh` units + `env(safe-area-inset-*)` to prevent keyboard overlap
  - [ ] **6.3.2** — Sidebar: full-width on narrow screens
  - [ ] **6.3.3** — Heatmap: horizontally scrollable; stats cards: 2-col grid on mobile
- [ ] **6.4** — Accessibility pass:
  - [ ] **6.4.1** — All interactive elements have `aria-label`
  - [ ] **6.4.2** — Sidebar manages focus on open/close
  - [ ] **6.4.3** — Color contrast meets WCAG AA
- [ ] **6.5** — Final QA:
  - [ ] **6.5.1** — PWA installs on Chrome + Safari
  - [ ] **6.5.2** — All features work with DevTools network set to Offline
  - [ ] **6.5.3** — `npm run build && npm run preview` has no console errors
  - [ ] **6.5.4** — Mobile layout correct at 390px width
  - [ ] **6.5.5** — Dark and light mode both render correctly

---

*40 top-level tasks across 7 phases*
