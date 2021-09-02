# Config
The lobby world, where all players are teleported to, whenever they join or leave a plot\
[default] -> Uses the default multiverse spawn world
```yaml
spawn-world: default
```

Keep updated about newer versions
```yaml
check-for-updates: true
```

Enable score requirement to restrict players to certain plot difficulties\
Prevents beginners from generating difficult plots
```yaml
enable-score-requirement: true
```

Enables special dev tools and features for development\
**NOTE:** Do not change if you do not know what you are doing
```yaml
dev-mode: false
```

## Database
Supported databases are MySQL and MariaDB\
If you use MySQL change `mariadb` in **url** to `mysql`
```yaml
database:
  url: jdbc:mariadb://adress:3306/
  dbname: plotsystem
  username: plotsystem
  password: minecraft
```

## Holograms (Extension)
Use holograms to show plot statistics in the spawn world\
**NOTE:** Requires the HolographicDisplays plugin to work
```yaml
holograms:
  # Displays the top 10 builders with the highest score
  score-leaderboard:
    enabled: false
    x: 0
    y: 0
    z: 0
  # Displays the top 10 players with the most completed plots
  plots-leaderboard:
    enabled: false
    x: 0
    y: 0
    z: 0
```

Switch hologram statistics between different time stamps\
[interval] -> default: 5 seconds
```yaml
display-options:
  interval: 5
  show-daily: false
  show-weekly: true
  show-monthly: true
  show-yearly: false
```

## Navigator
The command that the player will automatically execute when pressing the navigator item in the companion\
**NOTE:** Remove the "/" from whatever command you want to use
```yaml
navigator:
  item: NETHER_STAR
  name: Navigator
  description: Open the navigator menu
  command: navigator
```

## Formatting
```yaml
message-prefix: §7§l>>
info-colour: §a
error-colour: §c
```

# Commands Config
Allow /editplot on plots for reviewers\
**NOTE:** Reviewers will be able to modify plots
```yaml
editplot-enabled: false
```

Blocked commands for plot owner and plot members on plots
```yaml
blocked-commands-builders:
  - /cmd1
```

Allowed commands for plot visitors on plots (non plot owner and plot members)\
**NOTE:** All Plot-System commands are always allowed to use
```yaml
allowed-commands-non-builders:
  - /cmd1
```