---
name: propose-work
description: Check for overlap and draft a request for a new app or feature. Use when someone has an idea or wants to start building something for the cluster.
---

Read `AGENTS.md` and `governance/managing-apps.md` first. All paths are from the repository root.

1. Ask what the user wants to achieve and who it is for.
2. Check `apps/` and all GitHub requests, open and closed, for anything similar. If you cannot access the requests, ask the user to check them.
3. Share what you find and ask the user to choose:
   - **Join or extend an existing app:** name its owner, then offer to draft a request for that app.
   - **Continue with a new app:** go to step 4.
   - **Stop.**
4. Draft a short request using the questions in `.github/ISSUE_TEMPLATE/request.yml` and show it to the user. Post it only if they approve.
5. For a new app, explain that a Discord Admin needs to approve it before building starts. Once approved, use the `add-app` skill.
