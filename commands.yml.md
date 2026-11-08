Allow `/editplot` on plots for reviewers.

**NOTE:** Reviewers will be able to modify plots when this is enabled.

```yaml
editplot-enabled: true
```

Blocked commands for plot owner and plot members on plots:

```yaml
blocked-commands-builders:
  - /cmd1
```

> [!NOTE]
> `allowed-commands-non-builders` was removed. Plot System commands remain usable; other visitor command restrictions are no longer configured here.

`config-version` is currently `1.1` — do not change it manually.
