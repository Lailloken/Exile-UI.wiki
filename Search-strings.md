## Feature Overview
- single-hotkey solution to access multiple search-strings for various search-fields in the game

- currently supported: stash, vendors, Gwennen, bestiary index
- create context-menus for individual in-game searches
- simple search-strings: these shortcuts in the context-menus will simply paste a saved string into the search-field
- advanced search-strings: the pasted strings can be altered by scrolling the mouse-wheel
  - number-values: scrolling will increase/decrease the number in the string "item level: 86" (pasted via a shortcut with the 'scrolling'-feature enabled)

  - sub-strings: scrolling will go through a list of sub-strings and paste them into the search-field
<br>

## User Interface & Settings
- this feature does not have any UI-elements apart from context-menus

- general inputs:
  - omni-key: triggers the context-menu (or search) when a supported in-game UI is open

  - scroll-wheel: switches between sub-strings (if a search has been set up this way)

- this feature has its own section in the settings menu where all strings are listed and new ones can be added
<br>

## Requirements
- each available use-case has an image-check that has to be set up in the settings menu in order to use this feature
<br>

## Setup
- click 'add string' to open the search-string configuration window  
![image](https://user-images.githubusercontent.com/61888437/174290218-4da4b64c-dde7-4526-b263-6b24232537b2.png)  

  - name: how the shortcut will be displayed in the context-menu; it has to be unique, otherwise an existing search with the same name will be overwritten (only use numbers and regular letters!)

  - use-cases: which search-field the shortcut will be available in
  - string 1: the string to be pasted when left-clicking the shortcut in the context-menu
  - string 2: the string to be pasted when right-clicking the shortcut in the context-menu
  - enable scrolling: whether the string uses advanced features activated by scrolling the mouse-wheel
  - help button with information
<br>

- example 1: search for unique items (simple search)  
![image](https://user-images.githubusercontent.com/61888437/174291189-b21fb318-c697-4b4c-bb33-7b808b721426.png)  

  ![image](https://user-images.githubusercontent.com/61888437/174291440-97450e71-7c20-4f6e-9501-1fb1b2616871.png)  
  ![image](https://user-images.githubusercontent.com/61888437/174291591-136bbfca-fecb-46a9-aeb0-4420e4ce1647.png)
<br>

- example 2: search with two strings (left- & right-click)  
![image](https://user-images.githubusercontent.com/61888437/174291879-2d5b99a1-81b3-4434-a336-c08a9d2b61f5.png)  
NOTE: if you want to indicate that a search has a secondary string, use a capital i or a vertical bar ( | ) in the name
<br>

- example 3: search-string with scrollable number value  
![image](https://user-images.githubusercontent.com/61888437/174292761-d7174fec-e929-4c0b-8f6d-c9233d36dbe6.png)  

  - clicking the shortcut in the context-menu will paste "item level: 86"

  - a tooltip will follow the mouse to indicate that scroll-mode is on
![image](https://user-images.githubusercontent.com/61888437/174292958-0712e68d-037a-420e-a5e4-e8ee1c29c195.png)  

  - scrolling down will decrease the number by 1 (and up increase it by 1) and paste the new string
<br>

- example 4: search with sub-strings  
![image](https://user-images.githubusercontent.com/61888437/174293324-9df9a2ba-85e5-42aa-90e1-50f12a3fc6f8.png)  

  - clicking the shortcut will paste the first sub-string in the list

  - scrolling down will paste the next sub-string in the list, scrolling up will paste the previous sub-string
<br>

## General Usage
- context-menus are activated by pressing the omni-key (default: middle mouse-button) while a supported window is open

  - if only one search-string is set up for a specific window, the context-menu will not show and the search-string is immediately activated instead
<br>

## Managing searches
- right-clicking an entry in the list will show options to edit or delete it  
![image](https://user-images.githubusercontent.com/61888437/174293864-12913652-613c-4730-8621-4e80580359c3.png)  

- long-clicking an entry will show a popup with information about the search  
![image](https://user-images.githubusercontent.com/61888437/174294283-8ddeb6c2-10c3-4b39-9740-5b7ac4ab6811.png)  
<br>

## Limitations: harvest
- to access the context-menu for searches while harvest-crafting, you have to toggle the mini-map into the corner first

  - search-strings are only accessible when a window with a search-field and the inventory are open at the same time

  - when accessing the harvest crafting-bench, both cannot be open at the same time; toggling the mini-map tricks the script into thinking the inventory is open
<br>

## Remarks
- this is an extension of the Gwennen regex-feature and the beastcrafting search

- I find this useful for quickly doing frequent searches
- I created the 'scrolling' feature to be able to do 'top-down' searches for things like oils or item level