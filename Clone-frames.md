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

  - this will activate the section below and make the UI-elements and hotkeys usable  
    ![image](https://github.com/user-attachments/assets/0e863448-4d31-4638-bcac-bf4efb84a9e8)

  - the source frame will appear in the top-left corner of the client, the target frame in the center of the top edge: they now also have colored corners that each correspond to a mouse-button
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/b6b15cd6-54aa-47d1-88de-e2128f8f981f)

- how to move frames:
  - move the cursor to the top-left corner of the area you want to clone (example: flask area), then left-click to move the blue corner there  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/f27565af-02fd-4b42-b41e-96ceef611da8)

  - move the cursor to the bottom-right corner of the area to be cloned and right-click to move the red corner there  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ef0188bd-8598-4245-88a9-b74cfe61fb50)

  - move the cursor to the destination area (example: underneath the character) and press the middle mouse-button to move the yellow corner there  
    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/ba35fdfc-df48-48f1-b281-f6da6c45312b)

  - for fine-tuning, hover over the edit-fields and scroll the mouse-wheel to change their values by 1: the corresponding corners will move by 1 pixel

    ![image](https://github.com/Lailloken/Lailloken-UI/assets/61888437/0c8306bb-38c1-4717-a069-8a5448c428b8)


  - choose scale and opacity settings, then click `save`
<br>

- important notes:
  - theoretically, you can create as many frames as you want, but that will obviously have performance implications

  - optimize your layouts before cloning: if you only clone two flasks/skills, put them next to each other in game and clone them with a single frame, instead of using two separate ones
<br>