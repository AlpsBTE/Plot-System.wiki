Download & Installation
download jar
(https://github.com/AlpsBTE/Plot-System/releases)

download spigot server 1.12.X or use your own
setup spigot server
(https://getbukkit.org/get/Fpt2yFn7HRTrot5uE1b8NFWtpQlYITgK)

move plugin and dependencies into plugins folder

dependencies:
* [Multiverse-Core (>V2.5.0)](https://dev.bukkit.org/projects/multiverse-core/files/2428161)
* [WorldEdit (>V6.1.9)](https://dev.bukkit.org/projects/worldedit/files/2597538)
* [World Guard (V6.2.2)](https://dev.bukkit.org/projects/worldguard/files/2610618)
* [FastAsyncWorldEdit](https://ci.athion.net/job/FastAsyncWorldEdit/lastSuccessfulBuild/artifact/target/FastAsyncWorldEdit-bukkit-21.03.26-b67f782-1287-22.3.10.jar)
* HeadDatabase
* VoidGen (V2.0)

if any dependencies are missing, an error like this will appear

```cmd
[00:27:58 INFO]: [Plot-System] Enabling Plot-System v1.2
[00:27:58 INFO]: ------------------ Plot-System V1.2 ------------------
[00:27:58 INFO]: Starting plugin...
[00:27:58 INFO]:
[00:27:58 INFO]: [X] Could not load required dependencies.
[00:27:58 INFO]: Missing Dependencies:
[00:27:58 INFO]:  - Multiverse-Core (V2.5.0)
[00:27:58 INFO]:  - WorldEdit (V6.1.9)
[00:27:58 INFO]:  - WorldGuard (V6.2.2)
[00:27:58 INFO]:  - FastAsyncWorldEdit (FAWE)
[00:27:58 INFO]:  - HeadDatabase
[00:27:58 INFO]:  - VoidGen (V2.0)
[00:27:58 INFO]: [Plot-System] Disabling Plot-System v1.2
[00:27:58 INFO]:
[00:27:58 INFO]: Disabling plugin...
[00:27:58 INFO]: ------------------------------------------------------
```

next, the config must be configured

enter your database config

setup database

if you can create a new sql user for the plot system, otherwise use root
permissions needed
SELECT, INSERT, UPDATE, DELETE, CREATE

or use command:
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE ON plotsystem_test.* TO plotsystem@% WITH GRANT OPTION

url field replace address
the database is created automatically



# pss commands
either use ftp to communicate terra <=> plot server or use just place the files directly into the given directory (for example: use symbolic links if its on the same machine / vps)
if you use ftp, use at least one ftp config (see commands)
/pss ftp add
then set path /pss ftp setpath

then add a server (preferably use bungee server name)

then create a country
then create a city project

dont create a plot with a vanilla client atm