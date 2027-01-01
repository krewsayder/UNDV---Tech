# Tech-Priest

## What it does

A Discord bot that answers questions about our Guild War results, such as "How do Thothmech lines hold at Epic?" or "What order should I put these five units in on Deathleaper's Cove?". It is for every cluster member. Answers come from a database of past war results and always show how many fights a number rests on, so small samples are called out.

## How to get it

Type `/pray` followed by your question in the **#tech-priest** channel on the cluster Discord. Nothing to install. Each person has an hourly question limit, and the bot says when its daily data allowance is used up.

## Data it touches

- Reads: a read-only database of past war results (attacks, defense lines, maps, scores), built from war files that officers save from the game.
- Sends: your question and the database results to the Claude API (Anthropic) to write the answer.
- Stores: each question's text and the queries it ran (without who asked), to find slow or unclear questions, and a per-member question count for the hourly limit. No passwords or tokens from members.
- Discord permissions: slash command in one channel only.

## Help

Contact the owner, listed in [Personas](../../governance/personas.md#developer). See the [app list](../README.md) for the current status and roadmap.

## How it works

```mermaid
sequenceDiagram
    actor M as Member
    participant D as Discord
    participant W as Tech-Priest (Cloudflare Worker)
    participant DB as War database (Cloudflare D1)
    participant C as Claude API (Anthropic)
    M->>D: /pray question in #tech-priest
    D->>W: Signed request
    W->>W: Check Discord's signature and the channel
    W->>DB: Check hourly and daily limits
    W-->>D: "Thinking..." (within 3 seconds)
    W->>C: Question + instructions + query tool
    loop Up to 6 rounds
        C->>W: A SQL query to run
        W->>W: Allow only one read-only SELECT on the war tables
        W->>DB: Run it (max 200 rows)
        DB->>W: Results
        W->>C: Results
    end
    C->>W: Written answer
    W->>D: Answer posted in the channel
    W->>DB: Log the question, its queries and usage
```

There is no separate middle server. The Worker is the only go-between: it holds the keys (Discord's public key to check requests, the Claude API key, the database link) and decides what runs. Claude never touches the database directly; it can only ask the Worker to run read-only queries, and the Worker refuses anything that writes, reads the usage logs or runs more than one statement.

Who sees what:

- **Discord** sees the question and the answer, like any message.
- **Cloudflare** hosts the Worker and the database.
- **Anthropic** receives the question and the query results needed to answer it.
- **The owner** holds the keys and can read the question log.

## For developers

```mermaid
flowchart LR
  M[Member types /pray in #tech-priest] --> D[Discord]
  D -- signed request --> W[Cloudflare Worker<br/>Tech-Priest]
  W -- "thinking..." reply within 3 s --> D
  W -- question + database schema --> C[Claude API<br/>Anthropic]
  C -- read-only SQL query --> W
  W -- runs query --> DB[(Cloudflare D1<br/>war results)]
  DB -- rows --> W
  W -- rows --> C
  C -- written answer --> W
  W -- answer --> D
  subgraph Loading new wars, by an officer
    F[War files saved from the game] --> P[build script on the officer's PC] --> DB
  end
```

There is no other server in between: the Worker only calls Discord and the Claude API, and reads its own D1 database. Claude can ask for several queries (up to 6 rounds) before answering. Each question is checked against hourly, daily and database-read limits before any of this runs.


Runs as a Cloudflare Worker (Discord interactions endpoint) with a Cloudflare D1 database. The Claude API answers by running read-only SQL queries through tool use. Code is private; ask the owner for access.
