## Preface: why screen-checks?
- Path of Exile doesn't have official addon/mod support, which means 3rd-party tools generally do not have information on what's happening inside the client, for example:

  - whether the inventory or stash is open

  - whether the player is accessing a full-screen interface

  - whether the player is interacting with an NPC

- screen-checks provide this kind of information and expand the feature-set a tool can offer, while also improving user-experience:

  - ~~they allow the tool to automatically toggle/move its overlays by adapting to what's happening on screen, removing the need for manual toggling/management by the user~~ **`(removed after GGG updated their tool policies)`**

  - they make a context-sensitive hotkey possible, i.e. accessing a multitude of features with a single hotkey (see [omni-key](https://github.com/Lailloken/Lailloken-UI/wiki/Omni-key))
<br>

## User Interface
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/45aacfec-5047-4520-b45e-1722b3cf54d4)  

- the `screen-check` configurator has its own section in the settings menu
<br>

## Usage
- this is where screen-checks have to be calibrated before using certain features

  - red highlighting indicates that setup by the user is required

  - this section will only show screen-checks of features that are actually enabled at the time

- the help tooltips in each feature's settings section will tell you whether a certain check is required

- each screen-check has an `info`, `cal`, and `test` button

- long-click `info` for instructions and follow them closely (this is important for repeatable and consistent results)
<br>

## Negative results after game updates
- game updates sometimes include changes in interfaces or textures, which makes calibration data outdated

- if you notice that the ` omni-key ` is not working correctly anymore, recalibration is the first thing you should try