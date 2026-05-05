# Page under construction (Feature completely rebuilt)

## Feature Overview
| Features | PoE1 | PoE2 |
|---|---|---|
| quick-access "in-client" lootfilter editor* | ✔️ | soon™ |
| rule-matching on hovering over items | ✔️ | soon™ |
| built-in "browser" to navigate the whole filter | ✔️ | soon™ |
| various style and economy features | ✔️ | soon™ |
| uses the online filters on your account (teal filters in-game) | ✔️ | soon™ |

*specifically built for NeverSink/FilterBlade filters, may (not) work with different filters
<br>
<br>

## User Interface & Settings
- this feature has its own section in the settings menu, with UI and sub-feature settings

| main UI-elements & `user interaction`  | screenshot |
|---|---|
| `open the menu-widget` and click the icon to open the starting page or the last page you viewed | ![img](https://github.com/user-attachments/assets/7122f313-8538-4618-b53c-a1da258d17d3) |
| - `hold down the modifier-key` and `omni-click` on items to search for the matching filter-rule<br><br>- if the editor is already open, `omni-click` items to search for the matching filter-rule | ![img](https://github.com/user-attachments/assets/cf335e64-1f92-4489-803c-0238110bc963) |
| - the editor uses to main colors (default: light & dark blue)<br><br>- anything that uses the darker color is clickable or has info-text | |
<br>

## Setup
- this feature needs to be enabled in the settings menu first

- hold down ESC to open the menu-widget, then click the FilterSpoon icon

- a window will pop up and ask you to open the in-game lootfilter list and check for the "FilterSpoon" entry

- after closing the pop-up, a basic UI with a drop-down list will open:

  ![img](https://github.com/user-attachments/assets/1b6e99dc-1dfc-4a2a-b18a-fd86e0818194)

- select your desired base filter from the list to finish the initial setup
<br>

## General Usage
- the editor uses two main colors (default: light & dark blue), and anything with the darker color is clickable or has info-text

- currently, the editor can be used in two different ways:

  - omni-click items to find the specific filter-rule and modify it

    ![img](https://github.com/user-attachments/assets/cf335e64-1f92-4489-803c-0238110bc963)

  - freely search and browse the whole filter and modify it to your liking

    ![img](https://github.com/user-attachments/assets/283eabd6-13b1-48e3-9f1f-c7fc1e72cd18)

- in the 2nd screenshot, you can see how search results are divided by dark blue bars: these show how the filter is divided into types/groups and how those are further divided into tiers

- both types and tiers can be individually collapsed with left-clicks (in case you're doing broad searches and need to sift through the results)

  ![img](https://github.com/user-attachments/assets/819e43ac-3d2a-440d-9827-f0b522fe085e)

- you can right-click types to browse their tiers/rules

  ![img](https://github.com/user-attachments/assets/f4408fbe-23a4-46ec-a276-261c375933c9)

- you can right-click tiers to access presentation options

  ![img](https://github.com/user-attachments/assets/a3f5db20-9491-4cdf-8e8e-fe866f7c25ea)
<br>

## FilterSpoon: Use-Case Scenario
**scenario: you find a single fusing and decide you no longer want to pick those up**

- hold down the modifier-key and omni-click on the orb of fusing to open the editor and search for the exact filter-rule

  ![img](https://github.com/user-attachments/assets/cf335e64-1f92-4489-803c-0238110bc963)

- from here, you have the option to hide **`the entire filter tier`**

  ![img](https://github.com/user-attachments/assets/3483ce64-eedf-43a9-8d46-660c96da0f55)

- if there are items within that tier that you still want to pick up, it's better to move fusings to a tier that's already hidden: click `orb of fusing` to see more options

  ![img](https://github.com/user-attachments/assets/3a6accd4-6260-4fec-b36d-487ff98957dd)

  - simply move it to one of the hidden tiers, and you'll no longer see dropped **`1x and 2x`** fusings

  ![img](https://github.com/user-attachments/assets/eb7ec747-2ae1-4147-b76e-007577d4d9ee)
***
- while using NeverSink filters, you may have noticed that higher stacks of currency have extra highlighting: this has implications for this use-case scenario of hiding fusings

- if the value of fusings has dropped so low that you don't even want to pick up higher stacks, you'll have to modify additional filter rules

- you can right-click items in the search results to start a "global" search for that item: this is the same as manually searching for `"item name"` (as shown previously when omni-clicking and manual searching were compared)

  ![img](https://github.com/user-attachments/assets/ea66de05-c622-4fe7-9674-065b1357d6bb)

  - from here, you have the same options as before: hiding the whole tier, or moving an item to a different tier

  - NOTE: rules for higher stacks usually don't have hidden tiers by default, so the editor gives you the option to dynamically create a new tier

    ![img](https://github.com/user-attachments/assets/c1dc1714-cb4c-447a-8c40-51336d3fa0db)