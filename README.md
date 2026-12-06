# SOULPRINT
### An Interactive Personality Discovery Website
#### *"Discover the little things that make you, you."*

---

**Course** Natural Science and Artificial Intelligence · 自然科學與人工智慧
**Institution** Chung Yuan Christian University · 中原大學 商業設計學系
**Group** A-8 (Group 8)
**Members**

| Student ID | Name | English Name | Role |
|------------|------|--------------|------|
| 11533175 | 陳菲菲 | Chen Fei Fei | UI/UX Design, Illustration & Visual Direction |
| 11533178 | 郭蓮嘉 | Guo Lian Jia | Concept Planning, Frontend Architecture & Scoring Engine |

**Repository** https://github.com/chiayyeee/soulprint-group-8
**Live Site** *(to be added after Vercel deployment)*
**Final Presentation** December 30, 2026

---

## What is SOULPRINT?

SOULPRINT is a playful, editorial-style interactive personality quiz website. Users answer **seven everyday scenario-based questions** and receive one of **six unique personality archetypes** based on their answers.

This is an **entertainment experience**, not a clinical or psychological assessment. The design is inspired by the aesthetic of independent creative magazines, scrapbook layouts, and collage typography — the site should feel like a creative design studio made an interactive personality zine.

---

## Six Personality Archetypes

| # | Archetype | 中文 | Headline |
|---|-----------|------|---------|
| 1 | **The Daydreamer** | 白日夢想家 | Imaginative, curious, and full of ideas. |
| 2 | **The Observer** | 細膩微光者 | Thoughtful, attentive, and detail-oriented. |
| 3 | **The Collector** | 記憶收藏家 | Sentimental, nostalgic, and appreciative of little things. |
| 4 | **The Explorer** | 曠野探索者 | Adventurous, spontaneous, and curious about the world. |
| 5 | **The Creator** | 靈感造物者 | Expressive, imaginative, and enjoys making things. |
| 6 | **The Dream Chaser** | 逐光築夢者 | Ambitious, determined, and future-oriented. |

Each archetype includes:
- A unique SVG illustration / sticker
- A short description and tagline
- 4 defining characteristics
- 3 strengths and 3 charming quirks
- A matching color palette (4 swatches)
- Compatible archetypes (kindred spirits)

---

## Project Structure

```
SOULPRINT/
├── index.html                    # App shell — single HTML file, loads JS module
├── css/
│   └── styles.css                # Complete design system (745 lines)
├── js/
│   ├── app.js                    # SPA router + all 5 views + event handlers (729 lines)
│   ├── data.js                   # All content: 6 archetypes, 7 questions, team info
│   ├── quiz-engine.js            # Scoring algorithm and tie-breaking logic
│   └── storage.js                # localStorage / sessionStorage manager
├── serve.ps1                     # Zero-dependency local HTTP server (PowerShell)
├── start-soulprint.bat           # Windows double-click launcher
├── AI_Usage_Documentation/       # AI development process evidence
│   ├── Screenshot (558).png      # Antigravity — initial project brief submitted
│   ├── Screenshot (559).png      # Antigravity — AI handling server errors, pivoting
│   ├── Screenshot (560).png      # Cursor + terminal — Git init and first push to GitHub
│   └── AI_Usage_Log.md           # Written captions and descriptions for each screenshot
└── README.md                     # This file
```

**Technology stack:** Vanilla HTML5, CSS3, JavaScript ES Modules.
No build step, no npm, no frameworks, no dependencies.

---

## How to Run Locally

> ⚠️ **Opening `index.html` directly in the browser will not work.**
> ES Modules require an HTTP server origin (`http://`). Use one of the methods below.

### Method 1 — Double-click (Windows, recommended)

1. Double-click **`start-soulprint.bat`** in the SOULPRINT folder.
2. A terminal window opens. Your browser navigates to `http://127.0.0.1:5173/`.
3. Keep the terminal open while browsing. Press `Ctrl+C` to stop.

### Method 2 — PowerShell manually

```powershell
cd D:\chi\coolyeah\SOULPRINT
powershell -ExecutionPolicy Bypass -File serve.ps1
```

Then open `http://127.0.0.1:5173/` in your browser.

### Method 3 — VS Code Live Server

Install the **Live Server** extension in VS Code, right-click `index.html`, and select *Open with Live Server*.

---

## Pages & Navigation

The site is a **single-page application** (SPA) using URL hash routing. No page reloads occur when navigating.

| Page | URL Hash | Description |
|------|----------|-------------|
| **Home** | `#/` | Hero section, how-it-works steps, preview of all 6 archetypes |
| **Quiz** | `#/quiz` | 7 questions displayed one at a time, with progress dots and navigation |
| **Result** | `#/result` | Personality reveal, full description, score breakdown, share button |
| **Explore** | `#/explore` | Grid of all six archetype cards |
| **Detail** | `#/explore/:id` | Full portrait page for a single archetype |

---

## Quiz Logic & Scoring System

Each of the 7 questions has 4 answer choices (A, B, C, D). Every option carries **weighted points** toward one or two of the six archetypes:

