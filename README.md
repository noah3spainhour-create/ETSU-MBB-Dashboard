# ETSU CMJ Force Plate Dashboard

A one-page website for ETSU men's basketball ForceDecks countermovement jump (CMJ) testing. It reads the ForceDecks CSV export as-is — no reformatting.

## Adding a new week

**Option A — share it with everyone (recommended)**
1. On github.com, open this repository and go into the `data` folder.
2. Click **Add file → Upload files**, drag in the week's ForceDecks CSV, and click **Commit changes**.
3. Wait about a minute. A GitHub Action adds the file to `data/manifest.json` and the site redeploys. Refresh the dashboard.

**Option B — quick look in your own browser**
Drag the CSV onto the dashboard page (or click **Add weekly CSV**). It's saved in that browser only, so it won't show on other devices or for other staff until it's uploaded to the `data` folder.

Tests are matched by player name and date. If a later export repeats earlier weeks (ForceDecks often exports a date range), the duplicates replace each other instead of piling up.

## Branding
ETSU navy & gold. The running Bucky logo (`assets/bucky-running.png`) is in the header and is the browser-tab icon; `assets/bucky-pdf.png` goes in the header of every PDF report.

## Tabs
- **Home** — team briefing, a **Team dashboard** of round gauges (team readiness, squad status Ready/Monitor/Fatigued, team jump height and RSI-mod as % of the season's best test, asymmetry flags, jumper types), full roster with readiness and jumper type, needs-attention list, team trends. Click any player for a quick profile panel.
- **Player** — pick a player (dropdown or ‹ ›) for his full page: gauges for readiness, jump height and RSI-mod (with team rank), bodyweight (lb/kg, change since last test) and his biggest asymmetry; his full test history; flags, left–right balance, recommended exercises and trend charts.
- **Quadrant** — jump height vs RSI-mod quadrant, split at the team averages: Explosive Elite (high & fast), Power Loader (high, slow), Quick Spring (low, fast), Foundation Builder (low & slow). Click a player to open his profile, which includes his recommended exercises: 4 squat and 4 hinge variations matched to his jumper type, plus single-leg imbalance work when his legs are more than 10% apart (15% for landing).
- **Readiness** — 1–10 score vs the player's own baseline (average of up to 4 earlier clean tests): 7 + 40 × (0.7 × RSI-mod % change + 0.3 × jump height % change), capped 1–10. 1–4 Fatigued, 5–7 Monitor, 8–10 Ready.
- **Lift calendar** — the team lifting program, read straight from the Excel workbook. Every "Day N" block with a date lands on a month calendar; click a day to see the full lift: warm-up sections, numbered groups (1A, 1B…), sets/reps, notes, finisher, and a Force plate tag. Optional days (Activation / Optional / Low-Minute Lift) are hidden from the calendar and Home; a **Show optional day** button on that day (or any day of that week, if it has no date) opens them. The 2026–27 game schedule (`data/schedule.json`) is on the calendar too: game days are shaded with opponent and tip time, and the days around them are marked **G−1** / **G+1**. Edit `data/schedule.json` if a game moves. Home shows **Today's lift** (or the next one). To update: **Update from Excel** (or drop the .xlsx on the page) reads the workbook in the browser — only lifting tabs; max, weight, body comp and testing tabs are skipped. Then **Download lifts.json** and upload it to `data/lifts.json` so it shows for everyone. Each lift day has a **Notes** box (saved by date and day name, so notes survive re-reading the workbook; ✎ marks days with notes); notes ride along in lifts.json. Never upload the workbook itself — the repo is public.
- **Symmetry analysis** — a left–right balance card for every player on the selected test (stopping, pushing off, landing; same look as the player report), with the team average marked on each bar and the change since his last test. Plus team averages, a team trend and a player-vs-team trend. Under 10% is balanced, over 15% is a large gap.
- **Reports** — one tab with a Player report / Coach report / Team report toggle (it remembers your last pick; old `#report` and `#player-report` links still work; `#team-report` opens the Team report).
  - **Coach report** — one-page PDF snapshot for coaches: quadrant chart, bodyweight (lb), jumper type and readiness score for every player. No recommendations.
  - **Team report** — one-page PDF to send to the players: team readiness, jump height and explosiveness with change from last test, how many players are fresh / close to normal / tired (counts only, no names), team trend lines, a plain-language "what this means", a recovery game plan — headlines only — (adjusts to how tired the team is, the next game on the schedule and left-right gaps) and a team goal for next test. No quadrant chart.
  - **Player report** — one-page PDF per player (pick a player or download the whole team): jumper type, readiness, team rank, trend, left–right balance, strengths, what to work on, a plain-language summary and next test goal.
- **Extra hours** — Open Weight Room log: check players in by date, pick one or more session focus areas (Mobility, Stretch, Conditioning, Extra Lift, Prehab/Rehab), add notes. Saves in the browser; Download CSV to back up or share, and upload it to `data/extra-hours.csv` so it loads for everyone. Report bar makes a PDF for one date, the week or all dates, and Email report attaches it (share sheet on phones/Mac; otherwise downloads it and opens a pre-filled email).
- **Data & uploads** — saved tests, full results table, CSV download.

**Bodyweight check:** if a player's bodyweight on a test is more than 4 kg off the median of his other tests, that test is flagged and not used as a comparison point. If half the team is flagged on one date, that whole test is treated as suspect (usually a plate-zero or weigh-in issue).

## Required export columns
`Name`, `Date`, `Jump Height (Imp-Mom) [cm]`, `RSI-modified [m/s]`. Also used when present: `BW [KG]`, `Reps`, `Eccentric Peak Velocity`, `Countermovement Depth`, and the three `% (Asym)` columns for eccentric deceleration impulse, concentric impulse and peak landing force.

## One-time setup
1. Create a new repository on GitHub and upload everything in this folder (including the `.github` folder and the `.nojekyll` file).
2. **Settings → Pages →** Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`. Save.
3. **Settings → Actions → General →** Workflow permissions: *Read and write permissions*. Save.
4. The site will be at `https://<your-username>.github.io/<repo-name>/`.

Note: a public repository means the site and the CSV files in `data` are viewable by anyone with the link. GitHub Pages on a private repository needs a paid GitHub plan.
