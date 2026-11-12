# Troubleshooting

Follow all steps in the [Installation](https://github.com/AlpsBTE/Plot-System/wiki/Installation) guide and verify [Permissions](Permissions).

Known bugs: [open bug issues](https://github.com/AlpsBTE/Plot-System/issues?q=state%3Aopen%20label%3Abug).

Discord: @cinnazeyy, @r3tuxn & @zoriot — or open a GitHub issue.

## Common issues (v5+)

| Symptom | Check |
| --- | --- |
| Plugin fails to load | Hard deps present: LangLibs, FancyNpcs, FAWE, Multiverse-Core, DecentHolograms, WorldGuard |
| Plugin loads but wrong MC version | v5.3 needs Paper **26.1+** and LangLibs **1.6+** |
| Companion shows `undefined` | Missing `database.city-project.*` / `database.country.*` keys in language files |
| Reviewer commands denied / empty book | Player needs `plotsystem.review*` **and** `/pss buildteam addreviewer` |
| Chat input / tutorial height fails | FreedomChat (or similar) + `enforce-secure-profile=false` |
| Heads missing in menus | Install HeadDB and/or HeadDatabase |
| MariaDB auth plugin errors after upgrade | Use Plot System **v5.2.1+** (Connector/J service files fix) |
| Tutorial / activity timestamps off by hours | MC server and DB must share the same timezone (see [Installation](Installation)#configuring-the-plotsystem) |
| Disk filling with FAWE clipboards | Disable FAWE disk clipboard on the plot server |
| Leftover `P-` worlds after finishes | `/plotmaintenance cleanup <n> [--dry-run]` |
| CIM world broken / height drift | `/plotmaintenance cim …` or `/plotmaintenance repair <ID>` |
