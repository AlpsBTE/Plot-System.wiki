# Configure Custom Items

The Plot System lets you customise almost every menu and hotspot item via `items.yml`.

Each entry has:

```yaml
companion-item:
  material: NETHER_STAR
  modelId: ''
```

`material` must be a Bukkit material name ([list](https://jd.papermc.io/paper/org/bukkit/inventory/ItemType.html#field-detail)), or a custom head (see below). `modelId` may be an empty string, an integer, or a string resource-pack model id.

## Custom heads

Set `material` to `head(<ID>)` to use a head from **HeadDatabase** and/or **HeadDB** (either soft-depend is enough):

```yaml
companion-item:
  material: head(26174)
  modelId: ''
```

## Custom model data

```yaml
companion-item:
  material: PAPER
  modelId: 'ui_companion'
```

```yaml
companion-item:
  material: PAPER
  modelId: 5001
```

## Item keys

Common keys (defaults ship in the jar):

| Key | Used for |
| --- | --- |
| `companion-item` | Companion hotbar item |
| `leaderboard-plot` / `leaderboard-score` | Leaderboard related items |
| `plot-unfinished` / `plot-unreviewed` / `plot-completed` | Plot status icons |
| `plot-type` / `plot-focus-mode` / `plot-city-inspiration-mode` | Plot type / view mode menu |
| `plot-slot-empty` / `plot-slot-filled` | Builder slot icons |
| `plot-submit` / `plot-undo-submit` / `plot-abandon` / `plot-teleport` | Plot action buttons (`plot-abandon` defaults to TNT) |
| `menu-error` / `menu-close` / `menu-back` / `menu-next` / `menu-add` / `menu-remove` | Generic menu chrome |
| `review-item` / `review-accuracy` / `review-block-palette` | Review 2.0 rating items |
| `review-toggle-optional` / `review-toggle-required` / `review-toggle-checked` | Toggle criteria icons |
| `review-point-zero` … `review-point-five` | Point selection wool |
| `review-submit` / `review-info` / `review-info-plot` / `review-feedback` / `review-score` | Review UI |
| `builder-utilities` / `filter-item` / `settings-item` / `random-plot-item` | Companion utilities |
| `difficulty-automatic` / `difficulty-easy` / `difficulty-medium` / `difficulty-hard` | Difficulty picker |
| `tutorial-item` / `language-item` | Tutorial & language buttons |

> [!NOTE]
> Old Review 1.0 keys such as `review-detailing`, `review-technique`, and `review-cancel` are gone. Use the Review 2.0 keys above.

`config-version` is currently `1.3` — do not change it manually.
