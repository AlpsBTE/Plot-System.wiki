# How to upgrade from v4 to v5?

This guide helps you upgrade from v4.x to v5.x (and notes later v5 jumps).

## What changed (operator-critical)

- Full **database rework** — use the migration tool + migration plugin (below).
- **Schematics in DB** — FTP sync, `/pss ftp`, and symlink workflows are removed.
- **Review 2.0** — Technique/Detailing gone; Accuracy + Block Palette + toggle criteria. See [Review System](Review-System).
- City / country / difficulty **names** moved to LangLibs language files (`database:` section).
- Plot version raised to **4** — older plots will not load until migrated.
- **VoidGen removed** — built-in empty/skeleton world generator is used.
- Hard dependencies: LangLibs, FancyNpcs, FAWE, Multiverse-Core, DecentHolograms, WorldGuard.
- Tutorial schematics path: `/schematics/tutorials` → `/tutorial/schematics` (`.schem.gz`); update `tutorial_beginner.yml`.

## Version matrix (within v5)

| Plot System | Paper | LangLibs | Notes |
| --- | --- | --- | --- |
| v5.0.x – v5.1.2 | 1.21.x | 1.5+ | Multiverse 5+, FancyNpcs 2.4.3+ |
| v5.2.x | 26.1+ | 1.6+ | World-gen rework; HeadDB optional alongside HeadDatabase |
| **v5.3.0+** | **26.1+** | **1.6+** | **Recommended** — integration API, claim limits, `/plotmaintenance`, `/plot next`, `/setdifficulty` |

## Upgrade Plot-System

Download the latest Plot-System from [Releases](https://github.com/AlpsBTE/Plot-System/releases), matching LangLibs (and recommended LangUI) from the table above. Also download the [migration plugin](https://github.com/AlpsBTE/PS-Migration-Plugin/) for plot migration. Place plugins in `plugins` and start the server once configs generate.

Prefer disabling FAWE's **disk clipboard** on the plot server — large clipboards have caused storage blow-ups / save failures.

## Migrate your database via Migration Tool

Download the [migration tool](https://github.com/AlpsBTE/PS-Migration-Tool/releases) and its [`appsettings.json`](https://raw.githubusercontent.com/AlpsBTE/PS-Migration-Tool/refs/heads/main/PS-Migration-Tool/appsettings.json). Put credentials in `appsettings.json` and run the tool. Report errors on the issue tracker or to R3tuxn, Cinnazeyy, or Zoriot on Discord.

## Migrate your plots via Migration Plugin

Fill in the migration plugin `config.yml` database details, start the server, then run `/migrateplots` in-game.

## Migrate city & country names

`/generatecitylang` is provided by the **migration plugin** (not Plot-System itself). It writes a `languageSection.txt` you can paste into the default language file (`en_GB.yml`). Country names must be added manually. Missing keys show as `undefined` in the companion — see [Translation](Translation).

## Cleanup after migration

1. Remove the migration plugin and migration tool once plots are migrated.
2. Update Plot-System-Terra to a matching v5-compatible release (needs matching LangLibs).
3. Remove old FTP / sync config keys and unused schematic folders when ready.
4. Delete leftover finished one-plot worlds with `/plotmaintenance cleanup`.

## After some time (e.g. a year)

Remove old v4 database tables that are no longer needed and finish cleaning schematic folders. See [Database Structure](Database-Structure).

## Upgrading within v5 → **v5.3**

Prefer jumping straight to **v5.3** (current recommended release).

- From 5.1.2 or older: update Paper to **26.1+** and LangLibs to **1.6+** in the same maintenance window.
- Tutorial config key `require-beginner-tutorial` becomes `tutorials.beginner-tutorial.required` — **migrate manually** (not auto-migrated).
- Optional: configure `map-links`, `start-on-first-join`, and install free [HeadDB](https://modrinth.com/plugin/headdb) instead of / alongside HeadDatabase.
- v5.3 adds the standalone integration API, owned-plot claim limits, `/plotmaintenance`, `/plot next`, and `/setdifficulty`.
