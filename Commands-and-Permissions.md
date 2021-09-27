The plugin only has 1 command, `/pl3xmap` with an alias of `/map`. This command and alias can be changed to your liking in `config.yml`. The command has many subcommands to perform specific actions.

---

`<>` marks a required param

`[]` marks an optional param

*Some optional params are required when used from console or commandblock.*

---

**cancelrender**:
```
/map cancelrender [world]
```

Permission: `pl3xmap.command.cancelrender`

This will stop any full or radius render that is currently running on the specified world.

Players can omit the world param to use their current world.

---

**confirm**:
```
/map confirm
```
This will confirm any potentially dangerous action. Right now it's only used for the `/map resetmap` command.

---

**fullrender**:
```
/map fullrender [world]
```

Permission: `pl3xmap.command.fullrender`

This will start a full render on the specified world. Regions will start rendering from the world's spawn point and spiral outward until all regions have been mapped.

Progress will be output in the server's console.

Players can omit the world param to use their current world.

---

**help**:
```
/map help [query]
```

This will show the interactive help menu. Insert a full command and subcommand as the query to learn more about it. Or just click through the interactive text.

---

**hide**:
```
/map hide [player]
```

Permission: `pl3xmap.command.hide`

Hides a player from the map.

Players can omit the player param to hide themselves.

---

**pauserender**:
```
/map pauserender <world>
```

Permission: `pl3xmap.command.pauserender`

This will pause any full/radius render in the specified world. Issue the command a second time to resume the render.

Players can omit the world param to use their current world.

---

**radiusrender**:
```
/map radiusrender <world> <radius> [center]
```

Permission: `pl3xmap.command.radiusrender`

This will start a radius render on the specified world. Regions will start rendering from the specified center point and spiral outward until all regions within the block radius from the center have been mapped.

Progress will be output in the server's console.

Players can omit the center param to use their current location as the center.

---

**reload**:
```
/map reload
```

Permission: `pl3xmap.command.reload`

This reloads the plugin's configuration files.

---

**resetmap**:
```
/map resetmap <world>
```

Permission: `pl3xmap.command.resetmap`

This reset the map for the specified world. This deletes _all_ map tiles for this world. This **cannot** be undone!

---

**show**:
```
/map show [player]
```

Permission: `pl3xmap.command.show`

Shows a player on the map.

Players can omit the player param to show themselves.
