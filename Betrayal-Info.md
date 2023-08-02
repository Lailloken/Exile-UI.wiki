# under construction for v1.50, which will soon release as beta
# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Feature Overview
- single-click overlay to quickly check syndicate rewards

- easy customization: adapt reward-rankings to your preferences or the trade-meta on the fly
- optional (setup required): show rewards by hovering over a syndicate member in game
- optional (setup required): tracks the whole board and highlights members who have to move and those who are in the optimal position
<br>

## User Interface & Settings
- main UI-elements:
  - syndicate overview as an overlay while holding the omni-key on the syndicate board
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b84e6bc6-5571-4a82-b1f9-597ee2c2daf8)

- this feature has its own section in the settings menu, with UI and customization options
<br>

## Requirements
- the `betrayal` image-check has to be set up in the `screen-checks` section of the settings menu
<br>

## Usage without calibration
- the overlay is accessed by holding the omni-key (default: middle mouse) when the syndicate board is up

- hover over a name in the overview to display that member's rewards underneath
- hover over a specific reward and press 1-3 to apply highlighting, or space to remove it
<br>

## Usage with calibration
- if you have calibrated the image-recognition for every member and each division, the rewards will show underneath the cursor while hovering over a members display-card (and the current division will be highlighted in gray)  
  ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/27d75ef4-a6b2-4772-be93-2599af1ccd5e)

- additionally, that member and their position will be tracked and automatically placed into the right spot in the overview
- the overview uses text-highlighting to show whether current constellations are good or not
  - green highlighting on a member means that they are in the optimal position, and that there is no spot with a better reward

  - red highlighting on a member means that they have better rewards elsewhere
  - green highlighting on a division means that it has reached its optimal state, and that each preferred T1 position is "occupied"
  - NOTE: neutral (white) rewards have no weighting, i.e. they are not worse than T1 but also not better than T3
<br>

## Image recognition: setup & calibration
- in order to use image recognition, you have to screen-cap an image for each individual syndicate member and one for each division (there is an example video at the end of this section)

- hold right-click and press the omni-key **`while hovering over a syndicate member`** to initiate screen-capping

- the Windows snipping tool will open with which to screen-cap a specific part of the member's 'display card'  
![image](https://user-images.githubusercontent.com/61888437/170977692-8d649452-4934-4445-ab1a-c53bf10d3b93.png) ![image](https://user-images.githubusercontent.com/61888437/170977542-56fdaf0e-57a7-4d79-bfff-be43cfb0430f.png)  
![image](https://user-images.githubusercontent.com/61888437/175092431-427106f0-cb84-4d67-a9f6-418c95cac51f.png)  

  - don't screen-cap the character themselves because the background is different depending on whether they are leader or not

  - if a name on the 'display card' has two lines, screen-cap the second line

  - try to screen-cap parts of the name that don't overlap with the image (yellow area in picture 2), while also avoiding the side-edges (use the discoloration of the parchment as a guide and add a little more distance to be safe)

  - from my testing, screen-capping parts of an area within the yellow box in the second picture is enough for image recognition to succeed

- a new window will open with a preview of the screen-cap and a dropdown-menu to select the corresponding member/division from  
![image](https://user-images.githubusercontent.com/61888437/175093074-98625f3f-8b38-487f-bd4c-e6a3d5b198d1.png)  

  - upon clicking an item on the list, the screen-cap will be saved and that member/division should be detectable via image recognition

- [example video](https://www.youtube.com/watch?v=TtrOUQWSDkE) of this process
<br>

## Compatibility: older Windows versions
- it is possible that Windows versions older than 10 don't have the snipping tool that this method of screen-capping uses

- you will have to take screenshots and do the snipping manually, then save the images as bitmap-files

  - the betrayal-info section in the settings menu has a button to open the image folder where the files have to be saved

  - the files need to contain the members'/divisions' names, e.g. aisling.bmp, leo.bmp, transportation.bmp etc.