# WORK IN PROGRESS

Your database credentials and JdbcURL
```yaml
database:
  url: jdbc:mariadb://adress:port/
  name: databasename
  username: user
  password: paswd
```

The path on your server, where all outline plot schematics are saved
```yaml
outlines-schematic-path: /home/container/plugins/AlpsBTE-PlotSystem/plots/
```

The lobby world name of the plot system.
```yaml
lobby-world: HUB
```

The spawn coordinates on the lobby world, where all users are teleported to, whenever they join or leave a plot
```yaml
spawn-point:
  x: 589.5
  y: 79.0625
  z: 497.5
  yaw: 45
  pitch: 0
```

Holograms that are placed on your Lobby server
ParkourLeaderboard is for using the LeakParkour plugin. Keep disabled unless you know what you are doing!
```yaml
holograms:
  ScoreLeaderboard:
    enabled: true
    x: 573.5
    y: 84.5
    z: 518.5
  ParkourLeaderboard:
    enabled: false
    x: 572.5
    y: 84.5
    z: 487.5
  EventHologram:
    enabled: false
    x: 541.5
    y: 85.0
    z: 545.5
  BuildsLeaderboard:
    enabled: true
    x: 568.5
    y: 84.5
    z: 513.5
```

The countries that will be asigned to your city projects
- head-id: This is the HeadDataBase ID of the head that you want to be displayed for this country/region
- finished-schematic-path: The path on your server, where all finished plot schematics of that country are saved. (for when you have multiple servers for different regions)
```yaml
countries:
    AT:
        head-id: 4397
        finished-schematic-path: /home/container/plugins/AlpsBTE-PlotSystem/plots/finishedPlots/
    CH:
        head-id: 32348
        finished-schematic-path: /home/container/plugins/AlpsBTE-PlotSystem/plots/finishedPlots/
    LI:
        head-id: 26174
        finished-schematic-path: /home/container/plugins/AlpsBTE-PlotSystem/plots/finishedPlots/
    IT:
        head-id: 21903
        finished-schematic-path: /home/container/plugins/AlpsBTE-PlotSystem/plots/finishedPlots/
```

The command that the player will automatically execute when pressing the navigator item in the companion.
_Note: just remove the "/" from whatever command you want to use. "/navigator" for example would just be "navigator"_
```yaml
navigator-command: navigator
```