# Configure Custom Items
The plotsystem allows you to customise almost every single item that you see.
So for example if you want to change the item for the Companion, which on default is a `NETHER_STAR`, you can do so with the `items.yml`.

Default for the companion item:
```yaml
companion-item:
  material: NETHER_STAR
  modelId: ''
```

Suppose we want to change the companion item to be a `TOTEM_OF_UNDYING`, we would configure the `companion-item` entry as such:
```yaml
companion-item:
  material: TOTEM_OF_UNDYING
  modelId: ''
```

> [!NOTE]
> The name for the material needs to match a bukkit material name. A list of all possible values can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

## Custom heads
You can also use a custom player head using a [HeadDatabase](https://minecraft-heads.com/) ID.

For this you need to set the material entry to be `head(<ID>)` where `<ID>` would be replaced with your ID of course.

```yaml
companion-item:
  material: head(26174)
  modelId: ''
```

## Custom Model Data
The PlotSystem also allows defining a custom model data ID or String. This is useful for custom resource packs.

Example with a string:
```yaml
companion-item:
  material: PAPER
  modelId: 'ui_companion'
```

Example with a classic integer ID:
```yaml
companion-item:
  material: PAPER
  modelId: 5001
```
