```yaml
# this is for internal use - do not change it!
config-version: 1

# global settings which apply across the entire plugin/server
settings:

  # set which language file to use. only english is supplied,
  # but you can add your own (PRs welcome)
  language-file: lang-en.yml

  # output extra information to console (can be spammy)
  debug-mode: false

  # the internal web server settings
  internal-webserver:

    # set to true to use the internal web server.
    # set to false if you want to run your own
    # external web server
    enabled: true

    # the ip the internal web server will bind to
    # (leave this alone if you don't know what it does)
    bind: 0.0.0.0

    # the port the internal web server will bind to
    port: 8080

  # Here you have the ability to override any block's color
  color-overrides:

    # This is a default override for mycelium that matches the
    # in-game color more
    minecraft:mycelium: '#6F6265'

    # This is an example on how to _not_ override a block's color.
    # Omitting the block from this list also works.
    minecraft:dirt: none

  # Control the quality of the tile images
  image-quality:

    # The compression of the PNG tile images (0.0 to favor no
    # compression, 1.0 to favor compression). Compression may
    # or may not slow down renders a bit.
    compress-images: 0.0

  # web directory settings (where all the public files go)
  web-directory:

    # the path where the public web directory is
    # relative paths are from the plugin directory
    # absolute paths will work here, too
    path: web

    # should the plugin overwrite all the public web files when
    # the plugin starts up set to false if you want to edit the
    # files by hand, but be warned you will have to keep the
    # files updated yourself when internal changes happen
    auto-update: true

  # Edit the commands and aliases registered by this plugin
  commands:

    # The main command used
    main-command-label: pl3xmap

    # List of aliases to the main command
    main-command-aliases:
    - map

  # global UI settings
  ui:

    # the title of the web page
    # variable {world} will be replaced with the world's
    # display_name set below in the world-settings section
    title: Pl3xMap - {world}

    # show the coordinates box on the map
    coordinates: true

    # show the link box on the map
    link: true

    # sidebar controls. possible values are:
    # pinned - default to pulled out and pinned
    # unpinned - default to pushed in and unpinned
    # hide - default to pushed in and hide the pin button
    sidebar: pinned

# per-world map settings
world-settings:

  # default settings to be applied to all loaded worlds
  default:

    # settings for the map of this world
    map:

      # is the map enabled for this world
      enabled: true

      # the world's display name
      # the variable {world} will be replaced by the real name
      # of the world
      display_name: '{world}'

      # This number of JVM threads to use for rendering
      # (this is _not_ the same as cpu threads/cores)
      max-render-threads: 8

      # The background-render where automatic updates are
      # performed from triggered events
      background-render:

        # Enable this feature.
        enabled: true

        # The maximum amount of chunks to render from the queue at
        # time. Setting this too high may cause lag on your main
        # thread if the queue gets too large
        max-chunks-per-interval: 1024

        # How often to check the queue for any chunks needing updates
        interval-seconds: 15

        # This number of JVM threads to use for background rendering
        # (this is _not_ the same as cpu threads/cores)
        max-render-threads: 8

      # biome specific settings
      biomes:

        # should biomes be rendered on the map
        enabled: true

        # should biome grass/foliage blend together (like in game)
        # possible values are 0 - 15
        # 0 will disable this feature
        blend-biomes: 4

      # lava specific settings
      lava:

        # should lava render checkerboard pattern for depth
        checkerboard: true

      # water settings
      water:

        # should water be translucent (see through)
        clear-depth: true

        # should water render checkerboard pattern for depth
        checkerboard: true

      # zoom settings
      zoom:

        # the maximum zoom level
        # (it is advised to make this the default zoom level)
        maximum: 3

        # the default zoom level
        # (where original tiles will be drawn)
        default: 3

        # extra zoom in levels beyond default
        extra: 2

    # player tracker settings
    player-tracker:

      # show players on the map
      enabled: true

      # show the toggle for player tracker in the layers menu
      show-toggle: true

      # nameplate settings on player markers
      nameplate:

        # show nameplate on player markers
        enabled: true

        # show player heads in nameplates
        show-head: true

        # The url where player heads are fetched from
        # valid variables are {uuid} and {name}
        heads-url: https://mc-heads.net/avatar/{uuid}/16

      # player hide settings
      hide:

        # hide invisible players (potion)
        invisible: true

        # hide players in spectator gamemode
        spectators: true

```