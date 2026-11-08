# Translation System

Use [Crowdin](https://crowdin.com/project/alps-bte-plot-system) for general plugin translations.

Language files live in the plugin `lang` folder as **YAML** (e.g. `en_GB.yml`). Bundled languages currently include among others: `cs_CZ`, `da_DK`, `de_DE`, `en_GB`, `es_ES`, `fr_FR`, `he_IL`, `hu_HU`, `it_IT`, `ko_KR`, `nl_NL`, `pl_PL`, `pt_PT`, `ro_RO`, `ru_RU`, `sk_SK`, `zh_CN`, `zh_TW`.

To add a new language, copy `en_GB.yml`, rename it to your locale code, translate it, and open a PR (or send it to the team). New locales also need a small code registration change.

## Translate City & Country Names

Since Plot System v5, city and country display strings are **not** stored in the database. Put them in the `database` section of your language files. If you do not need per-language city names, adding them only to `en_GB.yml` is enough.

When the companion shows `undefined`, a translation key is missing.

### Cities

```yml
  city-project:
    linz:
      name: 'Linz'
      description: 'A city in Austria, known for its beautiful architecture and rich history.'
```

### Countries

```yml
  country:
    AT:
      name: 'Austria'
```

### Full example (toggle-criteria keys are generated / seeded by the plugin)

```yml
# -----------------------------------------------------
# | Database
# -----------------------------------------------------
database:
  city-project:
    linz:
      name: 'Linz'
      description: 'A city in Austria, known for its beautiful architecture and rich history.'
  country:
    AT:
      name: 'Austria'
    CH:
      name: 'Switzerland'
    LI:
      name: 'Liechtenstein'
  difficulty:
    easy:
      name: 'Easy'
    medium:
      name: 'Medium'
    hard:
      name: 'Hard'
  status:
    unclaimed:
      name: 'Unclaimed'
    unfinished:
      name: 'Unfinished'
    unreviewed:
      name: 'Unreviewed'
    completed:
      name: 'Completed'
  toggle-criteria:
    built_on_outlines: 'Built on outlines'
    correct_height: 'Correct building height'
    correct_facade_colour: 'Correct building colour'
    correct_roof_colour: 'Correct roof colour'
    correct_roof_shape: 'Correct roof shape'
    correct_amount_windows_doors: 'Correct amount of windows and doors'
    correct_window_type: 'Correct window types'
    windows_blacked_out: 'All windows blacked out'
```
