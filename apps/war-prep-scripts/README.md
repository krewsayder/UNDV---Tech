# War prep scripts

## What it does

Two Python scripts for war leaders, run on a PC during Guild War prep:

- `war_zones.py` lists who defends which building this war, with each member's five lines, and can post it to a Discord thread.
- `war_map.py` draws the map poster: every building with its map, and optionally the two members on it.

## How to get it

Ask the owner for the scripts. They need Python 3 and the Tacticus PC client: open the Guild War screen in the game, then run the script on the same PC.

## Data it touches

- Reads: the game's own save file on your PC (`user_progression.json`), read-only. Nothing is changed or uploaded.
- Sends: only the text or image it builds, and only to a Discord webhook you set up yourself. Webhook links are kept in a local file next to the scripts and never in the code.
- Network: Discord webhooks only.
- Discord permissions: none (webhooks are created by a channel admin).

## Help

Contact the owner, listed in [Personas](../../governance/personas.md#developer). See the [app list](../README.md) for the current status and roadmap.
