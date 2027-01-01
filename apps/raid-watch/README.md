# Raid watch

## What it does

Scheduled reports for guild leaders during Guild Raid seasons. An hourly check posts when a guild clears a raid boss, with the battle tokens it took compared with the last lap. A nightly report flags the few players whose raid results changed against their own usual, so leaders know which replays to watch.

## How to get it

Nothing to install. Reports appear in each guild's leader thread on Discord. Ask the owner to add your guild.

## Data it touches

- Reads: raid replays and tracker pages on Ahriman, and token counts on chronicl3r, read-only.
- Sends: only the report text, to the leader threads it was set up for. Raw replays are never copied or shared.
- Discord permissions: none (posts through webhooks made by a channel admin).

## Help

Contact the owner, listed in [Personas](../../governance/personas.md#developer). See the [app list](../README.md) for the current status and roadmap.
