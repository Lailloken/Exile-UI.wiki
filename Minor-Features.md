## Alarm-timer overlay
### Interface
![image](https://user-images.githubusercontent.com/61888437/165960269-4a94ffa5-e893-45bd-a5dc-290b1f4f8bf1.png) ![image](https://user-images.githubusercontent.com/61888437/165960365-8b22b50d-2128-49c1-8bc2-20e52e1c8f5a.png)

### How to Set up
- enable alarm-timer in the settings menu
- click the clock icon in the LLK UI panel
- put the window into a position where you want the timer-overlay to be (the top-left corner is the anchor)
- set the timer to X minutes (max. 60) and press ENTER

### How to Hide/Reset
- once the timer is set, clicking on the clock icon will toggle between hidden and visible
- once the timer runs out, clicking on the clock icon will terminate it
- right-clicking the clock icon will always terminate the current timer, regardless of its status

### Timer & Overlay Behavior
- once the timer runs out, the overlay will unhide if hidden, start flashing, and start counting up to show how much time has passed since running out
- the script will not auto-exit when the PoE-client closes while a timer is running, i.e. a running timer will override the 'kill script after X minutes' setting in the settings menu
- if the timer runs out while the PoE-client is in the background or not running, the overlay will unhide and turn into a regular window that can be closed normally in order to stop the alarm

### Notes
- I included this as a quick alternative to setting a timer on the phone because I often lose track of time while playing PoE