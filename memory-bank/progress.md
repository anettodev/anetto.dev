# Progress

## What Works
- Astro site deployed to GitHub Pages (anetto.dev) by `.github/workflows/deploy.yml`.
- Daily and manual runs refresh the data snapshots, commit changes to `main`, and deploy. A failed refresh does not fail the deploy.
- A push to `main` now also refreshes AI usage (`npm run ai:refresh` → `src/data/ai-usage.json`) and commits that file when it changed. The commit uses the job `GITHUB_TOKEN` and `[skip ci]`, so it does not start another deploy.

## What's Left to Build
- Owner merges the workflow PR and confirms a push deploy publishes fresh tokscale data without a second run.
- GitHub activity, bookmarks, blog, music, podcasts, and YouTube still refresh only on the daily cron and on manual runs.

## Current Status
Workflow change is on a branch, not merged. The owner merges and tests.

## Known Issues
- The daily cron is often delayed for hours by GitHub. That delay is why AI usage refreshes on push. The other snapshots can still lag until the cron runs.
