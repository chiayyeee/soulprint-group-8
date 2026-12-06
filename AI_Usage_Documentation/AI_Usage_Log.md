# AI Usage Log — SOULPRINT
**Group A-8 (Group 8) · 中原大學商業設計學系**
**Course: Natural Science and Artificial Intelligence · 自然科學與人工智慧**
**Members: 11533175 陳菲菲 · 11533178 郭蓮嘉**
**Last updated: 2026-11-24**

---

## Purpose of This Document

This log documents how AI tools were used throughout the development of SOULPRINT. Every entry is based on actual screenshots stored in this folder. No AI conversations or activities have been invented or fabricated. The student made all creative and conceptual decisions; AI tools were used as a coding and documentation assistant.

---

## AI Tools Used

| Tool | Model | Used For |
|------|-------|---------|
| **Google Antigravity** | Claude Sonnet (thinking) | Project planning, initial code generation, documentation |
| **Cursor** | Grok 4.7 | Code viewing, continuation, Git operations |

---

## Screenshot Index

| Filename | Tool | Stage | Date |
|----------|------|-------|------|
| Screenshot (558).png | Google Antigravity | Project brief submitted to AI | 2026-11-24 ~18:46 |
| Screenshot (559).png | Google Antigravity | AI error handling, pivot to build | 2026-11-24 ~18:50 |
| Screenshot (560).png | Cursor + Terminal | Git init, commit, push to GitHub | 2026-11-24 ~20:13 |
| Screenshot (563).png | Browser | Live site — Home page on Vercel | 2026-11-24 ~21:11 |
| Screenshot (564).png | Browser | Live site — Result page (The Collector) | 2026-11-24 ~21:11 |
| Screenshot (565).png | Browser | GitHub repository page (1 commit) | 2026-11-24 ~21:12 |
| Screenshot (566).png | Browser | Live site — Explore archetypes page | 2026-11-24 ~21:13 |
| Screenshot (568).png | Cursor | Code editor — `app.js` open (SPA + SVG stickers) | 2026-11-24 ~21:15 |
| Screenshot (569).png | Cursor | Code editor — `data.js` open (archetype data) | 2026-11-24 ~21:15 |
| Screenshot (570).png | Cursor | Code editor — `quiz-engine.js` (scoring algorithm) | 2026-11-24 ~21:16 |
| Screenshot (571).png | Cursor | Code editor — `storage.js` (localStorage handler) | 2026-11-24 ~21:16 |
| Screenshot 2026-11-24 211641.png | Browser | Vercel — "Deployed to Production" confirmation | 2026-11-24 21:16 |
| Screenshot (572).png | Browser + DevTools | Live site — mobile responsive view with DevTools | 2026-11-24 ~21:18 |

---

## Detailed Descriptions

---

### Screenshot (558).png
**Tool:** Google Antigravity (Claude Sonnet)
**Stage:** Project planning — submitting the full project brief

**What is shown:**
The Antigravity IDE with the SOULPRINT project workspace open. The left sidebar shows the SOULPRINT project with two conversation sessions. The main chat panel shows the student submitting the **complete project specification** to the AI — including the project concept, six personality archetypes, website pages, quiz logic, visual design direction, and functional requirements. The AI begins by attempting to access the university project guide URL via a browser subagent, which encounters a server capacity error (503: `No capacity available for model gemini-3.8-flash-tiered`), and responds with three structured options for how to proceed.

**What AI was used for:**
- Receiving and parsing the full project specification
- Attempting to read the university project guide URL automatically
- Identifying the error and presenting the student with recovery options

---

### Screenshot (559).png
**Tool:** Google Antigravity (Claude Sonnet)
**Stage:** Project planning — second attempt and pivot

**What is shown:**
A continuation of the same Antigravity conversation. The student asked the AI to retry accessing the project guide with the current model (inherit). A second failure is shown — high server traffic, Error ID: `5b58bc1f-83f3-4018-a131-ab19a41c51a7-30-2010`. The student then provides the final confirmed project brief directly in the chat, including group name (A-8), member IDs (11533175 陳菲菲, 11533178 郭蓮嘉), project topic, and development priorities. The AI acknowledges and begins building.

**What AI was used for:**
- Attempting alternative approaches when the first method failed
- Receiving the student's final direct project brief
- Beginning the SOULPRINT website construction from that brief

---

### Screenshot (560).png
**Tool:** Cursor (Grok 4.7) + Windows PowerShell terminal
**Stage:** Git setup — first commit and push to GitHub

