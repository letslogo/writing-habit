# Product Requirements Document (PRD)

## Writing Habit App (Browser-Based, Offline-First)

**Version:** MVP v1.2\
**Last Updated:** 2026-03-05

------------------------------------------------------------------------

# 1. Product Overview

## 1.1 Purpose

This product helps users build a sustainable daily writing habit through
a frictionless, minimalist writing environment coupled with a visual
heatmap that reinforces consistency.

The app emphasizes: - Immediate writing - Offline-first reliability -
Minimal UI - Habit reinforcement through stats, not notifications

## 1.2 Target Users

-   People who want to journal daily\
-   Writers drafting blog posts, essays, or stories\
-   Creatives wanting a consistent writing routine\
-   Users who prefer distraction-free interfaces\
-   Users who don't want sign-in or cloud dependence

## 1.3 Product Principles

-   Writing-first: Open app → instantly in a note\
-   Offline-first: Fully functional without internet\
-   Minimalism: Zero unnecessary UI elements\
-   Flexibility: Any note can count toward the daily goal\
-   Momentum-focused: Heatmap is the hero\
-   User-controlled: No reminders

------------------------------------------------------------------------

# 2. Core Experience Summary

Upon opening the app:
- On first launch only: user sees a one-screen onboarding flow to set daily goal and theme preference\
- After onboarding (or on subsequent launches): the most recently opened or edited note loads instantly\
- Writing is immediately enabled\
- Daily word goal progress appears subtly in the writing interface\
- Sidebar provides access to: All notes, create new note, stats (heatmap-focused), and settings

Users can: - Write offline - Organize notes in a flat list - See streak
and word patterns over time - Write in Markdown via TipTap - Experience
subtle goal-hit animations (optional sound)

------------------------------------------------------------------------

# 3. Key Features (MVP)

## 3.1 Notes System

**Requirements:**
- Create new notes\
- Open existing notes\
- Auto-save on typing\
- Markdown support\
- Local storage (IndexedDB)\
- Sorted by last edited date

**Note Titles:**
- Each note has an editable title field displayed as a styled heading at the top (Apple Notes style), separate from the body\
- If the title field is left empty, the notes list displays a truncated version of the first line of the body\
- If both the title and body are empty, the note displays as *"Untitled"*

**Content Storage:**
- Note body content is stored as a raw Markdown string\
- TipTap reads and writes Markdown directly\
- This ensures trivial Markdown export with no serialization step

**Non-Requirements:** - No folders or tags\
- No syncing (future: iCloud / Drive)

------------------------------------------------------------------------

## 3.2 Writing Editor

**Requirements:** - TipTap editor\
- Markdown shortcuts (#, -, \*, \`)\
- Subtle word count display\
- Daily goal progress indicator\
- Mobile-optimized layout\
- Optional sound + animation on goal hit

**Non-Requirements:** - No persistent formatting toolbar\
- No AI writing assistance

------------------------------------------------------------------------

## 3.3 Daily Goal System

**Requirements:**
- Global daily word-based goal\
- Default goal (e.g., 200 words)\
- User-adjustable in settings\
- Words tracked across all notes\
- Goal-hit animation + optional sound

**Word Count Algorithm (Session-Based):**
- A running counter tracks all words typed during today's sessions across all notes\
- Deletions do not reduce the daily count — effort is never penalized\
- The counter resets at midnight (local time)\
- Stored in `DailyStats` as a cumulative total per calendar date

------------------------------------------------------------------------

## 3.4 Stats Screen

**Requirements:**
- Productivity heatmap (primary focus)\
- Current streak\
- Longest streak\
- Total words written\
- Total days written

**Heatmap Specification:**
- Displays a trailing 52-week rolling window (GitHub-style)\
- Current week is highlighted\
- Cell color intensity corresponds to words written that day

**Non-Requirements:** - No advanced analytics\
- No charts beyond heatmap

------------------------------------------------------------------------

## 3.5 Offline-First Architecture

**Requirements:** - IndexedDB for storage\
- Service worker for PWA support\
- Full offline functionality\
- Reliable autosave

------------------------------------------------------------------------

## 3.6 Navigation

**Sidebar includes:**
- Notes list\
- New note\
- Stats\
- Settings

**Behavior:**
- Most recent note loads on open\
- On all screen sizes: sidebar slides in as a full overlay drawer over the editor\
- Tapping/clicking outside the sidebar dismisses it\
- No push layout or split-view

------------------------------------------------------------------------

## 3.7 Settings

-   Dark mode (system / light / dark)\
-   Daily goal value\
-   Toggle goal-hit sound\
-   Data export

**Export Format:**
- Output is a `.zip` file containing:
  - One `.md` file per note, named by title (slugified)\
  - One `stats.csv` file with columns: `date, wordCount`

Future (not MVP): - Sync to iCloud / Drive\
- Import notes

------------------------------------------------------------------------

## 3.8 First-Launch Onboarding

**Requirements:**
- Shown once on first launch only\
- Single screen (no carousel) with:
  - Daily goal input (default 200 words)\
  - Theme preference selector (system / light / dark)\
  - "Start Writing" CTA\
- On completion, persist onboarding completion state in local storage and route directly to editor on future launches

**Non-Requirements:** - No tutorials\
- No tooltips\
- No sign-up/authentication prompt

------------------------------------------------------------------------

# 4. Non-Goals

-   No forced daily entry structure\
-   No reminders or notifications\
-   No authentication system\
-   No AI features\
-   No social or collaboration features

------------------------------------------------------------------------

# 5. Data Models

## Note

-   id (uuid)\
-   title (string)\
-   content (raw markdown string)\
-   createdAt (timestamp)\
-   updatedAt (timestamp)

## DailyStats

-   date (YYYY-MM-DD)\
-   wordCount (number)

## Settings

-   goal (number)\
-   darkMode (system \| light \| dark)\
-   soundEnabled (boolean)

------------------------------------------------------------------------

# 6. Success Metrics

**Primary:**
- Daily active writers\
- Average streak length\
- % hitting daily goal\
- 7-day and 30-day retention

**Secondary:**
- Notes created per user\
- Export usage

> **Note:** Quantitative targets will not be set pre-launch. The MVP phase will focus on establishing real-world baselines from early users before defining success thresholds.

------------------------------------------------------------------------

# 7. Risks & Mitigations

  Risk                               Mitigation
  ---------------------------------- ---------------------------------------
  Local-only storage limits appeal   Sync planned post-MVP
  Over-minimal experience            Strong usability testing
  Heatmap inaccuracies               Unit test daily calculation logic
  Mobile writing friction            Dedicated mobile writing optimization

------------------------------------------------------------------------

End of PRD
