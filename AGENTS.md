# Agent rules

These apply to every agent, local or cloud. Keep this file under 40 lines; it is rules, not notes.

- `README.md` is the whole project: GitHub shows it on the owner's public profile, so a merge to `main` is live at once.
- Never invent or round up numbers, dates, titles or project claims. Change them only when the owner supplies the new fact.
- Keep project descriptions consistent with michaelportale.com (`michaelportale/michaelportale-website`).
- Never commit secrets or personal information beyond what the README already publishes.
- Commit as a GitHub noreply address, never a personal email.
- Commits are privacy-checked. If a check fails, fix the content; never bypass it. `.github/guardrails/` is synced from another repository; do not edit it here.
- Scrap goes in the git-ignored `.work/`. There is no build or test command.
