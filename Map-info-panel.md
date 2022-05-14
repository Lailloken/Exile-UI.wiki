## User Interface
![preview](https://user-images.githubusercontent.com/61888437/168433949-a5a7aed9-da82-4c8d-a1b2-ed158e6db946.jpg)<br>

The map-info panel feature has its own section in the settings menu and contains the following settings/information:
* checkbox to automatically toggle the overlay
  * if enabled, the map panel will only be on screen if the user is on the main 'game-screen' (where you control your character)
  * this option prevents the overlay from covering certain menus (e.g. atlas, syndicate board, inventory, etc.), without having to toggle it manually
* options to customize the panel's font size and opacity
* search field to look up map mods and customize their presentation
* Upon opening the map-info section in the settings menu, the panel will open and load a sample map (or, if present, a map from the clipboard)<br>

![spacing](https://user-images.githubusercontent.com/61888437/168444886-91923fc3-bb57-4505-a3d9-14f564d75300.jpg)  
the panel is positioned a bit lower than the in-game one in order to not block potential gem lvl-ups

## Feature Overview
* streamlined presentation of map information for quicker scanning and better overview
* the panel is designed with screen-space efficiency in mind
* map mods can be individually customized and hidden
* the panel is click-through, i.e. clicks will not be blocked

## Setup
![customization](https://user-images.githubusercontent.com/61888437/168443648-a1b2e025-a8a1-43ec-965b-03f82bf2e10c.jpg)<br>
* the 'game-screen' pixel-check has to be set up in the settings menu in order to use this feature
* navigate to the map-info section in the settings menu and customize the font size and opacity to your liking
* to load a map, hover over it and press the omni-key (default: middle mouse)
* you can customize the loaded map mods by right-clicking the toggle button above the panel
  * a window with the mods will appear where you can assign difficulty values to each mod
  * assigning 0 will hide the mod from now on, 1 will show it in white, 2 in yellow, 3 in red, and 4 in purple
  * tip: you can tab between the number fields for faster input<br>
<br>

things to consider:
* every map mod can be customized to suit your character's needs
* it's up to you how to tier the mods and how many tiers you use
  * for example: 4 could be for impossible mods, 3 for hard ones, 2 for medium ones, and 1 for normal ones
  * you can also choose to only use three tiers

## Management
![search](https://user-images.githubusercontent.com/61888437/168443746-f2bfd097-e567-4288-b493-3b483213082a.jpg)<br>
use the search bar in the settings menu to look up map mods and customize their presentation

* use the mod descriptions as they are presented in the games, not my shortened versions
* the mod type is shown in parenthesis for certain cases with overlaps between monsters and bosses

## Automatic Toggling
* by default, the map panel will be on screen permanently, potentially covering menus and the inventory
* there is an option to have it be toggled by a pixel-check, i.e. it will hide automatically when it would otherwise block certain interface elements
  * the only way to reliably check whether the player is on the main 'game-screen' is by scanning the screen for this panel in the top-right corner of the screen:  
![image](https://user-images.githubusercontent.com/61888437/167265310-bac363ea-ae00-43df-baf3-6a8fb08eda82.png)<br>
  * as a result, this particular pixel-check is only available while playing with the mini-map in overlay-mode<br>
<br>

## Remarks
* this is inspired by a community mockup that had been posted in the past and was brought up again shortly before the launch of sentinel
* I also don't like how the in-game panel sometimes blocks a significant part of the screen