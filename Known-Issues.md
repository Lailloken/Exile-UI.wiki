work in progress

## General
### Clicking
Some mouse drivers/software may cause problems with (hold-)clicking UI elements. If issues like these occur on your system, you will have to disable or close your mouse software to continue using this tool.
<br>
<br>

### Graphical filters/post-processing
Using graphical filters or post-processing via ReShade, Nvidia Freesyle, or similar may cause the tool to work inconsistently or incorrectly. This may manifest as the overlay opening and closing on its own randomly, or scans not working. If you experience these issues, you will have to disable filters or post-processing for PoE and set the tool up from scratch, i.e. do a clean install.
<br>
<br>

### GeForce Now: fluctuating image quality
Being a streaming-based gaming solution, GeForce Now's fluctuating image quality may impact how well the script is able to detect the archnemesis inventory. This manifests as the overlay not showing when the archnemesis inventory is open. v1.21.4 introduced a workaround for situations like these which enables the user to make the script's pixel check less strict.
- open the ini\config.ini file and change the 'variation' value from 0 to 15. Save the file and restart the script
- if the issues remain, re-do this and increase the value by 5 until the tool is able to detect the inventory reliably  
![notepad, geforce now](https://user-images.githubusercontent.com/61888437/157830289-31b15865-364d-4745-ad8f-9015e7e58a84.jpg)<br>
<br>

### Severe performance drops
An unknown combination of hardware or software may cause dramatic frametime spikes while the tool is running
- v1.20.4 introduced a fallback mechanic that can be used in this situation: it replaces the automatic background pixel check with a manual pixel check triggered by the in-game archnemesis hotkey
- open the Fallback.ahk file in a text editor and follow the instructions inside; save it afterwards
- open the ini\config.ini file and change fallback=0 to fallback=1 (add the line in the PixelSearch section if the value doesn't exist yet); save it afterwards
- from now on, the overlay will behave as follows:
   - whenever you open the archnemesis inventory by using the in-game hotkey, the overlay will automatically show up
   - opening the inventory by clicking the statue will require you to press the hotkey to make the overlay appear
   - whenever the inventory closes, the overlay will disappear automatically (no matter how it was opened)
   - the frametime spikes will persist while interacting with the inventory but disappear immediately after it is closed
<br>

### Uncommon resolutions
Uncommon resolutions (768p, 1024p, and 1050p, and maybe more) have very inconsistent image detection because of how the game client renders the archnemesis icons at these resolutions. There is a big variance in how the very same icon is rendered, depending in which inventory row or column the item is placed. This leads to the user having to train the tool multiple times for the same icon.
- the tool is still usable at these resolutions and should still recognize every mod and recipe, but it will take more time and effort since the pool of archnemesis mods is effectively multiplied by the number of different ways the game renders a single icon

   ![PoE rendering](https://user-images.githubusercontent.com/61888437/155091150-bef763d7-078d-4663-89f9-edc044a7ebe3.png)  
   (Two Gargantuans at 1050p, only two columns apart in the inventory. The areas around the noses and eyes are visibly different, which makes the scanner recognize it as two different icons)

Workaround: [custom resolution](https://github.com/Lailloken/Lailloken-UI/discussions/49)  
<br>
<br>

## Archnemesis
### Misclicking a mod when training the scanner

In case you misclick while training the scanner, right-click the help button (?) to open the tool's image folder. Delete the image file with mismatched icon and name, and re-scan your inventory to initiate training for the specific icon again.
<br>

### Scanner doesn't recognize icons after training

An outdated installation of AutoHotkey on your system may cause the scanner to not work correctly, without showing any obvious signs of error. Updating AutoHotkey usually fixes this issue.