- important notes regarding this implementation:

  - windowed mode is still restricted to a specific set of officially-supported vertical resolutions (see [known issues & limitations](https://github.com/Lailloken/Lailloken-UI/wiki/Known-Issues-&-Limitations))

  -  screen-captures and -calibrations are tied to the vertical resolution, so decide which one you'll use and don't change it at a later point (the captured data can only be used at that specific vertical resolution)

  - some features may need to be optimized retroactively to facilitate usage, so please report anything that behaves unexpectedly
<br>

- the script will read the current window-settings from PoE's config-file

  - if it can't find the file, it will ask you to locate it (this should not happen, but I implemented this just to be safe)

  - whenever you change window-settings in the game, make 100% sure to click 'save', then restart the script
<br>

- I have tried to accomodate as many different ways of using windowed-mode as possible (any resolution mentioned below refers to the resolution that is selected from the in-game options menu)

  - if you use windowed mode at a standard resolution that's smaller than your screen's (e.g. 1080p on a 1440p screen), you can use this script without issues and configuring settings

  - if you want to set your window to an UltraWide format or want a narrower window on an UltraWide monitor, you can set a custom horizontal resolution by typing a value into the edit-field

  - by default, any resolution-settings applied by the script will position the resulting window in the center of the screen

  - the 'top-dock' checkbox can be toggled to dock the resulting window to the top of your screen instead
<br>

- the tool will still throw a warning message at you when first starting it if the client is running in a non-standard window, then ask you to set up a custom resolution in the next step

  - the settings menu will open, where you can set a preferred horizontal resolution and pick an officially-supported vertical resolution

  - click 'apply & restart', but do not check 'apply on startup' just yet; test the selected settings first
  - once you think everything works fine, go to the settings menu and toggle the startup option (you have to click apply again)
<br>

- one very important thing: always use the same window-position

  - many features that handle screen coordinates use the monitor's top-left corner as orientation (e.g. clone-frames, map-info panel) and not the client's

  - that means: always use the centered/docked position, or (if you really need to reposition the window) always position the client to the same spot on your screen