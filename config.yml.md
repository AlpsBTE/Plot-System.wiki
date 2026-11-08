```yaml
dev-mode: false
```
Enable special dev tools and features for development
> [!Warning]
> Do not change if you do not know what you are doing
---

```yaml
spawn-world: default
```
The lobby world, where all players are teleported to, whenever they join or leave a plot
> [default] -> Uses the default multiverse spawn world
---

```yml
enable-score-requirement: true
```
Enable score requirement to restrict players to certain plot difficulties

Prevents beginners from generating difficult plots

---

```yml
max-owned-active-plots: 1
```
Maximum owned plots that count toward the claim limit at the same time (`1`–`3`).

Remaining builder slots can still be used when invited as a member on other players' plots.

Set to `3` to restore the previous behaviour (one owned plot per builder slot).

---

```yml
count-unreviewed-owned-plots: false
```
Whether submitted (`unreviewed`) owned plots count toward `max-owned-active-plots`.

- `false` → only unfinished plots count; after submit the player can claim another owned plot (useful for application servers that need multiple finished plots but only one in progress)
- `true` → unfinished and unreviewed both count (stricter; player must wait for review/accept/abandon)

---

```yml
inactivity-interval: 14
```
How many days of inactivity it will take before a claimed plot is automatically abandoned, -2 disables it

Abandonment is an eligibility/policy check (hourly). Plot System does **not** send scheduled inactivity warning notifications — those belong to integrations using the [API](API-and-Integrations).

---

```yml
rejected-inactivity-interval: -1
```
How many days of inactivity it will take before a rejected plots are automatically abandoned

Use -1 to use the normal inactivity-interval, -2 disables it

---

```yml
enable-group-support: true
```
Enable or disable the Group System, that allows users to invite other Builders as members of their plot, allowing them to build together.

> [!Note]
> Score will be split by all participating members

---

```yml
unfinished-reminder-interval: 20
```
After how many minutes a player receives a reminder to finish his plot.

Will be repeated every x minutes; It uses the unfinished-plots string, set it to -1 to disable

---

```yml
disable-city-inspiration-mode: false
```
Disable the City Inspiration Mode (Beta) CIM completely for new plots (Temporary Config Setting)

See [Plot Types](Plot-Types).

---

```yml
database:
  url: jdbc:mariadb://adress:3306/
  dbname: plotsystem
  username: plotsystem
  password: minecraft
  max-lifetime: 1800000 # 30 minutes
  connection-timeout: 30000 # 30 seconds
  keepalive-time: 120000 # 2 minutes
  maximum-pool-size: 10 # Maximum number of connections in the pool
```
> [!Note]
> Supported Databases: MariaDB & MySQL
---

```yml
holograms:
  # Displays the top 10 builders with the highest score
  score-leaderboard:
    sl-enable: false
    sl-x: 0
    sl-y: 0
    sl-z: 0
```
Leaderboards show top plot and build scores and are placed in the spawn world
> [!Note]
> Requires the DecentHolograms plugin to work
---

```yml
display-options:
  interval: 15
  show-daily: false
  show-weekly: true
  show-monthly: true
  show-yearly: false
  show-lifetime: false
```
Switch score-leaderboard between different time stamps
> [interval] -> default: 15 seconds
---

```yml
chat-format:
  info-prefix: '<dark_gray>[<gold>PS</gold>] » </dark_gray>'
  alert-prefix: '<dark_gray>[<gold>PS</gold>] » </dark_gray>'
```
Change this to modify the default info / alert prefix used by the PlotSystem

---

```yml
shortlink:
  enable: false
  apikey: yourapi-key
  host: https://your.shortlink.host
```
Shortlinks can be used for the plot links, providing an alternative to clicking on the chat links themselves.

---

```yml
# map-links:
#   links:
#     googleMaps:
#       enabled: true
#     googleEarth:
#       enabled: true
#     osm:
#       enabled: true
#     appleLookAround:
#       enabled: true
#     mapillary:
#       name: "Mapillary"
#       url-template: "https://www.mapillary.com/app/?lat={lat}&lng={lon}&z=18"
#       enabled: true
```
Optional overrides for map provider links shown when entering a plot / using `/plot links`.

Defaults (Google Maps, Google Earth, OSM, Apple Look Around) are built in. Uncomment `map-links` to disable a provider or add custom ones.

Supported placeholders in `url-template`: `{lat}`, `{lon}`.

Players can also click coordinates in chat to copy them.

---

```yml
tutorials:
  tutorial-enable: true
  beginner-tutorial:
    required: true
    # Only applies if 'required' is true
    start-on-first-join: false
  tutorial-npc-name: 'Bob'
  tutorial-npc-texture: '<base64>'
  tutorial-npc-signature: '<base64>'
  tutorial-chat-prefix: '<dark_gray>[<gold>Tutorial</gold>] » </dark_gray>'
```
Disable tutorials globally with `tutorial-enable`, or require the beginner tutorial before claiming plots with `beginner-tutorial.required`.

`start-on-first-join` only applies when the beginner tutorial is required. When `false` (default), new players are not auto-started into the tutorial on first join — they can still open it from the companion / `/tutorial`.

> [!NOTE]
> The old flat key `require-beginner-tutorial` was replaced by `beginner-tutorial.required` in v5.2.0. Migrate this **manually** in existing configs.

See [Tutorials](Tutorials).

---

## Removed since v4

These keys no longer exist and can be deleted from old configs:

| Key | Was used for |
| --- | --- |
| `check-for-updates` | Update checker |
| `sync-ftp-files.*` | FTP schematic sync |
| `holograms.plots-leaderboard.*` | Second hologram |
| `display-options.action-bar-enable` / `action-bar-radius` | Leaderboard action bar |

`config-version` is currently `4.5` — do not change it manually.