**What is shown:**
A split-screen: Cursor IDE on the left showing the SOULPRINT project structure with the student's introductory message to Grok 4.7 (mentioning the previously AI-generated files `js/data.js`, `js/quiz-engine.js`, `js/storage.js` and asking Cursor to continue). The PowerShell terminal on the right shows the **complete Git initialization and first push** sequence:

- `git status` → "not a git repository"
- `git init` → initialized
- `git branch -M main`
- `git status` → all project files shown as untracked
- `git add .` → all files staged (with CRLF warnings)
- `git commit -m "Initial SOULPRINT website"` → author identity error
- `git config --global user.email "stvichia@gmail.com"` → identity set
- Successful commit: `[main (root-commit) 2a93674] Initial SOULPRINT website — 8 files, 2327 insertions`
- `git remote add origin https://github.com/chiayyeee/soulprint-group-8.git`
- `git push -u origin main` → first successful push (28.10 KiB, 7.02 MiB/s)

**What AI was used for:**
- Cursor's Grok 4.7 was used to continue working on the project code
- The terminal side is not AI — it shows the **student** performing Git operations manually

---

### Screenshot (563).png
**Tool:** Browser (Chrome)
**Stage:** Live website — Home page on Vercel production

**What is shown:**
Chrome browser at `soulprint-group-8.vercel.app/#/` — the SOULPRINT **Home page** running live on Vercel. Visible elements include:
- The SOULPRINT logo and navigation bar (Home / Quiz / Archetypes / Result)
- "GROUP A-8 (GROUP 8) · PERSONALITY ZINE · 性格小誌" eyebrow label
- The SOULPRINT hero heading in cobalt blue and coral pink
- Tagline: *"Discover the little things that make you, you."*
- Two CTA buttons: "Begin the quiz 開始測驗" and "Explore personalities 探索六種原型"
- "Last result: The Collector" saved from a previous session (shows localStorage is working)
- The animated marquee ticker with all six archetypes scrolling
- The "How a soulprint is made · 怎麼玩" steps section
- The "Six ways of noticing · 六種原型" grid with the first three archetype cards visible

**What this demonstrates:**
The completed, deployed website functioning correctly on Vercel with real content and persistent result storage.

---

### Screenshot (564).png
**Tool:** Browser (Chrome)
**Stage:** Live website — Result page showing a real personality result

**What is shown:**
Chrome browser at `soulprint-group-8.vercel.app/#/result` — the **Result page** after a completed quiz session. Visible elements include:
- "YOUR SOULPRINT · 你的性格原型" header
- **The Collector** (記憶收藏家) revealed as the result
- Tagline: *"Treasuring fragments of time, warm tea, and sacred memories."*
- Headline: "Sentimental, nostalgic, and appreciative of little things."
- Description paragraph shown in full
- "Scored on this device from 7 answers · 11月24日 下午08:36"
- **"Your mix · 分數組成"** score breakdown with coloured horizontal bars:
  - The Collector: **9 pts · 32%** (highlighted in butter yellow, top result)
  - The Explorer: 7 pts · 25%
  - The Daydreamer: 5 pts · 18%
  - The Observer: 4 pts · 14%
  - The Dream Chaser: 2 pts · 7%
  - The Creator: 1 pts · 4%
- "CLOSEST COMPANION · 另一面" section showing The Explorer as secondary archetype

**What this demonstrates:**
The quiz scoring system working correctly — all 6 archetypes scored, percentages calculated, primary result identified, secondary companion shown.

---

### Screenshot (565).png
**Tool:** Browser (Chrome)
**Stage:** GitHub repository — after first push

**What is shown:**
GitHub.com at `github.com/chiayyeee/soulprint-group-8` — the public repository page. Visible:
- Repository name: `chiayyeee / soulprint-group-8` (Public)
- Commit: "chiayyeee Initial SOULPRINT website" — hash `2a93674` — "1 hour ago" — "1 Commit"
- File tree: `css/`, `js/`, `index.html`, `serve.ps1`, `start-soulprint.bat`
- "Add a README" prompt (README not yet pushed at this point)
- About section: "An interactive personality discovery website created by Group A-8 for the Natural Science and Artificial Intelligence final project."
- 1 contributor: `chiayyeee`
- Language breakdown: **JavaScript 75.3% · CSS 18.9% · PowerShell 3.8% · HTML 1.8% · Batchfile 0.2%**

**What this demonstrates:**
The project's GitHub presence immediately after the first push, showing commit history and language breakdown.

---

### Screenshot (566).png
**Tool:** Browser (Chrome)
**Stage:** Live website — Explore archetypes page

