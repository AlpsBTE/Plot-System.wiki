# User Commands

Commands available to regular players and visitors.

Each command has an individual permission based on its name.

For example, the command:

```text
/plot teleport
```

requires:

```text
plotsystem.plot.teleport
```

Aliases use the **same permission as the main command**.

> [!TIP]
> Wildcard permissions are supported, so you do not need to assign every command permission individually.
>
> For example:
>
> ```text
> plotsystem.plot.*
> ```

A full matrix is available on [Permissions](Permissions).

---

## General Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/companion` | `plotsystem.companion` | Opens the Companion menu. Displays city projects, lets you manage ongoing projects, and more. |
| `/plots` | `plotsystem.plots` | Shows your plots. |
| `/plots <Player>` | `plotsystem.plots` | Shows all plots belonging to the specified player. |
| `/tpll <lat> <lon>` | `plotsystem.tpll` | Teleports you to a specific real-world coordinate (on a plot). |
| `/tutorial` | `plotsystem.tutorial` | Opens / starts the tutorial. |
| `/cancelchat` | `plotsystem.chatcancel` | Cancels the current chat input. |

---

## Plot Commands

Commands used to interact with plots.

> **Wildcard permission:** `plotsystem.plot.*`

| Command | Alias | Permission | Description |
| --- | --- | --- | --- |
| `/plot help` | — | `plotsystem.plot` | Lists all available plot commands. |
| `/plot links` | — | `plotsystem.plot.links` | Shows map links for the plot you are standing on (providers configurable via `map-links` in [config.yml](config.yml)). |
| `/plot teleport <ID>` | `/plot tp <ID>` | `plotsystem.plot.teleport` | Teleports you to the specified plot. |
| `/plot next` | `/p next` | `plotsystem.plot.next` | Reviewer helper: teleports to the next open plot in review-book order. See [Reviewer Commands](Reviewer-Commands). |
| `/plot submit` | `/plot submit <ID>` | `plotsystem.plot.submit` | Submits an unfinished plot for review. |
| `/plot abandon` | `/plot abandon <ID>` | `plotsystem.plot.abandon` | Abandons an unfinished plot (opens a confirmation menu). |
| `/plot feedback` | `/plot feedback <ID>` | `plotsystem.plot.feedback` | Shows review information for a plot, including points, toggle results, feedback, and reviewer. |
| `/plot invite <Accept/Reject>` | — | `plotsystem.plot.invite` | Accepts or rejects an incoming plot invitation. |
| `/plot undosubmit` | `/plot undoSubmit <ID>` | `plotsystem.plot.undosubmit` | Cancels the submission of a plot that has not yet been reviewed. |
| `/plot members` | — | `plotsystem.plot.members` | Opens the plot member management menu. |

---

## Notes

- Claim limits for **owned** plots are controlled by `max-owned-active-plots` / `count-unreviewed-owned-plots` in [config.yml](config.yml). Invited member slots are separate.
- Plot types / view modes (Focus, Inspiration, City Inspiration) are chosen in the Companion settings menu — see [Plot Types](Plot-Types).
- Menu buttons the player cannot use are hidden automatically.
