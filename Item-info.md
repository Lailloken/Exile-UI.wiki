## Feature Overview
- highlights specific item-mods as (un)desired based on your preferences

- adds colored highlighting to mod-tiers, making it easy to spot low/high-tier items at a glance

- shows the drop-tier of unique items, as well as individual and overall roll-percentages

- provides additional information on a given item:
  - DPS breakdown for weapons

  - how base-stats compare to the best possible value within the item-class
  - base-percentile defense roll
  - anoint-recipes on anointed jewelry
  - required ilvl to roll every possible mod

- optional league-start feature: compares a given item to the one you have currently equipped
<br>

## Requirements
- for users with non-standard in-game keybinds: go to the `hotkeys` section in the settings menu and do the required configuration

- the item-comparison feature (league-start mode) and shift-click activation require setting up the inventory pixel-check in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with customization and sub-feature options

| main UI-elements & `user interaction` | general |
|---|---|
| DPS breakdown for weapons | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/dd300175-0fb5-4863-b6e0-482cc326e7e9) |
| base-percentile roll for defensive items | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f83326aa-e329-4233-86ce-5f51fc3b56cf) |
| visualized mod-roll:<br>- `click` to invert min & max rolls (bottom img)<br>- `right-click` to reset | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/7ff7785d-e534-4b8d-91a1-09dcd96af909)<br>![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/274cd1f3-cbb0-4205-8c94-0e20ea801ff0) |
***
| main UI-elements & `user interaction` | non-unique items |
|---|---|
| base-stats comparison to the best-in-class item | ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/17e12543-23eb-4162-9dbf-94678361f89e)<br>![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/610c41cf-34d1-4c42-9850-044dfe3ea499) |



| main UI-elements & `user interaction` | example |
|---|---|
| **unique items:**<br><br>1. roll-% of individual mods (same value as the bar under the mod-text)<br><br>2. combined roll-%, i.e. how close the item is to being perfectly-rolled<br><br>3. drop-tier/category: T0-5, league, limited, uber, pinnacle, boss, vaal, recipe | **abyssus, ezomyte burgonet:**<br>![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f557246e-0eda-4eca-ad14-6a188e073510) |
| **non-unique items:**<br><br>1. mod-tiers with customizable highlighting<br><br>2. (un)desired highlighting:<br>- `click` to mark mod as desired, `long-click` to mark mod as desired on this specific item-class<br>- `right-click` to mark as undesired, `long-right-click` to mark as undesired on this specific item-class<br><br>3. item-level & item-level required to roll every mod in the pool<br><br>4. base-stats (e.g. armor, evasion, flat phys, crit, attack speed) and how they compare to the best-in-class value | **jewelled foil:**<br>![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/e8fd2492-33e4-45d0-8e9a-5207d409d8c4) |
| **shared UI-elements:**<br><br>A. base-percentile roll (sacred orb)<br><br>B. explicit mods:<br>- `click` to swap the min/max values to better reflect which is better or more desired (e.g. "increased phys-dmg taken")<br>- `right-click` to reset to default min/max values<br><br>C. DPS breakdown & total DPS | |
<br>

## General Usage
- hover over a supported item and long-press the omni-key (default: middle mouse-button) to open the item-info tooltip

- pressing ESC or clicking into the game will close the tooltip
- if the tooltip is already open, a normal press of the omni-key is enough to open the tooltip for the next item (to make it easier to cycle between multiple items)
<br>

## Colors
- the colors that the tooltip uses can be customized by clicking the corresponding fields shown below  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/54d95784-8f69-4098-bc95-7c74df089ecf)

- some colors are re-used in certain situations

| color | use-case |
|---|---|
| `tier 1` | desired mods, best-in-class base stat, 99-100% base-percentile, max ilvl requirement |
| `FR` | desired mods (item-class-specific) |
| `tier 6` | undesired mods |
| `ilvl 52` | undesired mods (item-class-specific) |
| `tier 1-4` | regular eldritch implicits (from embers/ichors) | | |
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

