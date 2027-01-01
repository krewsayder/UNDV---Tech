# External Services

Services our apps rely on but we do not control. A change or outage in one of these may affect our apps.

| Service | Owned by | Purpose |
|---|---|---|
| [Discord](#discord) | Discord | Online community and communication |
| [Warhammer 40,000: Tacticus](#warhammer-40000-tacticus) | Snowprint Studios | Game data for reporting and analysis |
| [Ahriman](#ahriman) | Ahriman's developers | Guild Raid replays and raid tracker |
| [chronicl3r](#chronicl3r) | Krewsayder | Guild Raid dashboards and war boards |
| [Tacticus Planner](#tacticus-planner) | The Planner's developers | Member rosters, shared by link or export |
| [Cloudflare](#cloudflare) | Cloudflare | Hosting for bots (Workers) and their databases (D1) |
| [Anthropic](#anthropic) | Anthropic | Claude API, which writes Tech-Priest's answers |

## Discord

Discord is the cluster's online community. It is where members hold discussions, share strategies, view leaderboards and stay connected with the rest of the cluster.

Some of our apps also run within Discord as bots. They serve a variety of functions, and members use them directly from our Discord servers.

- **Managed by:** Discord owns the platform. Our own Discord servers are managed by the [Discord Admins](../governance/personas.md#discord-admin).
- **Apps that rely on it:** [Tech-Priest](../apps/tech-priest/README.md) (bot), [War prep scripts](../apps/war-prep-scripts/README.md) and [Raid watch](../apps/raid-watch/README.md) (webhooks), [GW lines engine](../apps/gw-lines-engine/README.md) (through ScrapCode)
- **References:** [Developer documentation](https://docs.discord.com/developers/intro), [terms](https://discord.com/terms)

## Warhammer 40,000: Tacticus

Tacticus is the mobile game our cluster plays. It provides data about the in-game guilds, which our apps can use for reporting and analysis.

- **Managed by:** Snowprint Studios owns the game and its data service (API).
- **Apps that rely on it:** [War prep scripts](../apps/war-prep-scripts/README.md) (the PC client's save file), [Tech-Priest](../apps/tech-priest/README.md) (saved war files)
- **References:** [Game](https://tacticusgame.com/), [API](https://api.tacticusgame.com/), [terms](https://snowprintstudios.com/en/snowprint-studios-terms-of-service/)

## Ahriman

Ahriman is a community site for Guild Raid replays, with a replay library and a raid tracker per guild.

- **Managed by:** its own developers. Guilds upload replays and sign in with Discord.
- **Apps that rely on it:** [Raid watch](../apps/raid-watch/README.md) (read-only)
- **References:** [Site](https://ahriman.app/)

## chronicl3r

chronicl3r hosts Guild Raid dashboards from the Tacticus API, and war boards for planning.

- **Managed by:** Krewsayder.
- **Apps that rely on it:** [Raid watch](../apps/raid-watch/README.md) (token counts, read-only)
- **References:** [Site](https://www.chronicl3r.com/)

## Tacticus Planner

The Tacticus Planner tracks each member's roster. Members can share a read-only link or export their roster as a file.

- **Managed by:** its own developers.
- **Apps that rely on it:** [GW lines engine](../apps/gw-lines-engine/README.md) (roster exports)
- **References:** [Site](https://tacticusplanner.app/)

## Cloudflare

Cloudflare runs small serverless apps (Workers) and their databases (D1).

- **Managed by:** Cloudflare. Each app's owner holds the account it runs in.
- **Apps that rely on it:** [Tech-Priest](../apps/tech-priest/README.md)
- **References:** [Workers](https://developers.cloudflare.com/workers/), [D1](https://developers.cloudflare.com/d1/)

## Anthropic

Anthropic provides the Claude API.

- **Managed by:** Anthropic. The app's owner holds the API key.
- **Apps that rely on it:** [Tech-Priest](../apps/tech-priest/README.md)
- **References:** [API docs](https://docs.claude.com/)
