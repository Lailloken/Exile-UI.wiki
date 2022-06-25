## Alarm-timer Overlay
- Interface  
![image](https://user-images.githubusercontent.com/61888437/165960269-4a94ffa5-e893-45bd-a5dc-290b1f4f8bf1.png) ![image](https://user-images.githubusercontent.com/61888437/165960365-8b22b50d-2128-49c1-8bc2-20e52e1c8f5a.png)  

- Setup
  - enable alarm-timer in the settings menu

  - click the clock icon in the LLK UI panel
  - put the window into a position where you want the timer-overlay to be (the top-left corner is the anchor)
  - set the timer to X minutes (max. 60) and press ENTER

- Hide/Reset the timer
  - once the timer is set, clicking on the clock icon will toggle between hidden and visible

  - once the timer runs out, clicking on the clock icon will terminate it
  - right-clicking the clock icon will always terminate the current timer, regardless of its status

- Timer & Overlay Behavior
  - once the timer runs out, the overlay will unhide if hidden, start flashing, and start counting up to show how much time has passed since running out

  - the script will not auto-exit when the PoE-client closes while a timer is running, i.e. a running timer will override the 'kill script after X minutes' setting in the settings menu
  - if the timer runs out while the PoE-client is in the background or not running, the overlay will unhide and turn into a regular window that can be closed normally in order to stop the alarm

- Remarks
  - I included this as a quick alternative to setting a timer on the phone because I often lose track of time while playing PoE
***
## Notepad & Overlay
- Interface  
![image](https://user-images.githubusercontent.com/61888437/165969218-dff53584-6fbf-4c55-bbca-ea27f918aca5.png) 
![image](https://user-images.githubusercontent.com/61888437/165969262-fb0bdac5-39ea-4755-a0fa-8fc97b32a8d1.png)  

- Setup
  - enable notepad in the settings menu

  - click the scroll icon in the LLK UI panel
  - resize the window to your liking and type your notes

- How to Hide/Toggle
  - closing the window or clicking the scroll icon will save the text and hide the window

  - right-clicking the scroll icon will toggle between edit and overlay mode if the text is not blank
    - the overlay will auto-size to fit the text that was typed in

    - the top-left corner of the window serves as the anchor when toggling between modes

- Remarks
  - I included this as a quick alternative to writing down notes, plans, or reminders on paper or in a text file
***
## Gwennen Regex
- requires 'Gwennen' image-check to be set up

- hover the cursor over Gwennen's search-field and press the omni-key (default: middle mouse) to paste a saved regex-string

- with Gwennen's gamble window open, long-press the omni-key to open a window to generate a new string and save it for later use

  - click the link to open the Gwennen regex generator by xanthics in your browser

  - after copying the generated string, paste it into the field under the link you clicked previously
***
## Orb of Horizons Tooltips
- long-pressing the omni-key while hovering over an orb of horizons will show a small panel with a list of maps and their natural tier
  - while holding the omni-key, press a letter to show the list of maps that start with that letter

- long-pressing the omni-key while hovering over a map will show a small panel with a list of maps this one can change into

- Remarks
  - before horizon-ing a map I don't like, I use this to check if that map can change into something worse and how probable that would be
***
## Improved Beastcrafting Search
- requires 'bestiary' image-check to be set up
- omni-clicking the search-field in the beastcrafting window will show a context menu with shortcuts for clearer flask-mod searching