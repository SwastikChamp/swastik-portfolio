# Project handoff: Swastik Soni's S&AI portfolio

Read this whole file first. It is the context an AI coding assistant needs to keep working on this project. The site is a single static file, `index.html`. No build step, no dependencies.

## 1. What this is and why
- A public developer portfolio for the **Newton School of Technology (NST ADYPU) S&AI course**.
- The course marks **content, not design**. It must be public (open in an incognito window) and must link to **every S&AI pull request**.
- The Slack announcement says the portfolio needs "all six sections from the rubric". **The rubric text has not been seen.** The six sections currently used are a guess: About, Pull requests, What I learned, How I work, Reflection, Contact. Ask the owner to paste the rubric and reshape the sections to match it.
- **Deadline: Monday 30 November 2026, 23:59.** No late submissions are considered.
- Work that is not the student's own scores 0, so every claim on the page must be true and explainable by the owner.

## 2. Owner facts (use only these)
| Field | Value |
|---|---|
| Name | Swastik Soni |
| Student ID / URN | e26b07f0623 |
| Institution | Newton School of Technology (NST ADYPU) |
| Level | First-year student |
| GitHub | https://github.com/SwastikChamp |
| Tagline on page | "First-year developer / learning open source / Python, ML basics and testing" |

**Unknown, do not invent:** LinkedIn, Instagram, email, degree/major, video link, a résumé. Ask the owner. Keep wording gender-neutral (use "Swastik", no he/she).

## 3. The S&AI work
Repository: https://github.com/S-AI-Projects/ML-For-Beginners (a fork of microsoft/ML-For-Beginners).
Each task = one small, tested, standard-library Python example in a lesson's `applied-labs/r37-t0xx/` folder, plus a linked section in that lesson's README, plus evidence in `work/R37-T0xx/`. Branch pattern: `student/e26b07f0623/R37-T0xx`. Pull requests go from the fork `SwastikChamp/ML-For-Beginners` into `S-AI-Projects/ML-For-Beginners:main`.

| Task | PR | Lesson folder | Focus |
|---|---|---|---|
| R37-T031 | #61 (opened and verified) | 4-Classification/1-Introduction | Zero-denominator policy for precision and recall. Issue #31 |
| R37-T032 | #62 | 4-Classification/3-Classifiers-2 | Boundary cases for precision and recall. Issue #32 |
| R37-T033 | #63 (verified) | 5-Clustering/2-K-Means | Compare direct code with an expected table (nearest centroid, first-centroid tie rule) |
| R37-T034 | #68 | 6-NLP/5-Hotel-Reviews-2 | Token budget with a state trace and invariants |
| R37-T035 | #112 (verified) | 5-Clustering/1-Visualize | Callable interface with a local mock adapter |
| R37-T036 | #69 | 1-Introduction/4-techniques-of-ML | Baseline then refactor, proven equivalent (risk-scenario rubric checker) |
| R37-T037 | #70 | 4-Classification/1-Introduction | Worked example run as a regression test |
| R37-T038 | #71 | 2-Regression/2-Data | MAE and RMSE, invalid data, recovery |
| R37-T039 | #72 | 6-NLP/1-Introduction-to-NLP | Compare three token budgets |
| R37-T040 | #73 | 1-Introduction/4-techniques-of-ML | Three applied questions with executable checks |

PR URL pattern: `https://github.com/S-AI-Projects/ML-For-Beginners/pull/<number>`. Issue number equals task number for T031 and T032 (confirmed); do not assume it for the others.

**Verify before final submission:** open #63 and #112 and confirm each shows the owner's T033 / T035 branch.

## 4. How the page is built
Single file `index.html` with inline CSS and JS. Only external resource: Google Fonts (Instrument Serif, Space Grotesk, IBM Plex Mono, Pixelify Sans) with system-font fallbacks.

Data lives in JS near the top of the script:
- `PRS` array: `{t: task id, c: category, n: title, pr: number|null}`. A `null` shows "PR link to add".
- `INFO` object keyed by task id: `{f: lesson folder, o: focus}`. Feeds the "Task details" dropdown on each card and the VHS tape deck preview.
- `REPOS` array: public GitHub repositories for `SwastikChamp` (`swastik-portfolio`, `ML-For-Beginners`, `nst_practise`, `Demo`), rendered into `#reposGrid` under `#prs`. Private repos are excluded so every link works in an incognito window.
- Chatbot answers: array `E` inside the "portfolio assistant" IIFE. Each entry has `q` (suggested question), `k` (keywords), `a()` (answer as a string).
- Derived values: `linked` (count of PRs with a number) drives the stats strip, progress bar, loader text and chatbot answer.

Features: CRT monitor shell with scanlines and slow roll bar, VHS segmented boot loader with Skip/Escape, persistent broadcast HUD header (timecode + active section) and footer (IST clock + B&W mode switch), 3D flippable VHS profile sleeve, interactive PR tape deck with arrow-key navigation, category filter on PR cards, scroll progress bar, Konami-code phosphor-green easter egg, rule-based chatbot (no AI service, no network), reveal-on-scroll.

## 5. Design tokens
Bezel `#050505`, screen `#111111`, surface `#171717` / `#1E1E1D`, ink `#ECE9E1` / `#FCF8EF`, muted `rgba(236,233,225,.58)`, broadcast red accent `#FF3131`, borders `rgba(236,233,225,.16)`. Fonts: Instrument Serif (display), Space Grotesk (body), IBM Plex Mono (HUD/labels/code), Pixelify Sans (pixel metadata).

## 6. Rules for any change
- **No fabrication.** Do not add skills, hours, ratings, employers, projects, quotes or contact details the owner has not given. Prefer saying less.
- Claims must match what the work shows. The labs use hand-written data; never claim real model accuracy, performance or hardware.
- The chatbot may only answer from content on the page.
- Keep: respects `prefers-reduced-motion`, visible keyboard focus, `viewport-fit=cover` with safe-area padding, responsive at 360px wide, typographic apostrophes (’) in visible text, straight quotes in code.
- Don't add libraries or a build step unless the owner asks. Must keep working as a static file on Vercel.
- The course marks content, so keep information easy to find and correct before adding effects.

## 7. Open to-do (in priority order)
1. Get the rubric text and align the six sections and wording to it.
2. Verify the PR links #63 and #112, and check all ten links in an incognito window.
3. Make the site public and test the final link in incognito.
4. Add LinkedIn / email / degree only if the owner supplies them.
5. Add a video link only if the rubric asks for it.
6. Fill in the Reflection and Learned text in the owner's own words if they want to change it.

## 8. Publish
```
git init && git add . && git commit -m "Portfolio"
git branch -M main
gh repo create swastik-portfolio --public --source=. --remote=origin --push
```
Then on vercel.com: sign in with GitHub, Add New, Project, import `swastik-portfolio`, Deploy with default settings (Framework Preset: Other, no build command). Later changes: edit `index.html`, `git add`, `git commit`, `git push`; Vercel redeploys.
