## Feature Overview
- "in-game" overlay to simulate the recombination process based on community findings ([reddit guide](https://www.reddit.com/r/pathofexile/comments/1exyavx/325_updated_guide_to_recombinators/))

- items can be loaded directly from the game with a few clicks

- allows manual editing/testing to theory-craft the best approach
<br>

## Requirements
- this feature is accessed via the omni-key's (default: middle mouse-button) context-menu

- for that, the `inventory` pixel-check has to be set up in the `screen-checks` section of the settings menu
<br>

## User Interface & Settings
- this feature does currently not have its own section in the settings menu

- there are font-size and color settings in the simulator panel itself

| main UI-elements & **`user interaction`** | screenshot |
|---|---|
| **main simulator panel:**<br>- to access it, `omni-click (default: middle mouse-button) supported items`, then select "recombination" from the context-menu<br><br>- while it's open, `omni-click items` to load them into the left slot | ![image](https://github.com/user-attachments/assets/985dfd6b-60bc-4471-9370-c3bdc6129056) |
| **loaded items:**<br>- the panel is divided into two item-slots, and each one has edit-fields for individual mods<br><br>- `click "desired final base"` if you want to target one of the items as the final outcome<br><br>- you can freely `add, remove, and edit` modifiers on each item<br><br>- each mod can be set as "exclusive" and/or "NNN" to apply/remove specific roll-restrictions | ![image](https://github.com/user-attachments/assets/ae85ca71-d541-42c7-a379-5c07bc1684ab) |
| **desired affixes & results:**<br>- `click the checkboxes` of your desired affixes, and the tool will automatically calculate approximate odds of success | ![image](https://github.com/user-attachments/assets/53a5f85d-cdb4-4ab6-aaf7-a724e7f27ba4) |
<br>

## General Usage
- omni-click (default: middle mouse-button) supported items to access the context-menu, then select "recombination"

  - the first item will be loaded into the left item-slot, and the right slot is accessible for manual inputs for testing

  - omni-clicking items while the simulator panel is already open will automatically add the item into the left slot, and the previous item will move to the right slot

- the items' modifiers are loaded into edit-fields for easy editing (adding/removing bench-crafts)

- each edit-field has two checkboxes to its right to set a modifier as `exclusive` and/or `NNN` (non-native, natural)

  - the `NNN` state of mods will automatically be rechecked when loading new items into the panel (since it's conditional, and dependent on the second item)

  - the `exclusive` state will be automatically set for clear-cut cases (but it's still recommended to double-check since the whole concept of exclusivity is rather vague at the moment)

- at the bottom of the panel, there are two lists of checkboxes with every unique affix across both of the items

  - click your desired affixes, and the tool will calculate approximate chances of success

  - the results are based on the current affix configurations (number, doubling, exclusive/NNN, etc.)