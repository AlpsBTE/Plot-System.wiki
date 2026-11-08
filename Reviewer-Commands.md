# Reviewer Commands

Commands available to plot reviewers.

> **Permissions:**
>
> ```text
> plotsystem.review
> plotsystem.review.*
> ```

Reviewers must also be **assigned** to a build team with `/pss buildteam addreviewer`. Having the permission alone is not enough (admins with `plotsystem.admin` bypass the assignment check).

See [Review System](Review-System) for how ratings, toggles, and scores work.

---

## Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/review` | `plotsystem.review` | Opens the review book. With no args / while standing on a plot, opens the review UI for that plot when allowed. `/review <ID>` targets a specific plot. |
| `/plot next` | `plotsystem.plot.next` | Teleports to the next open plot in review-book order (unreviewed, then unfinished). From the lobby, goes to the first plot. Requires reviewer assignment (or admin). |
| `/undoreview <ID>` | `plotsystem.review.undoreview` | Reverts the review of the specified plot. |
| `/editfeedback <ID> <Text>` | `plotsystem.review.editfeedback` | Updates the feedback of the specified plot. |
| `/editplot` | `plotsystem.review.editplot` | Enables or disables reviewer build permissions on a plot (also gated by `editplot-enabled` in [commands.yml](commands.yml)). |
| `/setdifficulty <ID> <Difficulty>` | `plotsystem.review.setdifficulty` | Changes a plot's difficulty (`easy`, `medium`, or `hard`). Can also be used as `/setdifficulty <Difficulty>` while standing on a plot. |

---

## Review UX notes

- While reviewing, the plot outline is shown with particles.
- Previous rejection info is shown when re-reviewing a plot.
- If feedback is left empty on submit, the previous feedback is retained when available.
- Checked / unchecked toggle criteria are visible to builders in `/plot feedback`.

---

## Permissions

```text
plotsystem.review
plotsystem.review.*
```

> [!TIP]
> Wildcards can be used to grant access to all commands in a permission group without assigning each permission individually.

Full matrix: [Permissions](Permissions).
