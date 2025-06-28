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

- hover over an item and hold ALT to open the interface, or click the oil/emotion button on the main toolbar

  ![image](https://github.com/user-attachments/assets/225d967d-bf86-47f1-a206-42c42867db75)

- to load/adjust the available amounts of materials:

  - hover over stacks in game and hold ALT

  - OR hover over the icons in the interface and scroll the mouse-wheel

- adjust the `upgrading/reforging` toggle to your preference

- click `calculate` to generate a list of available recipes at the bottom of the interface
<br>

## Searching/Filtering: Keywords (optional)
- the keywords-section is **a bit experimental** and can be collapsed and hidden if preferred

  ![image](https://github.com/user-attachments/assets/1907f713-d7cb-4097-b1f1-72a273e542fd)

- this section automatically generates a list of keywords from the node-texts of available recipes (sorted by occurrence: high to low)

  - the keywords-list can be used as a kind of "heat map", i.e. the first entries are the most common ones

  - in theory, filtering for more common keywords often leads to more balanced search results: you're more likely to find cost-effective recipes in a pool of 20 nodes than in a pool of 5

- keywords can be clicked to put them into groups (similar to how the trade-site works):

  - ` and ` (left-click): only show nodes with this/these specific keyword(s)

  - ` count ` (long-click): only show nodes with at least one keyword from this group

  -  ` not ` (right-click): don't show nodes with this keyword

    ![image](https://github.com/user-attachments/assets/8251d3f3-fceb-419c-b555-e3394314b5eb)

- putting keywords into groups will refresh both the keywords- and matches-sections accordingly

- when keywords are put into the "and" group, the keywords section will generate new keywords based on collocation (essentially word-pairs)

  - example: putting `damage` into the "and" group will generate `attack damage`, `physical damage`, `projectile damage`, etc.

  - these can be used to further fine-tune search results

  | clicking the "attack" keyword | clicking the collocative "attack speed" keyword |
  |---|---|
  | ![image](https://github.com/user-attachments/assets/d5906bc0-2d36-48ba-a7b5-61ac98456c6c) | ![image](https://github.com/user-attachments/assets/86d3edfe-4e73-4369-bd4b-b50414028355) |
<br>

## Searching/Filtering: Regex
- the matches-section has a search-field that can be used to filter the nodes underneath it

- it supports conventional regex formats, and can be used on its own or in combination with keywords (as explained above)
<br>

## Matches & Results
- recipes/nodes that are available with your current materials are listed at the bottom of the interface

- each recipe/node can be left-clicked to highlight it on the in-game passive tree (make sure it's open)

  ![image](https://github.com/user-attachments/assets/5e69e331-1353-4456-a5c2-c01dcd84cfe7)

- each recipe/node can be right-clicked to hide it from the list

  - this can be used to eliminate unwanted nodes (or nodes already specced) one by one until the list is more manageable

  - these will be hidden until you click the `unhide` or `calculate` buttons