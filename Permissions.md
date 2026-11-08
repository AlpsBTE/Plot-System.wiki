# Permissions

Permissions follow the command name. Aliases use the same node as the main command. Wildcards (`plotsystem.plot.*`, `plotsystem.review.*`, `plotsystem.admin.*`, `plotsystem.admin.pss.*`) are supported.

> [!IMPORTANT]
> Reviewer **commands** also require DB assignment via `/pss buildteam addreviewer`. Permission alone is not enough (`plotsystem.admin` bypasses the assignment check).

## Player

| Permission | Command / use |
| --- | --- |
| `plotsystem.companion` | `/companion` |
| `plotsystem.plots` | `/plots` |
| `plotsystem.tpll` | `/tpll` |
| `plotsystem.tutorial` | `/tutorial` |
| `plotsystem.chatcancel` | `/cancelchat` |
| `plotsystem.plot` | `/plot` base / help |
| `plotsystem.plot.links` | `/plot links` |
| `plotsystem.plot.teleport` | `/plot teleport` |
| `plotsystem.plot.next` | `/plot next` (reviewer helper) |
| `plotsystem.plot.submit` | `/plot submit` |
| `plotsystem.plot.abandon` | `/plot abandon` |
| `plotsystem.plot.feedback` | `/plot feedback` |
| `plotsystem.plot.invite` | `/plot invite` |
| `plotsystem.plot.undosubmit` | `/plot undosubmit` |
| `plotsystem.plot.members` | `/plot members` |

## Reviewer

| Permission | Command |
| --- | --- |
| `plotsystem.review` | `/review` |
| `plotsystem.review.editfeedback` | `/editfeedback` |
| `plotsystem.review.editplot` | `/editplot` |
| `plotsystem.review.undoreview` | `/undoreview` |
| `plotsystem.review.setdifficulty` | `/setdifficulty` |

## Admin

| Permission | Command |
| --- | --- |
| `plotsystem.admin` | Admin bypass / parent |
| `plotsystem.admin.deleteplot` | `/deleteplot` |
| `plotsystem.admin.setleaderboard` | `/setleaderboard` |
| `plotsystem.admin.preload` | `/preload` |
| `plotsystem.admin.plotmaintenance` | `/plotmaintenance …` |

## Setup (`/pss`)

| Permission | Area |
| --- | --- |
| `plotsystem.admin.pss.*` | All setup |
| `plotsystem.admin.pss.buildteam` / `…buildteam.*` | Build teams (+ criteria assign) |
| `plotsystem.admin.pss.server` / `…server.*` | Servers |
| `plotsystem.admin.pss.country` / `…country.*` | Countries |
| `plotsystem.admin.pss.city` / `…city.*` | Cities |
| `plotsystem.admin.pss.difficulty` / `…difficulty.*` | Difficulties |
| `plotsystem.admin.pss.review` / `…review.*` | Review criteria |

Subcommands generally append the action name, e.g. `plotsystem.admin.pss.city.add`.

> [!WARNING]
> `/pss review setoptional` currently checks `plotsystem.admin.pss.buildteam.setoptional` (known quirk).

## FAWE / WorldGuard (players)

On the plot server, builders typically also need:

```text
fawe.worldguard
fawe.permpack.basic
```

See [Installation](Installation).
