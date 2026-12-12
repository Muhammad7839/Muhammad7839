# STATUS: GitHub profile (Muhammad7839/Muhammad7839)

The one living state file for this profile. Read it before touching the README, assets, pins, or repo descriptions. Update Part A in place and add a Part B entry at the top after every session.

Last updated: 2026-12-12 · main at `868607e`

---

## PART A: Current state

### 1. Goal

A recruiter-facing GitHub profile at https://github.com/Muhammad7839 that leads with Software Engineer · Full-Stack AI Engineer, shows real shipped work with verified numbers, and carries calm baked-in SVG motion. Every fact matches LinkedIn first, then https://imranabdullah.me.

### 2. Done

All merged into `main` as merge commits (not squash), all on 2026-12-12 UTC, all from branch `redesign/profile-classic-3d`.

| PR | Title | Merge | Head | What changed |
|---|---|---|---|---|
| #1 | GitHub profile redesign | `e2e02f0` | `c89608b` | Full redesign: README plus 14 animated SVGs in `assets/` (15 files) |
| #2 | Profile polish: depth, entrances, Mentored fix | `d6b570e` | `053dc30` | Motion polish (parallax stars, entrances, comet) in 12 SVGs; README "Mentor" to "Mentored" (13 files) |
| #3 | Profile content update from LinkedIn | `489f18f` | `1129fd6` | README only: Help Desk 40+ monthly / 98% SLA, earlier experience, new credentials, LaunchCode and CodePath education, Hult Prize, spoken languages, Event Website Project |
| #4 | StockVision: 100+ views to match LinkedIn | `46894bd` | `dfe6f00` | README only: StockVision "100+ demo users" to "100+ views" |
| #5 | Tech Fellow ended Nov 2026; correct TuneTrail | `2863137` | `7b0e1f8` | README only: Tech Fellow back to Sep – Nov 2026, removed from Now line; TuneTrail line changed (later corrected in #7) |
| #6 | Sharpen profile wording: full-stack lead, outcome-first | `ede4c27` | `8dfc08e` | README only: full-stack About opening, outcome-first BRdata / LFX / SolarShare / Shop Online / FitGPT lines, tagline hyphen |
| #7 | TuneTrail: describe the maze coding game repo | `868607e` | `d5c6c99` | README only, one line: TuneTrail is the kids' maze coding game; "Spotify" no longer on the profile |

Pins (verified live 2026-12-12, 6 pinned, in order): zowe-client-java-sdk, AuraForge, FitGPT, SolarShare, MarketForecastAI, CodeSensei.

Repo descriptions: set by Muhammad in the GitHub UI on 2026-12-12 (exact text in section 13). Pins and descriptions are not set by agents (see section 8).

### 3. In progress / not done