**What is shown:**
Chrome browser at `soulprint-group-8.vercel.app/#/explore` — the **Explore (Archetypes) page**. Visible elements:
- "FIELD GUIDE · 原型圖鑑" section label
- Heading: "Six personalities, one scrapbook."
- Tagline: *"Every result is a way of paying attention."*
- Bilingual description in Chinese below
- "Find mine · 開始測驗" CTA button
- The animated marquee ticker
- Full 2×3 archetype card grid:
  - No. 01 The Daydreamer · 白日夢想家
  - No. 02 The Observer · 細膩微光者
  - No. 03 The Collector · 記憶收藏家
  - No. 04 The Explorer · 曠野探索者
  - No. 05 The Creator · 靈感造物者
  - No. 06 The Dream Chaser · 逐光築夢者
- Each card shows the SVG archetype illustration, number, name, Chinese subtitle, and one-line headline
- Status bar: hovering over The Daydreamer card link

**What this demonstrates:**
All six personality archetypes rendered correctly on the Explore page as clickable cards.

---

### Screenshot (568).png
**Tool:** Cursor (Grok 4.7)
**Stage:** Code development — `app.js` open in editor

**What is shown:**
Cursor IDE with `app.js` open (highlighted in the left sidebar). The editor shows the **beginning of `app.js`**, including:
- File header comment: "SOULPRINT — pages, quiz flow, and results. Reuses js/data.js, js/quiz-engine.js, and js/storage.js. Group A-8 | 11533175 陳菲菲 & 11533178 郭蓮嘉"
- ES module imports from `./data.js`, `./quiz-engine.js`, `./storage.js`
- The `state` object definition
- The `STICKERS` object — inline SVG definitions for all six archetype illustrations (daydreamer, observer, collector, explorer, creator shown with full SVG path code)
- Cursor's Grok 4.7 agent panel visible on the right
- The file tree shows the full SOULPRINT project including `AI_Usage_Documentation/`, `css/`, `js/`, `index.html`, `README.md` (marked with U for untracked), `serve.ps1`, `start-soulprint.bat`

**What this demonstrates:**
The main application file open in Cursor, showing the AI-assisted code structure and inline SVG illustration system.

---

### Screenshot (569).png
**Tool:** Cursor (Grok 4.7)
**Stage:** Code development — `data.js` open in editor

**What is shown:**
Cursor IDE with `data.js` open (highlighted in the left sidebar). The editor shows the **`INITIAL_ARCHETYPES` data structure**, specifically the first two archetypes:

**The Daydreamer** (lines 7–41):
- id, name, subtitle (白日夢想家), tagline, headline, description, characteristics (4 entries), strengths (3 entries), quirks (3 entries), palette (4 hex colours), accentColor, bgTint, badge, compatibleWith

**The Observer** (lines 43–61 visible):
- id, name, subtitle (細膩微光者), tagline, headline, description beginning

**What this demonstrates:**
The personality archetype data structure as actually stored in `data.js`, confirming AI-generated content for the archetypes.

---

### Screenshot (570).png
**Tool:** Cursor (Grok 4.7)
**Stage:** Code development — `quiz-engine.js` open in editor

**What is shown:**
Cursor IDE with `quiz-engine.js` open (highlighted in the left sidebar). The editor shows the **`QuizEngine` class and `calculateResult()` method**:
- Class constructor storing `questions`, `archetypes`, and `archetypeKeys`
- `calculateResult(userAnswers)` method with JSDoc comments
- Raw score initialization loop (lines 19–22)
- Answer-to-score mapping loop using `Object.entries(opt.scores)` (lines 24–34)
- Total points calculation (line 38)
- Percentage calculation loop (lines 41–44)
- Ranking sort with tie-breaker logic (lines 46–55):
  - Comment: "// Tie-breaker strategy: 1. Higher primary score / 2. Count of questions where user picked... / 3. Deterministic fallback priority"
  - `sortedArchetypes.sort()` with `rawScores[b] - rawScores[a]`
  - `getSelectionFrequency()` tie-breaking call
  - `a.localeCompare(b)` deterministic fallback (line 61)

**What this demonstrates:**
The scoring algorithm open in Cursor, confirming the tie-breaking logic and score calculation are implemented as described.

---

### Screenshot (571).png
**Tool:** Cursor (Grok 4.7)
**Stage:** Code development — `storage.js` open in editor

