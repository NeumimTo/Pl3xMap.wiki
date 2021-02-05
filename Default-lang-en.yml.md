This is the default language file shipped with the plugin. You can edit this file directly, or copy it to a new file to make your own edits. You can specify which file to use in `config.yml`

```yaml
render-in-progress: <red>A render is already in progress on <world>
render-not-in-progress: <red>No renders running for <world>
cancelled-render: <green>Render cancelled for <world>
successfully-reset-map: <green>Successfully reset map for <world>
paused-renders: <green>Paused renders for <world>
unpaused-renders: <green>Unpaused renders for <world>
click-for-help: Click for help
plugin-reloaded: <green><name> v<version> reloaded
command:
  prefix: '<white>[<gradient:#C028FF:#5B00FF>Pl3xMap</gradient>]</white> '
  message:
    console-must-specify-player: <red>You must specify a target player when running
      this command from console
    console-must-specify-world: <red>No player found for input '<input>'
    player-not-found-for-input: <red>You must specify the world when running this
      command from console
    no-such-world: <red>No such world '<world>'
    map-not-enabled-for-world: <red>Map is not enabled for world '<world>'
    confirmation-required: <red>Confirmation required. Confirm using /<command> confirm.
    no-pending-commands: <red>You don't have any pending commands.
  description:
    help: Get help for Pl3xmap commands
    resetmap: Resets the map of a specified world
    confirm: Confirm a pending command
    reload: Reloads the plugin
    full-render: Starts a full render for the specified world
    cancel-render: Cancels a render for the specified world
    pause-render: Pauses all renders for the specified world
    radius-render: Starts a radius render
    hide: Hide a player from the map view
    show: Show a player on the map view
  argument:
    optional-world: Defaults to the players current world if not provided
    optional-center: Defaults to (<white>0<gray>,</gray> 0</white>) if unspecified
    optional-player: Defaults to the executing player if unspecified (console must
      specify a player)
    help-query: Help Query
  hide:
    already-hidden: <red><player> is already hidden from map
    hidden: <green><player> is now hidden from map
  show:
    not-hidden: <red><player> is not hidden from map
    shown: <green><player> is no longer hidden from map
log:
  started-full-render: <dark_aqua>Started full map render for <yellow><world>
  started-radius-render: <dark_aqua>Started radius map render for <yellow><world>
  scanning-region-files: <yellow>Scanning region files...
  found-total-region-files: <green>Found <gray><total> <green>region files
  finished-rendering: <dark_aqua>Finished rendering map for <yellow><world>
  cancelled-rendering: <dark_aqua>Rendering map for <yellow><world> <dark_aqua>has
    been interrupted
  resumed-rendering: <dark_aqua>Rendering map for <yellow><world> <dark_aqua>has been
    resumed
  scanning-region-progress: 'Render progress for world: <world>, <current_chunks>/<total_chunks>
    chunks (<percent>), Elapsed: <elapsed>, ETA: <eta>, Rate: <rate>cps'
  scanning-region-progress-with-regions: 'Render progress for world: <world>, <current_regions>/<total_regions>
    regions, <current_chunks>/<total_chunks> chunks (<percent>), Elapsed: <elapsed>,
    ETA: <eta>, Rate: <rate>cps'
  internal-web-disabled: <green>Internal webserver is disabled in config.yml
  internal-web-started: <green>Internal webserver running on <bind>:<port>
  internal-web-stopped: <green>Internal webserver stopped
  internal-web-start-error: Internal webserver could not start
  could-not-create-directory: Could not create directory! {path}
  could-not-save-region: Could not save map for region {x},{z}
  internal-web-not-running: An error occurred with the internal webserver

```