```js
// Example — Question 1, Option A
scores: { daydreamer: 3, creator: 1 }
```

**After all 7 answers are submitted:**

1. Points for each archetype are totalled.
2. The archetype with the **highest total score** is your result.
3. **Tie-breaking** (fully deterministic):
   - Step 1: Higher total score wins.
   - Step 2: If tied, the archetype chosen more frequently across individual questions wins.
   - Step 3: If still tied, alphabetical order (consistent, reproducible).
4. Your result is saved to `localStorage` and persists until you retake the quiz.
5. In-progress answers are saved to `sessionStorage` — a mid-quiz page refresh restores your position.

### Testing All Six Outcomes

Enter these exact answers to guarantee each archetype result:

| Target Result | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 |
|---------------|----|----|----|----|----|----|-----|
| Daydreamer | A | B | A | A | A | C | A |
| Observer | B | D | A | B | A | A | B |
| Collector | B | A | B | C | A | B | C |
| Explorer | C | C | C | D | C | C | D |
| Creator | D | B | C | A | B | B | A |
| Dream Chaser | D | D | D | D | D | D | D |

These presets are also defined in `js/quiz-engine.js` under `QuizEngine.getPresetAnswers(archetypeId)`.

---

## Keyboard Navigation

| Key | Action |
|-----|--------|
| `1` `2` `3` `4` | Select answer A / B / C / D |
| `→` Arrow Right | Move to next question |
| `←` Arrow Left | Move to previous question |

---

## Design System

### Fonts (Google Fonts)

| Font | Weight | Usage |
|------|--------|-------|
| **Fraunces** | 560, 700 | All headings (serif, editorial) |
| **Outfit** | 400–800 | Body text, navigation, buttons |
| **Noto Sans TC** | 400, 500, 700 | Chinese character fallback |
| **Caveat** | 600, 700 | Handwritten accents (quiz scribble hints) |

### Core Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| Cobalt | `#2346d6` | Primary brand, navigation active, links |
| Orange | `#f26b21` | Warm accent, hover states, alert borders |
| Butter | `#ffe56a` | Highlights, selections, ticker background |
| Coral | `#ff6b8a` | Secondary accent, PRINT wordmark |
| Cream | `#fff6ec` | Page background |
| Ink | `#1c1730` | All text, borders, box shadows |

### Design Language
- **Neo-brutalist borders:** 2–3px solid `#1c1730` on all cards and buttons
- **Offset box shadows:** `6px 6px 0 var(--ink)` or colored shadow
- **Tape details:** Yellow/pink masking-tape decorative strips on cards
- **Tilted elements:** Polaroid cards and soul cards use `rotate()` transforms
- **Animated marquee:** Scrolling ticker listing all archetypes
- **Bilingual:** All content is in English + 繁體中文 side by side

---

## Git Workflow

```bash
# Clone the repository
git clone https://github.com/chiayyeee/soulprint-group-8.git
cd soulprint-group-8

# Check current status
git status
git log --oneline

# Stage, commit, and push new work
git add .
git commit -m "描述: description of change"
git push origin main
```

---

## Deployment (Vercel)

The site is configured as a **static site** with no build step.

**Steps to deploy:**
1. Log in to [vercel.com](https://vercel.com)
2. Click **Add New → Project**
3. Import `chiayyeee/soulprint-group-8` from GitHub
4. Set: Framework = **Other**, Build Command = *(leave blank)*, Output Directory = `.` (dot)
5. Click **Deploy**
6. Every future `git push origin main` auto-deploys

---

## AI Development Process

This project was developed with AI assistance across two tools:

| Phase | Tool | What AI helped with |
|-------|------|---------------------|
| Initial concept & data | **Cursor (Grok 4.7)** | Six archetype definitions, scoring weight design, question writing |
| Architecture & code | **Cursor (Grok 4.7)** | SPA router, quiz engine, localStorage system |
| Git setup & deployment | **Cursor + terminal** | `git init`, author config, first commit, remote push to GitHub |
| Documentation & continuation | **Antigravity (Claude Sonnet)** | README, AI documentation, project audit, submission prep |

Screenshots and evidence are in the `AI_Usage_Documentation/` folder.

---

## Submission Checklist

- [x] Functional personality quiz (7 questions, 4 options each)
- [x] Six personality archetypes with full descriptions, traits, strengths, quirks
- [x] Scoring engine with deterministic tie-breaking
- [x] Result page with score breakdown and share/copy button
- [x] Retake quiz functionality
- [x] Explore all six archetypes page
- [x] Individual archetype detail pages with previous/next navigation
- [x] Responsive layout (desktop + mobile + tablet)
- [x] Keyboard navigation support (1–4, Arrow keys)
- [x] In-progress quiz save / restore (sessionStorage)
- [x] Result persistence across sessions (localStorage)
- [x] Bilingual content (English + 繁體中文)
- [x] Git repository with commit history on GitHub
- [x] AI development process documented with screenshots
- [ ] Vercel deployment live URL
- [ ] Submit URL to university project guide portal
- [ ] Final presentation slides (due Dec 30, 2026)

---

*SOULPRINT · Group A-8 · 中原大學商業設計學系 · 2026*
