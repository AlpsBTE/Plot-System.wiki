# Before we begin - Requirements
You will need to have the following things for the Plot System to work:
- at least 1 Paper T+- Minecraft Server
- 1 separate Paper Minecraft Server - this is where the Plot System will run
- at least 1, ideally 2 MariaDB or MySQL Databases - One for the Plot System itself, and one for LangLibs

# Setting up the Plot System Server
We will firstly set up the server, where the main Plot System plugin will run.
This will be the place where your users will build the plots.
This server should be running vanilla [Paper](https://papermc.io/downloads/paper).

> [!WARNING]  
> The Plot System server can also just be a regular Hub but should not be a Terra server!

## Worlds Files Folder

We recommend setting a **specific world folder** to better organize your server's worlds. This practice helps manage multiple worlds more effectively and keeps your server directory tidy. You can follow the guide here: [Organizing Worlds in a Separate Folder](https://github.com/AlpsBTE/Plot-System/wiki/Organizing-Worlds-in-a-Separate-Folder)

> [!NOTE]
> This is not required for the plugin to function correctly

## Installing Dependencies
On your Plot System server, you will first need to install the following dependencies by downloading and moving them into the plugins folder:
* [Multiverse-Core](https://modrinth.com/plugin/multiverse-core/versions?c=release&l=paper)
  * [Multiverse-Inventories](https://modrinth.com/plugin/multiverse-inventories/versions?c=release&l=paper) - Recommended so the lobby world and plots have a diffrent inventory
* [FastAsyncWorldEdit](https://modrinth.com/plugin/fastasyncworldedit/versions?l=paper)
* [World Guard](https://modrinth.com/plugin/worldguard/versions?c=release&l=paper)
* [HeadDatabase](https://www.spigotmc.org/resources/head-database.14280/)
* [VoidGen](https://github.com/NicoNekoDev/VoidGen/releases)
* [LangLibs](https://github.com/Cinnazeyy/LangLibs/releases)
* [FancyNpc](https://modrinth.com/plugin/fancynpcs/versions?c=release&l=paper)
* [DecentHolograms](https://modrinth.com/plugin/decentholograms/versions?l=paper)
* [LangUI](https://github.com/Cinnazeyy/LangLibs/releases) - Recommended so you can switch languages via /language & plot-system companion button
* [FreedomChat](https://modrinth.com/plugin/freedomchat/versions) - Needed for the msg inputs

If any of the required dependencies are missing, an error like this will appear in the console:

```ps1
[12:58:17] [Server thread/ERROR]: [ModernPluginLoadingStrategy] Could not load 'plugins/.paper-remapped/PlotSystem-5.0.0.jar' in 'plugins/.paper-remapped'
org.bukkit.plugin.UnknownDependencyException: Unknown/missing dependency plugins: [Multiverse-Core, DecentHolograms]. Please download and install these plugins to run 'Plot-System'.
```

## Message Input

Currently we use Chat Message Input's for the Tutorial Calculating Height stage and for inputting the review text feedback (for that it's optional because you can also do it via /editfeedback). For that to work, player messages need to reach the backend/paper server. So be sure you proxy global chat plugin allow that.
For message input's to work you may need to install FreedomChat (or a simular plugin), also you have to set ``enforce-secure-profile`` in ``server.properties`` to false. Otherwise there may be issues.

## Configuring LangLibs

For the Plot System to properly run, you will need to set up LangLibs, a localisation plugin, first.

Run your server for the first time, which should create a LangLibs folder within your plugins directory with a config.yml File.

Simply fill out the database credentials for your MySQL or MariaDB language database.

> [!TIP]
> Optionally restart to see if LangLibs can successfully connect to the provided database.

## World Edit Region Protection
Currently we use [FAWE World Guard  Integration](https://intellectualsites.gitbook.io/fastasyncworldedit/customization/permissions#worldguard) - for it to work correctly, the players (visitors) need the permissions:
```yml
fawe.worldguard
fawe.permpack.basic
```
You may allow the permpack only on the plot server in plot worlds (via context) & also disable some of the permission nodes (``worldedit.clipboard.download`` + ``worldedit.schematic.share``). You can also use single worldedit perms. 
FAWE ``region-restrictions`` needs to be ``true``. 

> [!NOTE]
> This is not required for the plugin to function correctly
> From Time to time we have the issue that people cannot change block with world edit. We have not identified a pattern or where the issue is. 
> As a alternative you can use [WGEF](https://github.com/Zoriot/WorldGuardExtraFlags/releases).


## Installing the PlotSystem
Now you can install the latest version of the Plot System, which can be found [here](https://github.com/AlpsBTE/Plot-System/releases/latest).

## Configuring the PlotSystem
Next, the config must be configured.

Simply enter your URL and database credentials into the config.
```yml
database:
  url: jdbc:mariadb://adress:3306/
  dbname: plotsystem
  username: plotsystem
  password: minecraft
```

If you want to create a new SQL user for the Plot System or want to use an existing one, make sure it has the following permissions:
```SQL
SELECT, INSERT, UPDATE, DELETE, CREATE
```

or use command:
```SQL
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE ON plotsystem.* TO plotsystem@% WITH GRANT OPTION
```
which will grant all requiered permissions to the **plotsystem** user and the database with the name `plotsystem`.</br>
Otherwise feel free to just use an already existing user!

The database will then be automatically created with the name you entered on the `name` field, if it doesn't exist already!


> [!TIP]
> It is recommended, that you go through [the configuration wiki page](https://github.com/AlpsBTE/Plot-System/wiki/Configuration) and make sure that all the other smaller settings are correct as well.

## Setup Commands
Finally, you should be able to start the Plot System server without any issues!

Join the server and enter the following commands as an operator or with the `plotsystem.admin.pss.*` permission.

### Build Teams
Since v3.0 there is a Build Team table which allows multiple Build Teams to share a single Plot System instance. 

To see all relevant commands, enter `/pss buildteam`
 
To add a Build Team use the following command. The name can be your Build Team name, project name or whatever you want to use.
```
/pss buildteam add <Name>
```

> [!NOTE]
> This name is merely an internal identifier. It should therefore contain no spaces or special characters.
> This name won't be shown to the end user.
> <BuildTeam-ID is a auto generated id, starting with 1, find your id with ``/pss buildteam list``

> [!IMPORTANT]
> At least one Build Team always needs to be configured!

Build Teams allow you to manage city projects individualy by assigning reviewers. Every build team can have multiple city projects and reviewers assigned.
To add a reviewer use the following command.
```
/pss buildteam addreviewer <BuildTeam-ID> <Player-Name>
```
> [!NOTE]
> The player does not need to be online but has to have been on the sever at least once.

We will assign the city projects to the build team when creating the city projects themselves. Let's continue!

### Servers

Next we need to configure the underlying Terra Servers.
These are the servers where we will later set up the PlotSystem-Terra on.

Here we only need to configure the name of each server and the corresponding build team.
This name will later be needed for the PlotSystem-Terra to know, which plots will have to be pasted on which server.

For each Terra server that you use, enter the following command: 
```
/pss server add <Name> <BuildTeam-ID>
```
We recommend to use the same names as the ones in the Bungeecord config for simplicity and maintainability.

### Countries
Regardless if you are hosting a range of Countries or Canton/States/Regions, you should create a separate "Country" entry for each one of them.

To create a country enter the following: 
```
/pss country add <Code> <Continent> <Material> <CustomModelData?>
```
The code should be a [ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1) 2 letter code like "AT", "CH" or "LI" for Austria, Switzerland and Liechtenstein respectively

For the continent, you need to provide one of the following values
- `EU` for Europe
- `AS` for Asia
- `AF` for Africa
- `OC` for Oceania
- `SA` for South America
- `NA` for North America

The material is the item (e.g. NETHER_STAR) that will be displayed for this country in the companion menu.
If you want to use a HeadDatabase head instead of a simple material, you will need to set this to `head(<ID>)`.
For a head with the Liechtenstein flag for example, you would use `head(26174)`

Additionally, you also may define an optional custom model data integer or string. This is useful for when you are using custom resource packs.

> [!IMPORTANT]
> You need to have at least one Country set up, to create City Projects in it.

### City Projects
City Projects are the individual Cities/Towns/Places, that you want to create Plots for.

Create them like the following:
```
/pss city add <CityProject-Name> <Country-Code> <Server-Name> <BuildTeam-ID>
```

> [!NOTE]
> The CityProject-Name is merely an internal identifier. 
> It should therefore contain no spaces or special characters.
> This name won't be shown to the end user.

> [!IMPORTANT]
> You need to have at least one City Project configured, to create Plots.

### Toggle Review Criterias

You most likely want some toggle criterias too. You can add them via ``/pss buildteam commands (criteria, assigncriteria, removecriteria)``  
You can manage the criterias via ``/pss review``

To get all default criterias you can also use this sql statement, the second argument is your build team id:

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
Last but not least, you will need to hook up your Terra Server(s) to the Plot System.
FAWE is required on the Terra server. 

For this, we need to install the separate [Plot System Terra](https://github.com/AlpsBTE/Plot-System-Terra/releases) plugin on each Terra server.

Restart the Terra server to generate the Plot System Terra config files.

### Configuration

## Server name
Most importantly, you will need to configure the server name.
```yaml
server-name: ALPS-2
```
> [!IMPORTANT]
> These are the values which you have configured earlier when setting up the "Servers" with the PSS command! They must be same as configured.

## Communication with the Plot System
Depending on if you want the terra server to directly connect to the database or use a separate API instead, specify your data mode:
```yaml
# The data mode in which the plugin should run. Possible values: DATABASE, API
data-mode: DATABASE
```

If you chose API, configure the following:
```yaml
api:
  api-url: plot.yourdomain.com
  port: 8080
  api-key: ffffffff-ffff-ffff-ffff-ffffffffffff
```

Else configure the same database credentials as you did for the main Plot System plugin.