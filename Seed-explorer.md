## User Interface
![image](https://user-images.githubusercontent.com/61888437/178274075-9afc6e58-b4ff-4d7e-83d5-fb65e060fafc.png)  
- this feature's UI is divided into three parts:

  - top left: information on the jewel currently loaded

  - bottom left: small version of the passive tree
  - right side: toggle-able list with modifications of the current jewel type
<br>

***
## Feature Overview
- load jewels from your inventory, import them from the trade site, and check if the same seed is available on the trade site

  - left-click the button 'import | trade-check' to import a jewel from the clipboard

  - right-click the button to open the trade site in your browser (thanks to [KeshHere](https://github.com/KeshHere) for this feature suggestion and the required query-code)

- see resulting notable modifications around specific jewel sockets

- check mod descriptions and highlight the notables around the socket that have these mods

- mark specific mods as valuable/desired for easier cross-checking and highlighting

- quickly switch between jewel sockets across the entire tree
<br>

***
## Usage
- this feature is accessed via the context-menu of timeless jewels, or by typing .legion into the in-game chat

  - accessing it via the context-menu will automatically load the jewel
  - accessing it by typing .legion will open the explorer with a sample jewel loaded
  - while the explorer is open, new jewels can be loaded by omni-clicking them (default: middle mouse-button), or by clicking 'import' to load one from the clipboard

- the jewel sockets marked on the passive tree can be clicked to show a list of resulting modifications to the notables around it

- keystone and notable modifications can be long-clicked to show their descriptions  
![image](https://user-images.githubusercontent.com/61888437/178155055-0c4ac7c6-04e4-492a-b9dc-31b2d77bd23c.png)  

- clicking notable modifications will highlight the affected notable on the in-game passive tree (make sure it's open)

- right-clicking notable modifications will mark them as 'desired' and highlight them in teal

  - it is recommended to do that in the toggle-able list on the right side since it shows all modifications of a jewel type at once

  - marking mods as desired makes the passive tree show number labels next to the jewel sockets which indicate how many notables around them will be affected by these mods with the current seed
  - once modifications have been marked, affected nodes will automatically be highlighted on the in-game passive tree whenever a new jewel socket is selected
<br>

***
## Remarks
- this feature was made possible by [KeshHere's](https://github.com/KeshHere) timeless jewel [data-sets](https://github.com/KeshHere/TimelessJewelData)

- this feature is more or less (UI-)coding practice and an experiment since it will probably be somewhat redundant once PoB adds timeless jewel support

- it's the first feature to use big data-sets, and working with those was quite fun

- I also learned some new GUI stuff along the way which manifests in panels not flashing so much when refreshing