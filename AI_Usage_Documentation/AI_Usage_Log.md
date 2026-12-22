# AI Usage Log — SOULPRINT

**Group A-8 (Group 8) · 中原大學商業設計學系**  
**Course:** Natural Science and Artificial Intelligence · 自然科學與人工智慧  
**Members:** 11533175 陳菲菲 · 11533178 郭蓮嘉  
**Repository:** https://github.com/chiayyeee/soulprint-group-8  
**Live Website:** https://soulprint-group-8.vercel.app  
**Last Updated:** 2026-12-09

---

## Purpose

This log documents the AI-assisted development, troubleshooting, deployment, and verification of **SOULPRINT**, based strictly on the screenshots and records stored in `AI_Usage_Documentation/`. The students made all creative, conceptual, and design decisions; AI tools were used for planning guidance, code generation, debugging, testing, and documentation.

---

## Verified AI Tools & Models

| Tool | Verified Model (from screenshots) | Primary Role |
|---|---|---|
| **ChatGPT** | *Model not shown in screenshots* | Project planning, concept ideation, troubleshooting, Git/Vercel guidance, improvement & Project Guide planning |
| **Cursor** | **Grok 4.7** | Code continuation, initial website build, and local terminal Git setup/push |
| **Google Antigravity** | **Gemini 4 Hydrogen Medium** *(and earlier session noted as Gemini 3.8 Flash High in ChatGPT screenshot)* | Project audit, character portrait gallery implementation, browser QA testing, GitHub commit/push, and Project Guide updates |

**Verified AI Conversation Record:**
- ChatGPT Conversation: https://chatgpt.com/share/6b197048-6dfc-83ec-88d6-2c8536bc333a

---

## 1. ChatGPT (`CHATGPT/`)

Evidence: 12 screenshots (`01_Project_Instructions.png`–`08_Project_Guide_Update.png`, `Screenshot (639).png`, `Screenshot (642).png`, `Screenshot (644).png`, `Screenshot (645).png`) and shared conversation `https://chatgpt.com/share/6b197048-6dfc-83ec-88d6-2c8536bc333a`.

- **Project Planning & Instructions (`01_Project_Instructions.png`):** Parsed the course final project brief (Group A / Group 8, presentation date 2026/12/30, bilingual Chinese/English PDFs) and broke down the workflow into actionable steps.
- **Concept Development (`02_Project_Concept.png`):** Guided the student from a general personality-test idea toward an interactive editorial personality-discovery website featuring fictional archetypes, playful illustrations, and shareable results.
- **Existing Code Inspection & Agent Switching (`03_Existing_Code_Inspection.png`, `Screenshot (639).png`):** After early Antigravity sessions hit server traffic errors (`Gemini 3.8 Flash High`), ChatGPT inspected the existing files (`data.js` 468 lines, `quiz-engine.js` 166 lines, `storage.js` 109 lines) and advised switching to Cursor without deleting existing work.
- **Development Prompt & Workflow (`04_Development_Prompt.png`):** Structured the Cursor prompt covering the 6 archetypes, 7-question quiz, scoring, results, explore page, retake flow, responsive layout, and scrapbook editorial palette.
- **Git & GitHub Troubleshooting (`05_Git_Setup.png`, `Screenshot (642).png`):** Guided Git installation check (`git version 2.56.1.windows.1`), repository initialization (`git init`), remote verification (`chiayyeee/soulprint-group-8.git`), and confirming files were pushed before Vercel deployment.
- **Vercel Deployment Guidance (`06_Vercel_Deployment.png`):** Verified Vercel import settings (`chiayyeee/soulprint-group-8`, Project Name `soulprint-group-8`, Root Directory `./`, Preset `Other`).
- **Documentation & Mobile Testing Guidance (`Screenshot (644).png`, `Screenshot (645).png`):** Clarified the roles of `README.md` vs. `AI_Usage_Documentation/`, and guided Chrome DevTools mobile responsive testing (`Ctrl + Shift + M`).
- **Improvement & Project Guide Planning (`07_Three_Improvements.png`, `08_Project_Guide_Update.png`):** Planned the order of the three implemented improvements (logo refinement, fictional character references, compatibility system) before updating Revision 1 of the Project Guide with verified evidence.

---

## 2. Cursor (`CURSOR/`)

