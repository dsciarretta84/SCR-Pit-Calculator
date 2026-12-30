# Sin City Racing — Pit Strategy Calculator

A pit strategy calculator for **Sin City Racing** drivers, covering both sides of the team:

- **CSRL** — Gran Turismo 7
- **CSiRL** — iRacing

One self-contained HTML file. No dependencies, no build step, works offline and on
GitHub Pages. Open `index.html` in any browser, or share the published link in Discord.

## What it does

- **Race setup** — fixed-lap races, or timed races (enter minutes + the leader's lap
  time; the leader triggers the final lap, so the plan covers leader laps + 1).
- **Compound pace** — average lap time per compound (Soft / Medium / Hard), with an
  optional max-stint-laps limit for where a compound fades.
- **Practice average helper** — paste your practice laps and it applies the team rule:
  **exclude the out lap, drop the slowest lap**, average the rest. One tap sends the
  result into the plan.
- **Candidate plans** — build stints (compound + laps) and compare total race time
  including pit stops, with the fuel fill % needed at each stop.
- **Auto-generate** — searches every legal 1-stop and 2-stop split and ranks the
  quickest plans.
- **Legality checks** — plans get flagged if they miss the required compound or its
  minimum laps, skip a required compound change, exceed tank range, or stretch a
  compound past its fade limit.

Preloaded with a worked example: Monday Night Mayhem Round 7 (Viper GTS '13, Daytona
Road Course) — Soft 1:53.636, Medium 1:54.267, Hard 1:57.206, 42s stop, ~13%
fuel/lap, 16 laps, Hard required (min 2), compound change required. Option B
(Soft 6 / Hard 3 / Medium 7) vs Option A (Hards home).

## How drivers use it

1. Run practice on each compound. One stint per compound, note every lap.
2. Paste the laps into **Practice Averages** (out lap first) and tap
   *Use as average* for each compound.
3. Set the race: laps or minutes, pit stop time, fuel % per lap, required compound
   and minimum laps, compound-change rule — **for this round**. Never carry settings
   over from another series.
4. Compare the candidate plans, or hit **Auto-generate** and load the quickest legal
   plan as a candidate to tweak.
5. Sanity-check fade: if a compound dies after 5 laps in practice, set its max stint
   laps so the calculator flags plans that stretch it.
6. Compare with a teammate before lock-in — avoid pitting on the same lap as the car
   you're racing.

## Publishing on GitHub Pages

1. Create a repository on GitHub (e.g. `scr-pit-calculator`) and push this folder to it:
   ```bash
   git remote add origin https://github.com/<your-username>/scr-pit-calculator.git
   git branch -M main
   git push -u origin main
   ```
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, branch
   `main`, folder `/ (root)`, and save.
4. After a minute the calculator is live at
   `https://<your-username>.github.io/scr-pit-calculator/` — drop that link in Discord.

To update it later, edit `index.html`, commit, and push; Pages redeploys automatically.

---

Sin City Racing — CSRL (GT7) • CSiRL (iRacing). One team. ⚡
Calculator put together for the team by Dave Sciarretta.
