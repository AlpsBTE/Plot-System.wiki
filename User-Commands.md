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

---

## General Commands

| Command | Description |
| --- | --- |
| `/companion` | Opens the Companion menu. Displays city projects, lets you manage ongoing projects, and more. |
| `/plots` | Shows your plots. |
| `/plots <Player>` | Shows all plots belonging to the specified player. |
| `/tpll <lat> <lon>` | Teleports you to a specific real-world coordinate. |
| `/tutorial` | Opens the tutorial menu. |
| `/cancelchat` | Cancels the current chat input. |

### Special Permission

`/cancelchat` requires:

```text
plotsystem.chatcancel
```

---

## Plot Commands

Commands used to interact with plots.

> **Wildcard permission:** `plotsystem.plot.*`

| Command                      | Alias                   | Description                                                                    |
|------------------------------|-------------------------|--------------------------------------------------------------------------------|
| `/plot help`                 | —                       | Lists all available plot commands.                                             |
| `/plot links`                | —                       | Shows the links associated with the plot you are currently standing on.        |
| `/plot teleport <ID>`        | `/plot tp <ID>`         | Teleports you to the specified plot.                                           |
| `/plot next`                 | `/p next`               | Teleports reviewers to the next open plot in the review book.                  |
| `/plot submit`               | `/plot submit <ID>`     | Submits an unfinished plot for review.                                         |
| `/plot abandon`              | `/plot abandon <ID>`    | Abandons an unfinished plot.                                                   |
| `/plot feedback`             | `/plot feedback <ID>`   | Shows review information for a plot, including points, feedback, and reviewer. |
| `/plot invite <Accept/Deny>` | —                       | Accepts or denies an incoming plot invitation.                                 |
| `/plot undosubmit`           | `/plot undoSubmit <ID>` | Cancels the submission of a plot that has not yet been reviewed.               |
| `/plot members`              | —                       | Opens the plot member management menu.                                         |

---

## Permission Notes

Individual plot permissions follow the command name.

For example:

```text
/plot teleport
```

uses:

```text
plotsystem.plot.teleport
```

while:

```text
/plot submit
```

uses:

```text
plotsystem.plot.submit
```

Aliases inherit the permission of their main command.