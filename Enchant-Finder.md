## Feature Overview
| Features |
|---|
| quick-access "in-game" interface to calculate available recipes |
| optional: keyword-based search using groups (similar to the ones on the trade-site) |
| flexible regex-search, and result management |
| highlights nodes on the in-game passive tree |
<br>

## User Interface & Settings
- this feature has its own section with UI options in the settings menu

| main UI-elements and `user interaction` | screenshot |
|---|---|
| **list of materials & amounts:**<br>- hover over icons and `scroll` to adjust amounts<br>- hover over in-game stacks and `hold ALT` to load amounts | ![image](https://github.com/user-attachments/assets/8efbd022-9c8c-4d61-a0e4-9220a1112c18) |
| **list of keywords in available nodes (optional):**<br>- `click`: add keyword(s) to "and" group<br>- `long-click`: add keyword(s) to "count" group<br>- `right-click`: add keyword(s) to "not" group | ![image](https://github.com/user-attachments/assets/cd2ce44f-7839-48dd-ab6c-9eea0da89102) |
| **list of matches/results:**<br>- `click` a node to highlight it on the in-game passive tree (make sure it's open)<br>- `right-click` a node to remove it from the list | ![image](https://github.com/user-attachments/assets/d3467803-15d0-45b1-9161-5aa699829f26) |

## Requirements
- the `inventory` pixel-check has to be set up properly in the `screen-checks` section of the settings
<br>

## Initial Setup
- open the settings menu by clicking the cogwheel icon on the toolbar and go to the `enchant finder` section
<br>

## General Usage
- access your stash and open a tab containing blight oils / distilled emotions

- hover over an item and hold ALT to open the interface

- to load/adjust the available amounts of materials:

  - hover over stacks in game and hold ALT

  - OR hover over the icons in the interface and scroll the mouse-wheel

- adjust the `upgrading/reforging` toggle to your preference

- click `calculate` to generate a list of available recipes at the bottom of the interface
<br>

## Searching/Filtering: Keywords (optional)
- the keywords-section is **a bit experimental** and can be collapsed and hidden if preferred

- this section automatically generates a list of keywords from the node-texts of available recipes (sorted by occurrence: high to low)

  - the keywords-list can be used as a kind of "heat map", i.e. the first entries are the most common ones

  - in theory, filtering for more common keywords often leads to more balanced search results: you're more likely to find cost-effective recipes in a pool of 20 nodes than in a pool of 5

- these keywords can be put into groups (left-click: "and", long-click: "count", right-click: "not") that are similar to the ones used on the trade-site

- putting keywords into groups will refresh both the keywords- and matches-sections accordingly

- when keywords are put into the "and" group, the keywords section will generate new keywords based on collocation (essentially word-pairs)

  - example: putting `damage` into the "and" group will generate `attack damage`, `physical damage`, `projectile damage`, etc.

  - these can be used to further fine-tune search results
<br>

## Searching/Filtering: Regex
- the matches-section has a search-field that can be used to filter the nodes underneath it

- it supports conventional regex formats, and can be used on its own or in combination with keywords (as explained above)
<br>

## Matches & Results
- recipes/nodes that are available with your current materials are listed at the bottom of the interface

- each recipe/node can be left-clicked to highlight it on the in-game passive tree (make sure it's open)

- each recipe/node can be right-clicked to hide it from the list

  - this can be used to eliminate unwanted nodes (or nodes already specced) one by one until the list is more manageable

  - these will be hidden until you click the `unhide` or `calculate` buttons