# Active Context

## Current Work Focus
Push deploys must refresh the AI usage snapshot (`src/data/ai-usage.json`) so `/ai` does not stay stale until the daily cron. Other snapshot refreshes stay on the schedule and on manual runs.

## Recent Changes
- `.github/workflows/deploy.yml`: AI usage refresh runs on every deploy, including a push to `main`. The commit step also runs on push and, when `ai-usage.json` changed, pushes `chore(data): refresh AI usage` with `[skip ci]`.
- Loop guards: `actions/checkout` uses the job `GITHUB_TOKEN` (no PAT), and GitHub does not start workflows for that push. `[skip ci]` covers a future PAT. `continue-on-error` still applies, so a tokscale failure does not fail the deploy. `cancel-in-progress` stays false.

## Next Steps
- Owner reviews and merges the PR, then checks a push deploy refreshes AI usage and does not start a second deploy.

## Active Decisions
- Only AI usage is unblocked on push. GitHub activity, bookmarks, blog, music, podcasts, and YouTube stay behind `REFRESH`.