**What is shown:**
Cursor IDE with `storage.js` open (highlighted in the left sidebar). The editor shows the **`StorageManager` class**:
- Import of `INITIAL_QUESTIONS` and `INITIAL_ARCHETYPES` from `./data.js`
- `STORAGE_KEYS` object: `QUESTIONS: 'soulprint_questions_v1'`, `ARCHETYPES: 'soulprint_archetypes_v1'`, `LATEST_RESULT: 'soulprint_latest_result_v1'`, `HISTORY: 'soulprint_history_v1'`, `THEME_MODE: 'soulprint_theme_v1'`
- `export class StorageManager` with static methods:
  - `getQuestions()` — tries localStorage, falls back to `INITIAL_QUESTIONS`
  - `saveQuestions(questions)` — writes to localStorage
  - `getArchetypes()` — tries localStorage, falls back to `INITIAL_ARCHETYPES`
  - `saveArchetypes(archetypes)` — writes to localStorage
  - `saveLatestResult(result)` — beginning visible (lines 57–61)

**What this demonstrates:**
The localStorage persistence system open in Cursor, showing how quiz results and archetype data are stored and retrieved.

---

### Screenshot 2026-11-24 211641.png
**Tool:** Browser (Chrome)
**Stage:** Deployment — Vercel "Deployed to Production" confirmation

**What is shown:**
The Vercel project deployment success page for `chiayyeee`'s projects. Visible elements:
- Heading: **"Deployed to Production"**
- "You deployed a new project to chiayyeee's projects in **3 seconds.**"
- A preview thumbnail of the SOULPRINT homepage as it appears on the live site (shows the SOULPRINT logo, hero heading, Daydreamer/Collector icons, and the how-it-works section)
- Two buttons: "Visit" (to open the live site) and "Continue to Project"
- Options to "Add Domain" and "Enable Speed Insights"
- Footer: "Make Your Agent a Vercel Expert — Paste this prompt into Claude Code, Codex, or Cursor to set up Vercel."

**What this demonstrates:**
Successful deployment of SOULPRINT to Vercel production in 3 seconds, confirming the site is live at `soulprint-group-8.vercel.app`.

---

### Screenshot (572).png
**Tool:** Browser (Chrome) + Chrome DevTools
**Stage:** Testing — mobile responsive layout verification

**What is shown:**
Chrome browser at `soulprint-group-8.vercel.app/#/` with **Chrome DevTools open** in the right panel, set to **responsive/mobile emulation mode** (400 × 1105 viewport). The left side shows:
- Mobile view of the SOULPRINT homepage at 400px wide
- Navigation bar adapts correctly (all four nav links: Home / Quiz / Archetypes / Result)
- The SOULPRINT hero heading scales to mobile size
- Bilingual tagline and description wrap correctly
- "Begin the quiz" and "Explore personalities" buttons stack properly
- "Last result: The Collector" remembered from previous session
- Polaroid illustration cards visible in the hero column
- "A-8" stamp visible top right of collage
- The marquee ticker showing "The Daydreamer · 白日夢想家" running at the bottom

DevTools right panel shows:
- Elements panel with `<body data-view="home">` selected
- `styles.css:26` body styles including `background-image` radial gradients
- DevTools "AI assistance" tab visible in console panel

**What this demonstrates:**
The website's responsive CSS working correctly at mobile viewport width (400px), confirming the site renders properly on phones.

---

## Summary of What Each AI Tool Contributed

### Google Antigravity (Claude Sonnet)
Used during the **initial planning and architecture phase**:
- Received and interpreted the full project specification
- Generated initial versions of `js/data.js` (all 6 archetypes with full content)
- Generated initial versions of `js/quiz-engine.js` (scoring + tie-breaking)
- Generated initial versions of `js/storage.js` (localStorage system)
- Wrote this `README.md` and `AI_Usage_Log.md`

### Cursor (Grok 4.7)
Used during the **build and integration phase**:
- Reviewed and continued existing AI-generated files
- Generated `js/app.js` (SPA router, all 5 views, event handlers)
- Generated `css/styles.css` (full scrapbook design system)
- Generated `index.html` (single-page app shell)
- Generated `serve.ps1` (zero-dependency local HTTP server)
- Generated `start-soulprint.bat` (Windows launcher)

### Student Actions (not AI)
- Defined the project concept, design direction, and all creative decisions
- Provided all project requirements and specifications
- Set up Git: `git init`, `git config`, `git add`, `git commit`, `git push`
- Connected the GitHub repo to Vercel and triggered deployment
- Tested the site across all pages and verified all 6 personality results
- Captured and organized all documentation screenshots

---

## Honest Statement

All content in this documentation is based on actual development sessions. Screenshots show real AI tool interfaces and real code — nothing has been staged or fabricated. The student directed and reviewed all AI-generated output before it was used in the project.

---

*SOULPRINT · Group A-8 · 中原大學商業設計學系 · 2026-11-24*
