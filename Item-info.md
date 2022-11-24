## General Info
- categories: QoL, items, efficiency

- description: item tooltip to determine loot quality at a glance
<br>

## Requirements
- for users with custom in-game ALT-key bind, i.e. if 'highlight items and objects' is bound to a different key: go to the omni-key section in the settings menu and do the required configuration
<br>

## Customization options
![image](https://user-images.githubusercontent.com/61888437/200863340-4e0b1b6c-dc43-4d6a-a7fa-75cbec4c08a7.png)  
<br>

- this feature has a section in the settings menu with font-size and color settings, as well as a link to a website with RGB tools

- if the tooltip is already open, font settings will automatically apply, but color settings only after clicking the 'save' button
<br>

## General usage
- hover over a supported item and long-press the omni-key (default: middle mouse-button) to open the item-info tooltip

- pressing ESC will close the tooltip
- if the tooltip is already open, a normal press of the omni-key is enough to open the tooltip for the next item (to make it easier to cycle between multiple items)
- you can highlight the listed modifiers in the tooltip by clicking them

  - left-clicking will highlight a mod teal

  - right-clicking will highlight it red
<br>

## Tooltip structure
![image](https://user-images.githubusercontent.com/61888437/203802123-97df518b-7ea6-4dc9-8e4f-80378f7eb7ba.png)
<br>

- the tooltip is divided into three parts which should be checked in the following order:
<br>

1. the right-most column shows colored cells that visualize the item's affix-tiers: high (green) -> low (red)
    - if you see a lot of green, the affixes are at least high-tier (doesn't mean they're good affixes, though)

    - cells with a zero indicate special/untiered mods (e.g. veiled, delve, incursion, etc.)
<br>

2. on the left, there is a list of the item's mods
    - if you see a lot of teal highlighting, the item has many desired affixes

    - if you see a lot of red highlighting, the item has many undesired affixes
    - the bars in the background visualize how well the item's affixes are rolled (empty bar = bottom roll, full bar = perfect roll)
<br>

3. the top shows general information about the item as a whole, i.e. item level, affix configuration, and DPS
    - cluster-jewel enchants and vaal implicits are also displayed here and can be highlighted by left- or right-clicking
    - if the item-level bar is green, even a bad item may be worth keeping (as a crafting base)

    - if an affix-bar is green, the item has at least one empty slot of that type
<br>

## Exception: base jewels
- since mods on base jewels are not tiered, a different means of differentiation is required (otherwise every mod is highlighted as T1)

- the tooltip therefore displays a mod's weight which ranges from 100 to 500
  - weight is a comparative value that represents a mod's relative probability of rolling on a specific item base

  - a mod with a weight of 500 is five times more likely to occur than a mod with a weight of 100
  - weight is therefore merely a representation of rarity, not strength or quality

- the cells in the tooltip are highlighted using gradients of a non-evaluating color, as opposed to using colors that inherently have associations with good (green) or bad (red)

  ![image](https://user-images.githubusercontent.com/61888437/203598965-7de150c9-3349-479a-b3d7-ea113798dfc7.png)
<br>

## Wisdom-scroll trigger
- the settings menu has an option to automatically trigger the tooltip when identifying items

- how to use:

  - hold shift, right-click a stack of wisdom scrolls, left-click an item to identify it and to trigger the tooltip

  - right-clicking (after the initial wisdom-scroll right-click) will place a red marker underneath the cursor, highlighting the identified item as 'vendor-junk'

  - the tooltip will automatically hide after releasing the shift-key

  - pressing ESC will hide the red markers

- the primary use-case is vendoring stuff after a map, or mass-identifying multiple items while mapping (e.g. piles of fractured items)

  - without this feature: identify all items in your inventory, then check each one with the tooltip individually and vendor/discard them if they're bad

  - with this feature: identifying will show the tooltip, right-click to mark bad items, mass-vendor/discard all marked items

  - only saves a few clicks in certain situations, but the flow should be a lot more efficient
<br>

## Advanced mode: ilvl requirements
- there is an option in the settings menu that enables an additional column with a mod's ilvl requirement in the tooltip

- this option probably caters more to advanced users rather than the average user because it makes the tooltip display more information at once, which may be confusing or overwhelming

  ![image](https://user-images.githubusercontent.com/61888437/203600548-67bdfe42-ca74-45c9-b0c0-a883a5fee008.png)

- use-case / explanation:
  - some mods are inherently weak even at T1, but the tooltip will highlight them just the same as strong T1 mods

  - this option somewhat 'weeds out' these cases and prevents them from being highlighted as good solely based on tier
  - this option does not affect base jewels since they don't have any requirements
<br>



## Remarks
- I implemented this after having a streak of bad luck in the Kalandra league (gear-wise)

- my goal is to use this in the future to pick up and ID more loot, while also reducing time invested/wasted
- generally, the optimal outcome would be to save time ID-ing loot, or to increase chances of finding good loot by picking up more but not investing more time