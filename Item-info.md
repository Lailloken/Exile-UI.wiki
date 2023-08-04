# under construction for v1.50, which will soon release as beta
# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Feature Overview
- compact and customizable item-tooltip to determine loot quality at a glance

- highlights specific item-mods as (un)desired based on your preferences
  - also supports class-specific highlighting, e.g. flat ele-dmg on claws only

- visualizes the tier of each item-mod (rares) and how well they are rolled
- provides additional information on a given item:
  - DPS-values for weapons

  - strength of defense-stats compared to other bases within the item-class
  - base-percentile roll (sacred orb value)
- optional league-start feature: compares a given item to the one you have currently equipped
<br>

## Requirements
- for users with non-standard in-game keybinds: go to the `hotkeys` section in the settings menu and do the required configuration

- the item-comparison (league-start mode) feature requires setting up the inventory pixel-check in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- optional UI-element: red markers that can be placed while shift-clicking wisdom scrolls on items
  - these can be placed via right-clicks while the shift-trigger is active

- this feature has its own section in the settings menu, with customization and sub-feature options
<br>

## Customization Options
- to change colors for tiers or ilvl, copy an RGB hex-code into clipboard and click the field you want to apply that color to under `highlight customization`
  - to reset a color to the default one, right-click the field

- (un)desired mods can be saved in up to five individual profiles, which allows build-specific highlighting
- there are two buttons to reset the lists of (un)desired mods in the current profile
- if the tooltip is already open, UI and feature settings will automatically apply
<br>

## General Usage
- hover over a supported item and long-press the omni-key (default: middle mouse-button) to open the item-info tooltip

- pressing ESC or clicking into the game will close the tooltip
- if the tooltip is already open, a normal press of the omni-key is enough to open the tooltip for the next item (to make it easier to cycle between multiple items)
- you can highlight the listed modifiers in the tooltip by clicking the small rectangles right next to them
  - left-clicking will highlight a mod with the T1 color, right-clicking will highlight it with the T6 color

  - long clicks will highlight a mod specifically for the given class (e.g. rune dagger, one-handed sword, etc.)
<br>

## Tooltip Structure
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/db69e762-2179-443d-86e3-3cb431fdfa95)  

- the tooltip is laid out in a way that moves the most relevant information to the right side)

- thicker horizontal lines are used to divide implicits, prefixes, and suffixes in order to make the item's structure more apparent at a glance
  - these lines also represent certain item characteristics by means of color-coding: white (default), red (corrupted), yellow (25%+ quality), teal (mirrored)
<br>

- the right-most column (purple box) shows colored cells that visualize the item's affix-tiers: high (green) -> low (red)
  - if you see a lot of green, the item's affixes are generally high-tier

  - cells with a ` # ` indicate special/untiered mods (e.g. veiled, delve, incursion, etc.)
<br>

- the slim column (blue box) contains cells that indicate your preference towards the mod in question
  - click a cell to apply the T1 color and to mark the associated mod as preferred/desired

  - right-click a cell to apply the T6 color and to mark the associated mod as undesired
  - if you see a lot of green, the item's affixes are generally preferred/desired
<br>

- the top row (yellow box) is optional and shows general information about the item-base, i.e. ilvl and attack/defense stats
  - again, the most important information is placed towards the right

  - the ilvl-cell will be highlighted if the item meets the highest required ilvl for its class
  - individual base-stat cells will be highlighted if the item is the best-in-class for a given stat
  - the percentage-values indicate how close a defense/attack stat is to the best-in-class item of that stat
<br>

## Colors
- the colors that the tooltip uses can be customized by means of RGB hex-codes  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/54d95784-8f69-4098-bc95-7c74df089ecf)

