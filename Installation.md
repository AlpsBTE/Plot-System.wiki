# Before we begin - Requirements

You will need:
- at least 1 Terra+- Minecraft Server
- 1 separate Paper Minecraft Server — this is where the Plot System will run
- at least 1, ideally 2 MariaDB or MySQL Databases — one for Plot System, one for LangLibs

## Version matrix

| Plot System | Paper (plot server) | LangLibs | Notes |
| --- | --- | --- | --- |
| v5.0.x – v5.1.2 | 1.21.x | 1.5+ | Multiverse 5+, FancyNpcs 2.4.3+ |
| v5.2.x | 26.1+ | 1.6+ | World-gen rework; HeadDB optional |
| **v5.3.0+** | **26.1+** | **1.6+** | **Recommended** — integration API, claim limits, `/plotmaintenance`, reviewer QoL |

Always use matching Plot-System-Terra for your Plot System major version.

# Setting up the Plot System Server

We will firstly set up the server where the main Plot System plugin will run.
This is where users build plots. It should run vanilla [Paper](https://papermc.io/downloads/paper).

> [!WARNING]  
> The Plot System server can also just be a regular Hub but should not be a Terra server!

## Installing Dependencies

Hard dependencies (missing any prevents Plot System from loading):

* [Multiverse-Core](https://modrinth.com/plugin/multiverse-core/versions?c=release&l=paper) (5+)
  * [Multiverse-Inventories](https://modrinth.com/plugin/multiverse-inventories/versions?c=release&l=paper) — recommended so lobby and plots have different inventories
* [FastAsyncWorldEdit](https://modrinth.com/plugin/fastasyncworldedit/versions?l=paper)
* [WorldGuard](https://modrinth.com/plugin/worldguard/versions?c=release&l=paper)
* [LangLibs](https://github.com/AlpsBTE/LangLibs/releases) (see version matrix)
* [FancyNpcs](https://modrinth.com/plugin/fancynpcs/versions?c=release&l=paper) (2.4.3+)
* [DecentHolograms](https://modrinth.com/plugin/decentholograms/versions?l=paper)

Soft / recommended:

* [HeadDB](https://modrinth.com/plugin/headdb) **and/or** [HeadDatabase](https://www.spigotmc.org/resources/head-database.14280/) — for `head(<ID>)` items in menus / countries (either works)
* [LangUI](https://github.com/AlpsBTE/LangLibs/releases) — language switcher via `/language` & companion button
* [WorldGuardExtraFlags](https://modrinth.com/plugin/worldguard-extraflags-plus) — optional alternative when FAWE/WG region issues appear

> [!NOTE]
> **VoidGen is no longer required.** Plot System uses a built-in empty/skeleton chunk generator for plot and CIM worlds.

If a hard dependency is missing, the console shows something like:

```ps1
[12:58:17] [Server thread/ERROR]: [ModernPluginLoadingStrategy] Could not load 'plugins/.paper-remapped/PlotSystem-5.0.0.jar' in 'plugins/.paper-remapped'
org.bukkit.plugin.UnknownDependencyException: Unknown/missing dependency plugins: [Multiverse-Core, DecentHolograms]. Please download and install these plugins to run 'Plot-System'.
```

## Message Input

Chat message input is used for the tutorial height stage and optional review feedback typing (you can also use `/editfeedback`). Player messages must reach the Paper server — make sure your proxy global-chat plugin allows that.

## Configuring LangLibs

Run the server once so LangLibs creates its folder and `config.yml`, then fill in the language database credentials.

> [!TIP]
> Optionally restart to confirm LangLibs connects successfully.

## World Edit Region Protection

We use [FAWE WorldGuard Integration](https://intellectualsites.gitbook.io/fastasyncworldedit/customization/permissions#worldguard). Players need:

```yml
fawe.worldguard
fawe.permpack.basic
```

You may scope the permpack to the plot server / plot worlds and disable sensitive nodes (`worldedit.clipboard.download`, `worldedit.schematic.share`). FAWE `region-restrictions` must be `true`.

Prefer disabling FAWE's disk clipboard on the plot server to avoid storage blow-ups with large pastes.

> [!NOTE]
> This is not required for the plugin to function correctly.
> From time to time we have the issue that people cannot change blocks with WorldEdit. As an alternative you can use [WGEF+](https://modrinth.com/plugin/worldguard-extraflags-plus).

## Installing the PlotSystem

Install the latest Plot System from [Releases](https://github.com/AlpsBTE/Plot-System/releases).

## Configuring the PlotSystem

Enter your URL and database credentials:

```yml
database:
  url: jdbc:mariadb://adress:3306/
  dbname: plotsystem
  username: plotsystem
  password: minecraft
  max-lifetime: 1800000
  connection-timeout: 30000
  keepalive-time: 120000
  maximum-pool-size: 10
```

SQL user permissions:

```SQL
SELECT, INSERT, UPDATE, DELETE, CREATE
```

or:

```SQL
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE ON plotsystem.* TO plotsystem@% WITH GRANT OPTION
```

The database is created automatically if it does not exist.

> [!IMPORTANT]
> Keep the **Minecraft server and the database on the same timezone**. Plot System writes some timestamps from the JVM (`LocalDateTime.now()`), while MariaDB/MySQL may fill others with `CURRENT_TIMESTAMP` in the DB’s timezone. If those clocks disagree (common when the DB runs in Docker on UTC and the game server uses local time), tutorial / activity dates can be offset by hours.
>
> **Docker DB:** set `TZ` on the container (compose `environment: TZ: Europe/Vienna`, or `-e TZ=Europe/Vienna`), or mount `/etc/localtime`.
>
> **Host / JVM:** use the same zone on the OS (`timedatectl`) or start Java with `-Duser.timezone=Europe/Vienna`.

> [!TIP]
> Go through [config.yml](https://github.com/AlpsBTE/Plot-System/wiki/config.yml) and related config pages (`commands.yml`, `items.yml`) and verify the smaller settings.

## Setup Commands

Start the Plot System server, join as an operator (or with `plotsystem.admin.pss.*`), then configure:

### Build Teams

Since v3.0 there is a Build Team table which allows multiple Build Teams to share a single Plot System instance.

```
/pss buildteam add <Name>
```

> [!NOTE]
> This name is an internal identifier (no spaces/special characters). It is not shown to end users. Find the auto-generated ID with `/pss buildteam list`.

> [!IMPORTANT]
> At least one Build Team always needs to be configured!

Assign reviewers:

```
/pss buildteam addreviewer <BuildTeam-ID> <Player-Name>
```

> [!NOTE]
> The player does not need to be online but must have joined the server at least once. Reviewer **permissions** alone are not enough — see [Permissions](Permissions).

### Servers

Configure each Terra server name (match BungeeCord names when possible):

```
/pss server add <Name> <BuildTeam-ID>
```

### Countries

```
/pss country add <Code> <Continent> <Material> <CustomModelData?>
```

Use an [ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1) code. Continents: `EU`, `AS`, `AF`, `OC`, `SA`, `NA`.

Material can be a Bukkit material or `head(<ID>)` (HeadDB / HeadDatabase). Display names go in language files — [Translation](Translation).

> [!IMPORTANT]
> You need at least one Country before creating City Projects.

### City Projects

```
/pss city add <CityProject-Name> <Country-Code> <Server-Name> <BuildTeam-ID>
```

> [!NOTE]
> CityProject-Name is an internal ID (no spaces/special characters). Player-facing name/description are translated.

> [!IMPORTANT]
> You need at least one City Project to create plots.

### Toggle Review Criteria

Add/manage criteria with `/pss review` and assign them per team with `/pss buildteam assigncriteria` / `removecriteria`. See [Review System](Review-System).

Default criteria seed (replace `1` with your build team id):

```sql
INSERT INTO build_team_uses_toggle_criteria (criteria_name, build_team_id) VALUES
('built_on_outlines', 1),
('correct_amount_windows_doors', 1),
('correct_facade_colour', 1),
('correct_height', 1),
('correct_roof_colour', 1),
('correct_roof_shape', 1),
('correct_window_type', 1),
('windows_blacked_out', 1);
```

# Setting up the Terra servers

Install [Plot System Terra](https://github.com/AlpsBTE/Plot-System-Terra/releases) on each Terra server (FAWE required). Restart to generate configs.

### Server name

```yaml
server-name: ALPS-2
```

> [!IMPORTANT]
> Must match the name configured with `/pss server add`.

### Communication with the Plot System

```yaml
# Possible values: DATABASE, API
data-mode: DATABASE
```

If `API`:

```yaml
api:
  api-url: plot.yourdomain.com
  port: 8080
  api-key: ffffffff-ffff-ffff-ffff-ffffffffffff
```

Else use the same database credentials as the main Plot System plugin.
