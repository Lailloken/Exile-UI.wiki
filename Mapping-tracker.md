WORK IN PROGRESS

## General Info
- based on suggestions/requests by antoniocmf in [#50](https://github.com/Lailloken/Lailloken-UI/discussions/50), and GrimDawn-max in [#105](https://github.com/Lailloken/Lailloken-UI/discussions/105)

- categories: statistics, planning

- description: tracker feature to collect and log mapping data

- UI elements: tracker button ![image](https://user-images.githubusercontent.com/61888437/198682587-038907a8-2292-4fdf-8731-21cc00e211a8.png), tracker panel ![image](https://user-images.githubusercontent.com/61888437/198683793-f9a550b6-8bef-4d62-9163-916eddc479d1.png)


  - the button can be placed anywhere within the client-window by dragging

  - the panel is located in the corner between inventory and exp-bar
<br>

## Requirements
- optional loot tracking: 'stash' image-check has to be set up
<br>

## Initial Setup
![image](https://user-images.githubusercontent.com/61888437/198683051-2cf99af3-4c9d-40d0-b1ba-91eedfe7559b.png)

- this feature has a section in the settings menu with UI, and optional feature settings

- after enabling this feature, the tracker button and panel will show at the bottom edge of the screen

  - button and font sizes are adjustable

  - the panel should be positioned in the corner between inventory and exp-bar, and there are pixel-offsets in the settings to correct it for certain resolutions  
    ![image](https://user-images.githubusercontent.com/61888437/198684532-ff9938fc-48c2-41b8-b39b-e6d7c54af74f.png)  

<br>

## General Usage
- in its default state, the panel will read 'not tracking 00:00'

- once you enter an instance in your map device, the panel will show the name and tier of the instance, and the timer will start

- timer behavior:

  - leaving the instance will pause the timer, re-entering will resume it

  - the timer will also pause when the game-client is out of focus, so you can tab out or press the Windows key once to avoid logging AFK time (if you don't want to TP out, or need leave quickly)

- entering a new instance will save the logged data of the previous one, and the panel will be updated with the new name, tier, and timer

  - note: this also works if the new instance is using the same map-type as before (e.g. when running the same map-type over and over for target-farming)

  - this means the tracker runs passively in the background and doesn't require user input

- the logged data will also be saved automatically when the script closes, e.g. when you close the client at the end of a session

- logged data can also be saved manually by long-clicking the name on the panel (a green progress-bar will fill underneath while holding, to prevent misclicks)

  - this should be used when finishing a map, knowing you won't do another one after that (since only map-changes and closing the script trigger the auto-save)

- you can temporarily disable the tracker by right-clicking the tracker-button (the button will turn gray, and the panel will hide)

  - use this if you want to run something in-between without tracking, or when you need to enter someone else's map device and cannot finish your current map

  - NOTE: always use this in the same location, e.g. disable it in your hideout, do whatever has to be done, return to your hideout and enable it again there; disabling it in one location, then enabling it in another will desync the timer and lead to bad data
<br>

## Loot tracking
- if loot tracking is enabled, ctrl-clicked items will be listed in the tracker panel when stashing items  
  ![image](https://user-images.githubusercontent.com/61888437/198690318-48e9bdc2-05b1-4b5c-9d22-86516d02a953.png)

- ctrl-clicking will track loot if these criteria are met:

  - the panel is active, i.e. not showing 'not tracking 00:00'

  - the stash is on screen and the plaque at the top is clearly visible (the image-check has to be set up and positive)

  - the clicked item is on the right side of the screen, i.e. it is transferred from inventory to stash and not the other way around

- this list can be used to double-check whether data logging is working correctly

  - clicking items will remove them from the list (in case something was added accidentally)

- pressing ESC will restore the panel to the smaller size (the list will only be hidden, not deleted), adding more items will show the list again
<br>