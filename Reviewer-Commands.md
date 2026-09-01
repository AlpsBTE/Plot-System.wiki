# Reviewer Commands

Commands available to plot reviewers.

> **Permissions:**
>
> ```text
> plotsystem.review
> plotsystem.review.*
> ```

Individual reviewer commands generally use permissions based on their command name.

---

## Commands

| Command | Description |
| --- | --- |
| `/review` | Opens the review menu or the review menu for the current plot. |
| `/undoreview <ID>` | Reverts the review of the specified plot. |
| `/editfeedback <ID> <Text>` | Updates the feedback of the specified plot. |
| `/editplot` | Enables or disables reviewer build permissions on a plot. |

---

## Permissions

Reviewer access requires the base reviewer permission:

```text
plotsystem.review
```

To grant access to all reviewer commands, you can additionally use:

```text
plotsystem.review.*
```

> [!TIP]
> Wildcards can be used to grant access to all commands in a permission group without assigning each permission individually.