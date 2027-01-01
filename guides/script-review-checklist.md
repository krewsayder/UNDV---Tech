# Script Review Checklist

> **Proposal.** A starting point for reviewing scripts and tools before members run them. Open to change.

Members are often sent scripts or small tools to help with chores such as saving war files or posting maps. Most are fine, but running code from someone else can expose your account, files or Discord. Before sharing a script widely, ask a Developer to review it with this list. The result goes on the app's page, or in the request if it is not listed yet.

## What to check

| Check | Safe looks like | Ask about |
|---|---|---|
| **Network** | Calls only the services it says it uses, such as a Discord webhook or `localhost` | Any other address, or addresses built from text or downloaded at run time |
| **Files it reads** | Only what it needs, such as the game's `user_progression.json` | Browser data, password stores, SSH keys, other games' folders |
| **Files it writes or deletes** | Its own output next to the script | Anything in system folders, or deleting files |
| **Credentials** | Asks for none, or keeps webhooks and keys in a local file that is not shared | Passwords, tokens or API keys typed into the code or sent anywhere |
| **What it posts** | Only the text or image it describes, to the place the member set up | Posting player data or files to anywhere else |
| **What it runs** | Plain Python, JavaScript or a page, readable in full | Hidden or encoded code, downloads that run other programs, installers |
| **Permissions** | Runs as a normal user | Asks to run as administrator, or to turn off antivirus |

## How to record the result

On the app's page, add a short line:

- **Reviewed:** date, version or file name, reviewer, and result (OK, OK with notes, or Not recommended)
- **Notes:** anything members should know, such as "reads the game save file only; posts to your own webhook"

Review again when the script changes in a way that touches the checks above.

## For members

- Only run scripts from the [app list](../apps/README.md), or ones a Developer has reviewed.
- Never paste a webhook link, password or token into Discord or into someone else's script.
- If a script asks for more than it needs, stop and ask in Discord.
