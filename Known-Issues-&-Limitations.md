## Clicking
- some mouse drivers/software may cause problems with (hold-)clicking UI elements

- if issues like these occur on your system, you will have to disable or close your mouse software to continue using this tool
<br>

## Severe performance drops
- an unknown combination of hardware and/or software may cause dramatic frametime spikes while the tool is running

- this is most probably related to the script using pixel-checks in the background to determine if a full-screen menu is open in the game
- I will try to mitigate the issue by making background pixel-checks optional. However, this means the script will be less smooth, and the user has to toggle overlays on and off manually<br>
<br>

## Uncommon resolutions: 768p, 1024p, and 1050p
- these resolutions caused rather big problems in archnemesis because they are (seemingly) not properly supported by the game-client

- using these resolutions will cause inconsistent rendering of icon and certain UI elements, which is problematic for any feature that relies on image recognition/detection
- I have thus decided to end official support for these resolutions, i.e. features will not be optimized to run smoothly
- the script will warn the user about the current resolution when started for the first time and suggest using a custom resolution. You can read a guide [HERE](https://github.com/Lailloken/Lailloken-UI/discussions/49)

## Screen-capping with the Windows snipping tool
- Windows versions older than 10 probably don't have the right snipping tool that this script uses for screen-capping when setting up cheat-sheets or image-checks

- every feature that uses the snipping tool has instructions on its wiki page on how to do the setup without the snipping tool