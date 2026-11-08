# Libraries & APIs

Dependencies and libraries used by Plot System. For install steps and version mins, see [Installation](Installation). For the public integration API, see [API & Integrations](API-and-Integrations).

## Hard dependencies (runtime plugins)

Required on the Plot System server (`plugin.yml` `depend`):

| Name | Link |
| --- | --- |
| LangLibs | [AlpsBTE/LangLibs](https://github.com/AlpsBTE/LangLibs) |
| FancyNpcs | [FancyMcPlugins/FancyNpcs](https://github.com/FancyMcPlugins/FancyNpcs) |
| FastAsyncWorldEdit (FAWE) | [IntellectualSites/FastAsyncWorldEdit](https://github.com/IntellectualSites/FastAsyncWorldEdit) |
| Multiverse-Core | [Multiverse/Multiverse-Core](https://github.com/Multiverse/Multiverse-Core) |
| DecentHolograms | [DecentSoftware-eu/DecentHolograms](https://github.com/DecentSoftware-eu/DecentHolograms) |
| WorldGuard | [EngineHub/WorldGuard](https://github.com/EngineHub/WorldGuard) |

Server platform: [Paper](https://github.com/PaperMC/Paper) (see version matrix on Installation).

## Soft dependencies (optional plugins)

| Name | Link | Used for |
| --- | --- | --- |
| HeadDB | [Modrinth](https://modrinth.com/plugin/headdb) | `head(<ID>)` menu / country items |
| HeadDatabase | [Spigot](https://www.spigotmc.org/resources/head-database.14280/) / [API](https://github.com/Arcaniax-Development/HeadDatabase-API) | Same as HeadDB (either is enough) |
| ParticleNativeAPI | [Fierioziy/ParticleNativeAPI](https://github.com/Fierioziy/ParticleNativeAPI) | Particles (e.g. review outline) |
| WorldGuardExtraFlags | [Modrinth](https://modrinth.com/plugin/worldguard-extraflags-plus) | Optional WG/FAWE region workaround |

Also commonly used alongside Plot System (not soft-depends): **LangUI** (with LangLibs), **Multiverse-Inventories**, **FreedomChat** (chat input to the backend).

## Bundled / compile libraries

Shaded or compile-only libraries used in the project:

| Name | Link |
| --- | --- |
| AlpsLib | [AlpsBTE/Alps-Lib](https://github.com/AlpsBTE/Alps-Lib) |
| Canvas | [AlpsBTE/Canvas](https://github.com/AlpsBTE/Canvas) |
| MariaDB Connector/J | [MariaDB](https://mariadb.com/kb/en/about-mariadb-connector-j/) |
| HikariCP | [brettwooldridge/HikariCP](https://github.com/brettwooldridge/HikariCP) |
| plot-system-api | Published to [mvn.alps-bte.com](https://mvn.alps-bte.com/repository/alps-bte/) — see [API & Integrations](API-and-Integrations) |
