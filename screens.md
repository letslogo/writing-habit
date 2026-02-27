# Writing Habit App — Key Screens

## Priority Order
1. Writing Editor *(core UX)*
2. Sidebar Drawer *(navigation)*
3. Stats Screen *(key differentiator)*
4. Settings Screen
5. First-Launch Onboarding
6. Empty State
7. Goal-Hit Celebration

---

## 1. Writing Editor (Home Screen)
The primary screen — users land here immediately on launch.

| Element | Notes |
|---|---|
| Note title | Large editable heading (Apple Notes style) |
| Body editor | Full-screen TipTap Markdown editor |
| Word count | Subtle, non-intrusive (e.g., bottom corner) |
| Daily goal indicator | Subtle progress bar or ring |
| Sidebar toggle | Minimal icon to open the drawer |
| Goal-hit animation | Overlay when daily goal is reached |

---

## 2. Sidebar Drawer
Full overlay drawer that slides over the editor.

| Element | Notes |
|---|---|
| Notes list | Sorted by last edited; title or first line of body |
| New Note button | Prominent action at top |
| Stats link | Nav item |
| Settings link | Nav item |
| Close affordance | Tap outside dismisses |

---

## 3. Stats Screen
The heatmap is the hero.

| Element | Notes |
|---|---|
| Productivity heatmap | GitHub-style 52-week grid; intensity = words written |
| Current week highlight | Visual distinction for the current column |
| Current streak | e.g., 🔥 12-day streak |
| Longest streak | Historical best |
| Total words written | Lifetime cumulative |
| Total days written | Distinct days with any writing |

---

## 4. Settings Screen
Simple, scrollable settings panel.

| Element | Notes |
|---|---|
| Daily goal input | Number input or stepper (default: 200 words) |
| Dark mode selector | System / Light / Dark |
| Goal-hit sound toggle | On / Off |
| Export data button | Downloads `.zip` of `.md` files + `stats.csv` |

---

## 5. First-Launch Onboarding
One-time prompt on first launch only — single screen, no carousel.

| Element | Notes |
|---|---|
| App name / tagline | e.g., *"Your daily writing habit starts here."* |
| Daily goal input | Pre-filled default (200); user can adjust |
| Dark mode preference | System / Light / Dark |
| Start Writing CTA | Drops directly into the editor |

> **Design principle:** No multi-page tours, no tooltips, no sign-up. Trust the user.

---

## 6. Empty State
Shown when no notes exist or a blank note is opened.

| Element | Notes |
|---|---|
| Placeholder text | Gentle prompt, e.g., *"Start writing..."* |
| Minimal UI | Just the cursor and prompt — nothing else |

---

## 7. Goal-Hit Celebration
Transient overlay shown when the daily word goal is reached.

| Element | Notes |
|---|---|
| Animation | Confetti, pulse, or similar satisfying effect |
| Message | e.g., *"You hit your goal! 🎉 200 words today."* |
| Auto-dismiss | Fades out automatically — no button needed |

---

## User Flows

### Flow 1 — First-Time Launch
```mermaid
flowchart LR
    A([App Opened]) --> B{First launch?}
    B -- Yes --> C[Onboarding]
    C --> D[Writing Editor]
    B -- No --> D
```

### Flow 2 — Daily Writing
```mermaid
flowchart LR
    A([App Opened]) --> B[Writing Editor]
    B --> C{Goal hit?}
    C -- Yes --> D[Goal-Hit Celebration]
    D --> B
    C -- No --> B
```

### Flow 3 — Note Management
```mermaid
flowchart LR
    A[Writing Editor] --> B[Sidebar Drawer]
    B --> C{Action}
    C -- New note --> D[Empty State]
    D --> A
    C -- Select note --> A
    C -- Dismiss --> A
```

### Flow 4 — Stats
```mermaid
flowchart LR
    A[Writing Editor] --> B[Sidebar Drawer]
    B --> C[Stats Screen]
    C --> B
    B --> A
```

### Flow 5 — Settings
```mermaid
flowchart LR
    A[Writing Editor] --> B[Sidebar Drawer]
    B --> C[Settings Screen]
    C --> D{Action}
    D -- Adjust goal/theme/sound --> C
    D -- Export data --> E([ZIP Download])
    D -- Back --> B
    B --> A
```

> **Key observation:** The **Sidebar Drawer** is the central hub for all navigation — every flow passes through it except First-Time Launch and the Daily Writing loop.