- desired highlighting and base-stat highlighting use `tier 1`
- class-specific desired highlighting uses `FR`
- undesired highlighting uses `tier 6`
- class-specific undesired highlighting uses `ilvl 56`
- eldritch implicits are highlighted with `tier 4` to `tier 1` for the regular implicits (the one from the embers/ichors), and a special pattern for the two upgraded ranks (red text on white background, imitating NeverSink's T1 pattern)
<br>

## Implicits and Cluster/Blight enchants
- implicits and cluster/blight enchants generally behave like normal modifiers, i.e. they can be marked as (un)desired

  ![image](https://user-images.githubusercontent.com/61888437/205360569-0cc18816-db48-4857-9fde-7739da57ef69.png)

  ![image](https://user-images.githubusercontent.com/61888437/205360615-f1e06359-b420-436b-b04c-71c9d3bf44f3.png)

  ![image](https://user-images.githubusercontent.com/61888437/205360686-7ca21939-bd9b-4676-8fe7-6eba4bc330ae.png)

- the highlighting is more pronounced because these mods affect the item more significantly

- these mods also have their own list of (un)desired modifiers, which means they will not be affected when explicit modifiers of the same type are highlighted
  - for example, the `x% increased damage` mod can be highlighted differently depending on whether it's a vaal-implicit or belt-prefix

- the wording on conditional eldritch implicits mods (unique and pinnacle presence) and others is slimmed down for space reasons

  ![image](https://user-images.githubusercontent.com/61888437/205372560-184906a9-c34d-45d4-8289-4d925a449c8f.png)

- the tier of eldritch implicits is represented by a simple number rather than lesser, greater, etc., which simplifies things a bit (also when using eldritch currency)
<br>

## Base Jewels and Cluster Jewels
- since mods on base jewels are not tiered, a different means of differentiation is required (otherwise every mod is highlighted as T1)

- the tooltip therefore displays a mod's weight which ranges from 100 to 500
  - weight is a comparative value that represents a mod's relative probability of rolling on a specific item base

  - a mod with a weight of 500 is five times more likely to occur than a mod with a weight of 100
  - weight is therefore merely a representation of rarity, not strength or quality

- the cells in the tooltip are highlighted using shades of gray, as opposed to using colors that inherently have associations with good (green) or bad (red)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/71e4f26a-ab5e-472f-8f07-5eedf318ee6c)

- if a mod is marked as preferred/desired, the weight-cell will be highlighted as well (i.e. the usual color will be overridden)

- cluster jewels have an extra cell in the top-right that displays the jewel's passives-count (it is highlighted if that value is in the optimal, most cost-effective range)

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/c633c8e7-9025-45b3-bd65-ff59b50f1284)
<br>

## Shift-click Trigger
- the settings menu has an option to automatically refresh the tooltip while applying currency/crafting items

- how to use:

  - hold shift, right-click a stack of wisdom scrolls, left-click an item to identify it and to refresh the tooltip

  - right-clicking (after the initial wisdom-scroll right-click) will place a red marker underneath the cursor in order to mark an item as `do not vendor` (while vendoring after a map)

  - the tooltip will automatically hide after releasing the shift-key

  - pressing ESC or clicking into the game will hide the red markers

- the primary use-case is vendoring stuff after a map, or mass-identifying multiple items while mapping (e.g. piles of fractured items)
<br>

## Optional: League-start Mode
- enabling this feature will track your equipped items and use them as a point of comparison in the tooltip

- it adds a new section to the top of the tooltip (separated by a thicker gray divider) that shows the main stats that matter the most in the early game

  - for weapons, the first line shows DPS and attack-speed values as either percentages (if the currently-equipped item also has that stat) or flat values (if it doesn't)

  - for defensive items, it shows life and resists in a fixed order (the most important being on the right)

- underneath that section, the tooltips lists all the stats that are in your `desired` pool that you would lose if you switched to the new item

  - this excludes any stats that influence DPS or resistances since the top section already takes care of them

- whenever you hover over a gear-slot in the inventory, a small refresh button will appear in its top-left corner
  - long-click it to copy the equipped item and store the data, long-right-click it to clear the gear-slot
<br>

## League-start Mode: Setup
- this feature requires correctly setting up the `inventory` pixel-check in the `screen-checks` section of the settings menu

- once the check is set up, small refresh buttons will appear whenever you hover over a gear-slot in the inventory (make sure the game is focused, and not the settings menu)
<br>

## Optional: Base-stats Information
- enabling this option will display additional information on a given item's ilvl and base attack/defense stats in the top section of the tooltip

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/85dedcce-a799-41b8-95af-8fa0d1354380)

  - this shows the stats of a general's brigandine (STR/DEX body armor)

  - its combined armor and evasion reaches 90% of the value on the best STR/DEX body armor, while the individual stats reach 50% of the best STR and 45% of the best DEX body armor, respectively  

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/255e27e2-633b-4bad-b1e6-85885ffaf402)

  - this shows the stats of a cardinal round shield (STR/DEX shield)

  - its combined armor and evasion is highlighted because it's the base with the highest combined value among STR/DEX shields
  - its ilvl value is also highlighted because it meets the highest requirement of any shield mod

- this information is mostly for farming/finding crafting-bases, but there are additional situations in which it might come in handy:
  - if you find a base that would normally be filtered out but wasn't this time because of a certain characteristic (six-linked, fractured, synth implicit, etc), you can check if it's worth investing currency into

  - if you want to use a good off-stat item that you just found, this info can help you gauge how much defense you'll lose doing so

- this section will also show the item's base-percentile defense-roll (the one that is re-rolled with sacred orbs)

| ![image](https://user-images.githubusercontent.com/61888437/216639880-f243fd4c-a79c-4b11-b73d-ecbe2a2261fd.png) | ![image](https://user-images.githubusercontent.com/61888437/212052215-7a627336-5272-46f6-ac39-328796df011a.png) |
|---|---|

- it also shows anoint-recipes for anointed amulets or rings

| ![image](https://user-images.githubusercontent.com/61888437/216636639-8fa4c7a7-eb44-44cc-8f4a-16f480b0862b.png) | ![image](https://user-images.githubusercontent.com/61888437/216636610-9eeccc7e-5911-4171-b911-9ac8f4a08d97.png) |
|---|---|
<br>

## Global Rules and Overrides
- the settings menu has a set of various rules/overrides that can be toggled individually

  ![image](https://user-images.githubusercontent.com/61888437/205477722-6ad8a669-e201-41a2-84d1-09dbb9f0c502.png)


- the names indicate which mods will be affected, the colors which kind of highlighting will be applied
<br>

## Optional: ilvl Requirements
- there is an option in the settings menu that enables an additional column with a mod's ilvl requirement in the tooltip

- this option probably caters more to advanced users rather than the average user because it makes the tooltip display more information at once, which may be confusing or overwhelming

  ![image](https://user-images.githubusercontent.com/61888437/205450316-d45a43c3-bb1b-44b2-b3e5-b3076780b5df.png)

- use-case / explanation:
  - some mods are inherently weak even at T1, but the tooltip will highlight them just the same as strong T1 mods

  - this option somewhat 'weeds out' these cases and prevents them from being highlighted as good solely based on tier
  - this option does not affect base jewels since they don't have any requirements
<br>

## Remarks
- I implemented this after having a streak of bad luck in the Kalandra league (gear-wise)

- my goal is to use this in the future to pick up and ID more loot, while also reducing time invested/wasted
- generally, the optimal outcome would be to save time ID-ing loot, or to increase chances of finding good loot by picking up more but not investing more time