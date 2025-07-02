# How to upgrade from v4 to v5?

This guide will help you to upgrade from v4.x to v5.x.

## Upgrade Plot-System

Download the latest version of the Plot-System from [PlotSystem Releases](https://github.com/AlpsBTE/Plot-System/releases).  
You also need to download the latest version of [LangLibs Paper](https://github.com/Cinnazeyy/LangLibs/releases) & recommended also LangUI.
You can also download the [migration plugin](https://github.com/AlpsBTE/PS-Migration-Plugin/), which we will need anyways for full migration.
Place the downloaded plugins in your `plugins` folder and start your server.

## Migrate your database via Migration Tool

Download the [migration tool](https://github.com/AlpsBTE/PS-Migration-Tool/releases),
you also have to download the appsettings.json file from the [migration tool repository](https://raw.githubusercontent.com/AlpsBTE/PS-Migration-Tool/refs/heads/main/PS-Migration-Tool/appsettings.json). 
Place the appsettings.json file in the same folder as the migration tool.
Put in your database details in the appsettings.json file and run the migration tool.
If you see any errors, please report them to our issue tracker or to R3tuxn, Cinnazeyy or Zoriot on Discord.

## Migrate your plots via Migration Plugin

Fill in the database details in the `config.yml` of the migration plugin and start your server.
Then run the `/migrateplots` command in-game.

## Migrate your city & country names

You can use the `/generatecitylang` command to migrate your city names, it will generate a ``languageSection.txt`` file, where you can just copy it in the default language (en_GB).
You have to add all the country names manually, as we don't have a list of all country names / mappings.
When its showing ``undefined`` in the companion menue, you know you forgot the transdlation for that. 
You can look that up in the [Translation](Translation) section of the wiki too.

## Remove migration stuff
After you migrated your plots, you can remove the migration plugin and the migration tool.

Update PS-T to the latest version, if you haven't done it already.
Needs latest version of LangLibs too.

## After some time (like a year or so)

Remove the old database tables, which are not needed anymore & also clean up the schematics folder. 
