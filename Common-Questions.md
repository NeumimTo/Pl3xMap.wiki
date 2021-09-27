Here are a list of common questions we've been asked, and the answers we give.

* [How do I disable/enable worlds?](#how-do-i-disableenable-worlds)
* [How do I change the name of the world in the sidebar?](#how-do-i-change-the-name-of-the-world-in-the-sidebar)
* [How do I disable/change the map link's embed data?](#how-do-i-disablechange-the-map-links-embed-data)
* [How do I edit the page's title in the browser tab?](#how-do-i-edit-the-pages-title-in-the-browser-tab)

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

Same thing as [How do I disable/enable worlds](#how-do-i-disableenable-worlds), use the per-world settings to override the `display_name` of the worlds.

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

## How do I disable/change the map link's embed data?

The embed data is just open graph meta tags in the main html document. You can edit these (or delete them) to your liking.

| ❗ **Important** ❗ |
| :---------------: |
| To prevent the plugin from overwriting any changes you make to the html/css/js files you _must_ disable `settings.web-directory.auto-update` |

Here is the default open graph meta tags to look for in `index.html`:

```html
    <meta name="description" content="Blazing fast live mapping solution for Paper and friends">
    <meta property="og:url" content="https://github.com/pl3xgaming/Pl3xMap">
    <meta property="og:type" content="website">
    <meta property="og:title" content="Pl3xMap">
    <meta property="og:description" content="Blazing fast live mapping solution for Paper and friends">
    <meta property="og:image" content="https://github.com/pl3xgaming/Pl3xMap/raw/master/plugin/src/main/resources/web/images/og.png">
    <meta name="twitter:card" content="summary_large_image">
    <meta property="twitter:domain" content="github.com/pl3xgaming/Pl3xMap">
    <meta property="twitter:url" content="https://github.com/pl3xgaming/Pl3xMap">
    <meta name="twitter:title" content="Pl3xMap">
    <meta name="twitter:description" content="Blazing fast live mapping solution for Paper and friends">
    <meta name="twitter:image" content="https://github.com/pl3xgaming/Pl3xMap/raw/master/plugin/src/main/resources/web/images/og.png">
```

---

## How do I edit the page's title in the browser tab?

This is easily editable in the locale files.

```yaml
ui:
  page-title: Pl3xMap - {world}
```

The `{world}` variable here is from the world's `display_name` in `config.yml`.
