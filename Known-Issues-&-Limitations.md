## Clicking
- some mouse drivers/software may cause problems with (hold-)clicking UI elements

- if issues like these occur on your system, you will have to disable or close your mouse software to continue using this tool
<br>

## Severe performance drops
- an unknown combination of hardware and/or software may cause dramatic frametime spikes while the tool is running

- this is most probably related to the script using pixel-checks in the background to determine if a full-screen menu is open in the game
- I will try to mitigate the issue by making background pixel-checks optional. However, this means the script will be less smooth, and the user has to toggle overlays on and off manually<br>
<br>

## Overlays flash/toggle randomly
- it may happen that overlays flash/toggle randomly while moving your character

- this issue is due to the fact that 'name-plates' are rendered on top of the realm/instance panel in the top right (which the script pixel-checks in order to tell if the player is on the 'game-screen' or in a menu)  
![image](https://user-images.githubusercontent.com/61888437/170086798-3f6b0aee-75f1-4d96-9c3b-b4d0635544a9.png)  

  - I cannot fix this behavior, it's up to GGG to change that
<br>

## Non-standard & uncommon resolutions (custom-sized windowed-mode & 768p/1024p/1050p)
- these uncommon resolutions caused rather big problems in archnemesis because they are (seemingly) not properly supported by the game-client

- using these resolutions will cause inconsistent rendering of icons and certain UI elements, which is problematic for any feature that relies on image recognition/detection
- I have thus decided to end official support for these resolutions, i.e. the script refuses to run at these resolutions
- though I haven't tested it, it is highly likely that this also happens in custom-sized windowed-mode
- the officially-supported vertical resolutions are 720p, 900p, 1080p, 1200p, 1440p, 1600p, 1800p, and 2160p
- the script will warn the user about the current resolution when launched and suggest using a custom resolution. You can read a guide [HERE](https://github.com/Lailloken/Lailloken-UI/discussions/49)
<br>

## Screen-capping with the Windows snipping tool
- Windows versions older than 10 probably don't have the right snipping tool that this script uses for screen-capping when setting up cheat-sheets or image-checks

- every feature that uses the snipping tool has instructions on its wiki page on how to do the setup without the snipping tool