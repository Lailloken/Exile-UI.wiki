# v1.30.6 has moved to this repo: [Lailloken UI Legacy](https://github.com/Lailloken/Lailloken-UI-Legacy)
# To continue using it, you should install the v1.30.6 release from there because it has updated wiki-links for the settings menu that point to the correct wiki
<br>

## Feature Overview
- set up pixel-precise frames to 'project' the enclosed screen-area onto a different part of the screen

- frames can be individually customized: size, aspect ratio, and opacity
- clicks will not be blocked, so they can be placed near the center of the screen
<br>

## User Interface & Settings
- this feature has no specific UI-elements other than the individual frames set up by the user

- it has its own section in the settings menu, with toggle and customization options
<br>

## Setup
- open the `clone-frames` section of the settings menu

- enter a unique name into the edit-field and click `add new`: the frame will appear in the list underneath
- click the frame's `edit` button to enter edit-mode:
  - this will activate the section below and make the buttons usable  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/df19d0cd-deb3-4fb4-a5c9-6fe0202232d3)

  - the source frame will appear in the top-left corner of the client, the target frame at the top edge: they now also have colored corners that each correspond to a number-key  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b6b15cd6-54aa-47d1-88de-e2128f8f981f)

- how to move frames:
  - move the cursor to the top-left corner of the area you want to clone, then hold 1 to move the blue corner there  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f27565af-02fd-4b42-b41e-96ceef611da8)

  - use the arrow-keys to move the corner by 1 pixel for fine-tuning, holding control increases the distance to 10 pixels
  - move the cursor to the bottom-right corner of the area to be cloned and hold 2 to move the red corner there, then use arrow-keys for fine-tuning  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ef0188bd-8598-4245-88a9-b74cfe61fb50)

  - move the cursor to the destination area and hold 3 to move the yellow corner there, then use arrow-keys for fine-tuning
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ba35fdfc-df48-48f1-b281-f6da6c45312b)

  - you can jump back and forth between corners for fine-tuning by (short) pressing their number-keys
  - choose scale and opacity settings, then click `save`
<br>

- important notes:
  - theoretically, you can create as many frames as you want, but that will obviously have performance implications

  - optimize your layouts in the game first before cloning (example: if you only need to clone two flasks/skills, put them next to each other in game and clone them with a single frame, instead of using two separate ones)
<br>