- The STATUS.md PR (#8) is merged into `main` as `88e062a`.
- The SVG generator script that produced `assets/*.svg` lived only in a cloud-session scratchpad and is **not in this repo**. Any future motion change means editing the SVGs directly or rebuilding the generator.
- LinkedIn link has never been machine-verified (LinkedIn returns code 999 to bots).
- Legacy files `Image.png` and `assets/systems-cube.svg` (never referenced by the README) are deleted in the cleanup PR on branch `claude/remove-legacy-files`: open, unmerged, waiting for Muhammad.

### 4. Single exact next step

Muhammad reviews and merges the cleanup PR on branch `claude/remove-legacy-files` that deletes the two legacy files.

### 5. Decisions (do not re-litigate)

- TuneTrail on the profile is the repo `Muhammad7839/TuneTrail`: the kids' maze coding game. The Spotify music app is a separate project and is not on the profile.
- FitGPT stays pinned. Sixth pin is CodeSensei.
- Anvil, Stillwater, and Vestia never appear on the profile.
- Palette is fixed: near-black background, white text, mint `#8cf1d5` used sparingly, blue `#7da7ff`. No gold. No new colors.
- Motion is SMIL inside the SVGs only. Text contrast stays at least 7:1, measured at peak glow.
- Banner wording: Muhammad Imran / Software Engineer · Full-Stack AI Engineer / Shipped 11 production Java methods in Zowe Client Java SDK v7.0.0 / through the Linux Foundation LFX Mentorship. Never "universe".
- Primary site link is https://imranabdullah.me only. No `github.io` links.
- CodePath Tech Fellow dates: Jun – Aug 2025 · Sep – Nov 2026. "Present" appears only on BRdata.
- Now line is BRdata only; Next is Georgia Tech, Spring 2027.
- Never on the profile: GPA, salary, sponsorship, work authorization.
- PRs merge with a merge commit, and only when Muhammad asks.
- Bio wording settled 2026-12-12 (per Muhammad; text not recorded here, see section 9).

### 6. Rejected

- "Welcome to my universe" banner and any "universe" wording.
- Gold accents.
- `github.io` portfolio links.
- "Sep 2026 – Present" for Tech Fellow (LinkedIn briefly showed it; the role ended Nov 2026).
- TuneTrail described as the Spotify music app (wrong repo).
- "100+ demo users" for StockVision (now "100+ views").
- "led my SolarShare team" (record says co-founder, not team lead).
- Present-tense "Mentor 30+ students".

### 7. Constraints

- GitHub README renders no JavaScript and no custom CSS. All motion is baked into animated SVGs referenced by `<img>`.
- Raw SVGs are served with CSP `default-src 'none'; style-src 'unsafe-inline'; sandbox` and `cache-control: max-age=300`, so asset changes can take about 5 minutes to show.
- SMIL in `<img>` was verified animating in Chromium and WebKit.
- From a cloud session: github.com HTML pages return 403 through the proxy, profile pins cannot be set (no REST endpoint, GraphQL blocked), and repo-settings writes (descriptions) are blocked.

### 8. Facts a newcomer would guess wrong

- `MarketForecastAI` is the StockVision project.
- `zowe-client-java-sdk` here is a fork. The merged work is upstream: zowe/zowe-client-java-sdk PRs #514, #531, #560.
- TuneTrail is the maze game, not the music app (see section 5).
- Tech Fellow is finished; it is not a current role.
- Help Desk is "40+ monthly support tickets … 98% SLA", not "100+ tickets".
- FitGPT's 800+ tests are "across the product"; Muhammad owned the backend and built the Android client solo.
- From a cloud session, https://imranabdullah.me showed a `*.github.io` certificate; a real-browser check on 2026-12-12 loaded it cleanly. Treat the sandbox result as an artifact.
- The web-fetch tool caches a URL for 15 minutes. Add a fresh query string (for example `?tab=overview&check=…`) to see the live page after a merge.

### 9. Open questions

| Question | Owner | Default until answered |
|---|---|---|
| Exact settled bio text (settled 2026-12-12) is not recorded in this repo | Muhammad | Leave the bio as it is; add the text here |
| Spoken languages line (English, Urdu, Punjabi, all Native) came from LinkedIn and differs from older notes | Muhammad | Keep the LinkedIn version |
| Does the Spotify music app have a repo that should appear on the profile? | Muhammad | Not on the profile |
| Keep or remove unreferenced `Image.png` and `assets/systems-cube.svg`? | Muhammad | Resolved 2026-12-12: remove. Both deleted in the cleanup PR |

### 10. Working agreements

- Fact sources in order: LinkedIn, then imranabdullah.me. Never invent a fact, number, date, or credential. Mark anything unverified as unverified.
- Content-only passes touch `README.md` only, never `assets/`.
- Work on a branch, open a PR, merge with a merge commit only when Muhammad asks, then verify on `main`.
- Report only what was actually checked.

### 11. Artifacts index

- `README.md`: the profile.
- `assets/`: `banner.svg`, `btn-site.svg`, `btn-linkedin.svg`, `btn-email.svg`, `stat-1.svg` to `stat-4.svg`, `section-about.svg`, `section-experience.svg`, `section-stack.svg`, `section-work.svg`, `section-connect.svg`, `rule.svg` (14, all in use).
- `STATUS.md`: this file.

### 12. Verification state (as of `868607e`)

- Rendered README for `main` (GitHub API, HTML): 22 `<img>` tags; "Spotify" 0, "GPA" 0, "universe" 0; "Sep 2026 – Present" 0; Tech Fellow reads Jun – Aug 2025 · Sep – Nov 2026.
- All 14 SVGs returned 200 from raw `main` and matched the committed files (checked after #2; `assets/` unchanged since `053dc30`).
- Contrast (checked on `053dc30`, still valid): lowest 8.68:1 (stat cards), all text at least 7:1 at peak and across 60 sampled frames.
- Motion watched 32 s in Chromium on a copy built from `main` after #2: comet passes about every 12 s, planet, orbit, stars, cards, and sheens all move.
- Live page checks via fresh-URL fetch: #6 wording and #7 TuneTrail line showing; 6 pins as listed in section 2.
- Unverified: LinkedIn link (bot-blocked), GitHub bio text.

### 13. Verbatim annex

README lines on `main` at `868607e`:

```
**Now:** Software Support Technician at BRdata · **Next:** M.S. Computer Science at Georgia Tech, Spring 2027
<sub>Jun – Aug 2025 · Sep – Nov 2026</sub>
**TuneTrail** (Kotlin, Jetpack Compose): educational coding game for children that guides a character through mazes with drag-and-drop coding commands, with SQLite progress tracking and parent progress reports.
<p align="center"><em>Open to Full-Stack AI Engineer opportunities.</em></p>
```

About opening (start): `Software Engineer and Full-Stack AI Engineer who ships production work end to end: React and Next.js frontends, FastAPI and Spring Boot backends, REST APIs, PostgreSQL databases, and the automated tests behind them.`

Repo descriptions (read from the GitHub API, 2026-12-12):

```
zowe-client-java-sdk: Shipped 11 production Java methods in Zowe Client Java SDK v7.0.0 across 3 merged PRs (#514, #531, #560), completing the z/OSMF Workflow REST API lifecycle. Linux Foundation LFX Mentorship; credited by name in the release notes.
AuraForge: Governed agentic engineering workflow: risk-tiered policy gates, human review on high-risk changes, fail-closed design. Evaluation 44/48 to 48/48, model cost down 19%, model time down 41%. LaunchCode Agentic Engineering capstone.
FitGPT: AI wardrobe app on Groq and Llama 3.1: FastAPI and PostgreSQL backend, React frontend, Kotlin Android client, 800+ automated tests in GitHub Actions CI.
SolarShare: Full-stack solar energy marketplace (FastAPI, Next.js, TypeScript) with payment rails, three user roles, and a four-stage billing lifecycle. 1st of 15 teams, 2025 PSEG Long Island Innovation Challenge.
MarketForecastAI: StockVision: Prophet and ARIMA stock forecasting on 3+ years of AMZN and COST data (Jan 2022-Jun 2025), compared with MAE and RMSE. AI4ALL Ignite project.
CodeSensei: Local-first Android app that explains Kotlin code errors and structure to beginners, with human-readable explanations, suggested fixes, learning points, and saved analysis history. Kotlin, MVVM, Jetpack Compose.
TuneTrail: Educational maze coding game for kids — drag-and-drop commands teach sequencing and logic, with SQLite progress tracking and parent reports. Built with Kotlin and Jetpack Compose.
```

---

## PART B: Session log (newest on top)

### 2026-12-12 (cleanup)

- Agent: Claude Code, cloud session. Model ID is not recorded in this repo. Effort: capped.
- Changed: on branch `claude/remove-legacy-files` from `main` at `88e062a`, deleted `Image.png` and `assets/systems-cube.svg`; updated STATUS.md sections 3, 4, 9, 11 and this log. One PR, open and unmerged.
- Test state: `git grep` (case sensitive and insensitive, binary included) on `88e062a` found no reference to either file in `README.md` or `assets/`. The only hits were STATUS.md's own notes saying the files were unused; Muhammad ruled those notes are not references. No CI exists on this repo.
- Not changed: `README.md`, the 14 SVGs in use, pins, repo descriptions, LinkedIn, the portfolio repo and site.
- Resume point: Muhammad merges the cleanup PR, then work through the open questions in section 9.

### 2026-12-12

- Agent: Claude Code, cloud session. Model ID is not recorded in this repo. Effort: high for the README passes, capped for this STATUS.md entry.
- Changed: merged PRs #1 to #7 (section 2). Opened the PR adding this STATUS.md, unmerged.
- Muhammad did by hand in the GitHub UI: set the 6 pins and all 7 repo descriptions above.
- Test state: all checks in section 12 passed at their recorded commits. No CI exists on this repo.
- Not changed: LinkedIn, the portfolio repo and site, repo names, `assets/` after `053dc30`, pins and descriptions by the agent.
- Resume point: merge the STATUS.md PR, then work through the open questions in section 9.
