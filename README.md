# Cricket Score Tracker

A clean, mobile-first cricket scoring web app. It is a static website, so you can host it for free with GitHub Pages.

## Features
- One-tap scoring for 0, 1, 2, 3, 4 and 6
- Wides, no-balls, byes, leg-byes, penalty runs and wickets
- Automatic overs, run rate, extras and dot-ball count
- Recent delivery history
- Undo and redo (up to 200 scoring actions)
- Optional target and overs settings
- Responsive phone-friendly layout

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public repository** (for example, `cricket-score-tracker`).
2. Upload `index.html` and this `README.md` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then press **Save**.
6. Wait for GitHub Pages to publish. Your app URL will look like:
   `https://YOUR-USERNAME.github.io/cricket-score-tracker/`

## Notes
This is a manual scorer, not a live-score feed. It currently tracks innings totals rather than individual batter/bowler scorecards. Wides and no-balls are treated as one extra run and an illegal delivery; byes and leg-byes count as legal deliveries. Wicket is a legal delivery. You can undo any scoring or settings action.