## Shift-click Activation
- the settings menu has an option to automatically refresh the tooltip while applying currency/crafting items

  - this option requires the `inventory` pixel-check to be calibrated correctly in the `screen-checks` section of the settings menu

- how to use:

  - hold shift, right-click a crafting/currency item, and then left-click a craftable item to refresh the tooltip

  - right-clicking (after the initial currency right-click) will place a red marker underneath the cursor in order to mark an item as `do not vendor` (while vendoring after a map)

  - the tooltip will automatically hide after releasing the shift-key

  - pressing ESC or clicking into the game (i.e. clicking `accept` while vendoring) will hide the red markers

- the primary use-case is vendoring stuff after a map, or mass-identifying multiple items while mapping (e.g. piles of fractured items)
<br>

## League-start Mode
- enabling this feature will track your equipped items and use them as a point of comparison in the tooltip

- it adds a new section to the top of the tooltip (separated by a thicker gray divider) that shows the main stats that matter the most in the early game

  - for weapons, the first line shows DPS and attack-speed values as either percentages (if the currently-equipped item also has that stat) or flat values (if it doesn't)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0716b305-8a49-45a4-859a-813c86deab0a)


  - for defensive items, it shows life and resists in a fixed order (the most important being on the right)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/fb76111b-2e71-478d-876e-63f84e258115)

- underneath that section, the tooltips lists all the stats that are in your `desired` pool that you would lose if you switched to the new item  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/9f5cac11-cd8a-4b5d-9c5e-b9df7e0f8057)

  - this excludes any stats that influence DPS or resistances since the top section already takes care of them

- whenever you hover over a gear-slot in the inventory, a small refresh button will appear in its top-left corner  
![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/8d53fed4-a781-41fa-b742-946774cabd99)
  - long-click it to copy the equipped item and store the data, long-right-click it to clear the gear-slot
<br>

## League-start Mode: Setup
- this feature requires the `inventory` pixel-check to be set up correctly in the `screen-checks` section of the settings menu

- once the check is set up, small refresh buttons will appear whenever you hover over a gear-slot in the inventory (make sure the game is focused, and not the settings menu)
<br>

## Base-stats Information
- enabling this option will display additional information on a given item's ilvl and base attack/defense stats in the top section of the tooltip

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/85dedcce-a799-41b8-95af-8fa0d1354380)

  - this shows the stats of a general's brigandine (STR/DEX body armor)

  - its combined armor and evasion reaches 90% of the value on the best STR/DEX body armor (at 100% base-percentile), while the individual stats reach 50% of the best STR and 45% of the best DEX body armor, respectively  

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/255e27e2-633b-4bad-b1e6-85885ffaf402)

  - this shows the stats of a cardinal round shield (STR/DEX shield)

  - its combined armor and evasion is highlighted because it's the base with the highest combined value among STR/DEX shields
  - its ilvl value is also highlighted because it meets the highest requirement of any shield mod

- this information is mostly for farming/finding crafting-bases, but there are additional situations in which it might come in handy:
  - if you find a base that would normally be filtered out but wasn't this time because of a certain characteristic (six-linked, fractured, synth implicit, etc), you can check if it's worth investing currency into

  - if you want to use a good off-stat item that you just found, this info can help you gauge how much defense you'll lose doing so

- this section also shows the item's base-percentile defense-roll (the one that is re-rolled with sacred orbs)

- anoint-recipes for anointed amulets or rings are also displayed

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

  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/020c0b63-ddc5-4176-905b-ded29581294d)

- use-case / explanation:
  - some mods are inherently weak even at T1, but the tooltip will highlight them just the same as strong T1 mods

  - this option somewhat 'weeds out' these cases and prevents them from being highlighted as good solely based on tier
  - this option does not affect base jewels since they don't have any requirements