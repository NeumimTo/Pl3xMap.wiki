Here are a list of common questions we've been asked, and the answers we give.

---

* [How do I disable/enable worlds?](#how-do-i-disableenable-worlds)
* [How do I change the name of the world in the sidebar?](#how-do-i-change-the-name-of-the-world-in-the-sidebar)

---

## How do I disable/enable worlds?

The config.yml is setup with per-world settings, just like spigot/paper/purpur's configs are. In the `world-settings` you will add in any world specific settings you'd like to override from `default`.

For example, to disable the nether and end worlds you can do this:

```yaml
world-settings:
  default:
    map:
      enabled: true
  world_nether:
    map:
      enabled: false
  world_the_end:
    map:
      enabled: false
```

This will enable _all_ worlds by default, then explicitly disable the nether and end worlds. This is for if you have many worlds and want most of them enabled.

Another option would be:

```yaml
world-settings:
  default:
    map:
      enabled: false
  world:
    map:
      enabled: true
```

This simply disables _all_ worlds by default, then explicitly enables only the main world. Sometimes this is the easier choice if you have many worlds but only want a few enabled.

---

## How do I change the name of the world in the sidebar?

Same thing as [How do I disable/enable worlds](https://github.com/pl3xgaming/Pl3xMap/wiki/Common-Questions#how-do-i-disableenable-worlds), use the per-world settings to override the `display_name` of the worlds.

```yaml
world-settings:
  default:
    map:
      display_name: {world}
  world:
    map:
      display_name: Overworld
  world_nether:
    map:
      display_name: Nether
  world_the_end:
    map:
      display_name: The End
```

Here, the `{world}` is a variable that gets replaced with the world's _real_ name. For a lot of people, this is undesirable because of the capitalization and underscores. So just override each world with your own display name.

---