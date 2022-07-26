## General Info
- categories: QoL, planning, reminder

- description: a notepad to take notes, and text-widgets that can be used like sticky-notes

  - the notepad text is saved and carries over between sessions

- UI elements: notepad button ![notepad](https://user-images.githubusercontent.com/61888437/180990704-19861b27-6b77-414f-8825-ce133d4a457f.jpg), text-widgets

  - the button and widgets can be placed anywhere within the client-window by dragging
<br>

## Requirements
- none
<br>

## Setup
- open the settings menu (by clicking the LLK-UI panel or typing .llk into chat)

- go to the notepad section and enable the feature

- a sample window will open which shows what the current text and widget settings look like

  - adjust widget-opacity, text size and color to your liking

- the notepad button ![notepad](https://user-images.githubusercontent.com/61888437/180990704-19861b27-6b77-414f-8825-ce133d4a457f.jpg) can be resized in this menu as well
<br>

## Usage: inputs
- clicking the notepad button will hide/show the notepad or widgets

- right-clicking the button will toggle between notepad and widget mode

- pressing ESC while the notepad is active will hide it
<br>

## Usage: general
- the text is saved automatically whenever the window is toggled

- right-clicking the notepad button will turn the regular notepad window into a movable text-widget

![image](https://user-images.githubusercontent.com/61888437/181007011-738ab47c-52f1-475a-8b96-7275b5f1aeb3.png)

  - the widget is automatically resized to the size of the text and positioned on the left of the client-window

  - it has a small square in one corner which can be dragged to reposition the widget

  - text-widgets themselves don't block clicks, it's just the small square that's clickable

- hash-signs (#) can be used as bullet points to divide the text into blocks

- when the text contains hash-signs, right-clicking the notepad button will show a context-menu with widget options

  - simple: same as a regular widget, but the text-block before the hash-sign will not be included in the widget

    ![image](https://user-images.githubusercontent.com/61888437/181013383-6521ecec-35e8-47bf-9855-fe801f9a8bcd.png)

  - multi: create an individual widget for each hash-sign bullet point

    ![image](https://user-images.githubusercontent.com/61888437/181014490-6857268d-488b-4aa0-8602-9625bd5deea5.png)

  - grouped: create a single widget with pages for each hash-sign bullet point

    ![image](https://user-images.githubusercontent.com/61888437/181016124-7c7a46b3-99c1-467d-931c-11e87f5cc1a7.png)

  - simple & multi: right-clicking the small square will close the widget

  - grouped: right-click the small square to switch to the next page, left click to go back one page

    - grouped widgets can only be closed/hidden by clicking the notepad button
<br>

## Remarks
- I created this as a quick alternative to writing down notes, plans, or reminders on paper or in a text file

- this was overhauled in v1.27.0 to be much more versatile