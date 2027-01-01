# GW lines engine

## What it does

The rules engine that suggests five Guild War defense lines per map from a member's roster: proven lines from war data first, then full meta cores built from the roster, with cap gaps and upgrades. Members use it through ScrapCode's `/war_lines` command.

## How to get it

Use `/war_lines` in ScrapCode on the cluster Discord. ScrapCode is a separate app with its own owner; this engine is the part that picks the lines.

## Data it touches

- Reads: the roster a member provides (Tacticus Planner export) and a data file of map-by-map defense results. No account access.
- Sends: nothing by itself. It is a library; ScrapCode shows the result to the member who asked.

## Help

Contact the owner, listed in [Personas](../../governance/personas.md#developer). See the [app list](../README.md) for the current status and roadmap.

## For developers

A JavaScript module (`core.js`) plus its data file (`data.json`). ScrapCode runs a Python port of it, so rule changes go to ScrapCode's owner as a package with test cases. Code is private; ask the owner for access.
