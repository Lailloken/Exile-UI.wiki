# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Feature Overview
- load a jewel from the game or trade-site and see its effects across the whole skill-tree

- mark specific skill-tree and legion notables as desired, and the interface will show occurrences and overlaps for each socket on the tree
- quickly jump from socket to socket and see resulting notable modifications around them at a glance
- check legion mod descriptions and highlight the notables around the socket that have these mods
- save different configurations in up to five separate profiles and switch between them seamlessly
<br>

## User Interface
![Untitled 17](https://github.com/Lailloken/Lailloken-UI/assets/61888437/d96916c5-37b4-4b2c-9067-2db25a28c2ac)  
- the seed-explorer interface is divided into three parts:
  - top left: information on the jewel currently loaded

  - bottom left: overview-image of the passive tree
  - right side: a list of every modification of the current jewel type (when no socket is selected), or a list of the notables around a selected socket
<br>

## Usage
- this feature is accessed via the context-menu of timeless jewels
  - accessing it via the context-menu will automatically load the clicked jewel

  - while the explorer is open, new jewels can be loaded by omni-clicking them, or by clicking 'import' to load one from the clipboard

- the jewel sockets on the skill-tree overview can be clicked to show a list of resulting modifications to the notables around it

- hovering over legion notables and keystones shows tooltips with their descriptions  
![image](https://user-images.githubusercontent.com/61888437/178155055-0c4ac7c6-04e4-492a-b9dc-31b2d77bd23c.png)  

- when a socket is selected, clicking legion notables will highlight the affected notable(s) on the in-game passive tree (make sure it's open)

- right-clicking legion notables will apply teal highlighting to mark them as 'desired'

  - it is recommended to do that in the list on the right side (when no socket is selected) since it shows all modifications of a jewel type at once

  - marking mods as desired makes the passive-tree overview show number labels (teal) next to the jewel sockets which indicate how many notables around them will be affected by these mods with the current seed

- right-clicking skill-tree notables in the right list will mark them as prioritized and highlight them in green

  - marking notables as prioritized makes the passive-tree overview show number labels (yellow) next to the jewel sockets which indicate how many prioritized notables will be affected by desired/prioritized legion notables with the current seed

- it's possible to save different configurations of highlighting in up to five different profiles

  - switch profiles by clicking the number labels in the top left: the profile currently active is marked in purple

  - reset a profile to the default configuration by long-right-clicking it