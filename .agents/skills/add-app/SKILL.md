---
name: add-app
description: Add an app to this repository by creating its folder, required page and list entries from the template. Use when adding a newly approved app or one already in use.
---

Read `AGENTS.md`, `governance/managing-apps.md` and `guides/documenting-your-app.md` first. All paths are from the repository root.

1. Check `apps/` for the app or anything similar. If it is already there, use the `document-app` skill.
2. Ask whether the app is new or already in use. For a new app, ask for the request showing a Discord Admin's approval. If there is none, stop and use the `propose-work` skill.
3. Ask for:
   - the app's name and type
   - what it does and who it is for
   - how people get it
   - its status: Planned or Available
   - its owner, and how they want to be listed (use their Discord username if they have no preference)
   - the external services it uses
   - a roadmap link and any guides, if they exist
4. Show the files you will create or change, and wait for approval:

   | File | Change |
   |---|---|
   | `apps/<app-name>/README.md` | Required. Create from `apps/_template/README.md` |
   | `apps/README.md` | Required. Add a row with the name linked to the app's page |
   | `governance/personas.md` | Required. Add the owner and app under Developer |
   | `system/external-services.md` | Add the app under each service it uses |
   | `guides/README.md` | Add links to any guides |
   | Other files from `apps/_template/` | Optional. Copy only those the owner wants now |

5. Name the folder in lowercase with hyphens. Remove template comments, unused sections and links to files you did not create. In shared lists, replace the "None listed yet" or "TBD" placeholder.
6. Check that every required item is present and every link works. Show the result and anything still missing.