Evidence: 6 screenshots (`01_Initial_Project_Prompt.png`, `02_Git_Identity_Error.png`, `03_First_Commit.png`, `04_GitHub_Push.png`, `Screenshot (542).png`, `Screenshot (548).png`).

- **AI-Assisted Coding (`01_Initial_Project_Prompt.png`):** Cursor (model **Grok 4.7**, signed in as `Fitriznie Octaviana Tanjaya`) received the full SOULPRINT specification and design direction to inspect existing JS modules and complete the missing views (`index.html`, `css/styles.css`, `js/app.js`, `serve.ps1`, `start-soulprint.bat`).
- **Git Setup & Repository Management (`02_Git_Identity_Error.png`, `03_First_Commit.png`, `04_GitHub_Push.png`, `Screenshot (542).png`, `Screenshot (548).png`):** In Cursor's integrated PowerShell terminal, the student manually executed the initial Git workflow:
  - `git init`, `git branch -M main`, `git add .` (8 files staged)
  - Resolved `Author identity unknown` by configuring `user.name "Fitriznie Octaviana Tanjaya"` and `user.email "stvichia@gmail.com"`
  - Created root commit `2a93674` (`Initial SOULPRINT website`, 8 files, 2,327 insertions)
  - Added remote `origin` (`https://github.com/chiayyeee/soulprint-group-8.git`) and pushed `main -> main` (`28.10 KiB`).

---

## 3. Google Antigravity (`ANTIGRAVITY/`)

Evidence: 4 screenshots (`01_Project_Audit.png`, `02_Development_Prompt.png`, `03_GitHub_Commit.png`, `04_Deployment_Guide.png`).

- **Project Audit & Deployment Checklist (`01_Project_Audit.png`, `04_Deployment_Guide.png`):** Using **Gemini 4 Hydrogen Medium**, Antigravity audited the SOULPRINT file structure (`index.html`, `css/styles.css`, `js/app.js`, `js/data.js`, `js/quiz-engine.js`, `js/storage.js`, `serve.ps1`, `start-soulprint.bat`, `README.md`, `AI_Usage_Documentation/`) and provided step-by-step Vercel deployment and 6-archetype quiz testing instructions.
- **Character Portrait Gallery Implementation & QA (`02_Development_Prompt.png`):** Updated `js/data.js` to map all 12 local `.jpg` character portraits (`assets/characters/*.jpg`) to the 6 archetypes while retaining `.svg` backups, restyled `css/styles.css` into a responsive 3:4 scrapbook portrait gallery, and verified all 6 archetype pages, 12 portraits, desktop (`1280×800`) and mobile (`390×844`) layouts, and quiz/retake flow on a local preview server.
- **GitHub Update (`03_GitHub_Commit.png`):** Staged, committed, and pushed commit `b32452c` (`Update character gallery with JPG portraits, scrapbook layout, and documentation`, 42 files changed) to `origin/main` under `Fitriznie Octaviana Tanjaya <stvichia@gmail.com>`.

---

## 4. Other Tools: Vercel & Browser Verification (`VERCEL.png`, `WEBSITE/`)

Evidence: `VERCEL.png` and 4 browser screenshots in `WEBSITE/` (`Screenshot (563).png`, `Screenshot (564).png`, `Screenshot (566).png`, `Screenshot (572).png`).

- **Vercel Deployment (`VERCEL.png`):** Shows *"Deployed to Production"* under `chiayyeee's projects` (deployed in 3 seconds) with the SOULPRINT preview card.
- **Live Website Verification (`WEBSITE/`):**
  - `Screenshot (563).png`: Live Home page (`soulprint-group-8.vercel.app/#/`) showing the Group A-8 header, hero, marquee ticker, 3-step guide, archetype cards, and `"Last result: The Collector"` persisted in `localStorage`.
  - `Screenshot (564).png`: Live Result page (`soulprint-group-8.vercel.app/#/result`) showing *The Collector* (`9 pts · 32%`), full score breakdown, and *Closest Companion: The Explorer*.
  - `Screenshot (566).png`: Live Explore page (`soulprint-group-8.vercel.app/#/explore`) showing all six archetype cards.
  - `Screenshot (572).png`: Live Home page in Chrome DevTools responsive mode (`400 × 1105` mobile viewport) confirming clean single-column mobile layout.
