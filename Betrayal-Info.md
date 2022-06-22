## User Interface
![image](https://user-images.githubusercontent.com/61888437/169817198-75f3e70e-0d15-4eb8-b4a9-5a748f67e900.png)

The betrayal-info feature has its own section in the settings menu which contains the following:
- option to enable image recognition

- font-size and panel opacity options

- search field to access info-sheets for individual syndicate members (to be used if you want to rank the rewards in your hideout instead of during encounters)

- shortcut to the betrayal image folder

Upon opening the betrayal-info section in the settings menu, the panels will show at the top of the screen  
![panels default](https://user-images.githubusercontent.com/61888437/169036074-12d4d0b5-a6bf-4035-a4bc-2fecf2c5a053.jpg)
***
## Feature Overview
- streamlined presentation of syndicate rewards that can be accessed quickly without alt-tabbing or covering large parts of the screen  
![image](https://user-images.githubusercontent.com/61888437/168897293-a78b30ed-f9e6-4ba4-81fa-125407659aa6.png)

- the entire info-sheet can be customized to suit your personal needs, or to adapt it to trade-meta changes  
![panels](https://user-images.githubusercontent.com/61888437/168901062-3308d557-91f5-4b95-ab64-e2d62f09cb82.png)

- simple search: look up the rewards for a specific syndicate member

- advanced search: illustration of reward changes when two members swap positions  
![Untitled 3](https://user-images.githubusercontent.com/61888437/169038498-901e01ac-32a9-4042-968e-c91055bb6c20.png)
***
## Requirements
- the 'betrayal' image-check has to be set up in the settings menu in order to use this feature
***
## Usage: simple search
- the info-sheet is accessed by pressing the omni-key (default: middle mouse) when the syndicate board is up

- a search field will open in the center of the screen; type a name and press ENTER to start the search

  - you can use short-forms of the names (minimum two letters), e.g. ai, ais, aisl, etc. for Aisling

  - the search field will remain open until closed, so you can put it to the side while mapping, then close it when the encounters are done

- four panels with reward information will appear at the top of the screen

- left-clicking a reward will change its color (clicks toggle between green, yellow, red), representing its ranking

- right-clicking a reward will change its color to white or teal, representing neutral and special (e.g. RNG) ranking
***
## Usage: advanced search
- you can also perform advanced searches by using a different search-keyword (for encounters where two members swap positions)  
![image](https://user-images.githubusercontent.com/61888437/169046436-718813f3-6cc0-459a-950e-40946fd10f7f.png)
 
- type in the name of the first member, followed by the division; add the name of the second member, followed by the other division

  - divisions can be shortened down to a single letter

  - for the example above, you would type something like "ai r le i" (without quotation marks) to get this result:  
![Untitled 3](https://user-images.githubusercontent.com/61888437/169038498-901e01ac-32a9-4042-968e-c91055bb6c20.png)
  - at a glance, you can tell that Aisling's move improves her rewards, whereas Leo's move makes his rewards worse
***
## Image recognition: setup
- in order to use image recognition, you have to screen-cap an image for each individual syndicate member

- long-press the omni-key **while hovering over a syndicate member**

- the Windows snipping tool will open with which you have to screen-cap a specific part of the member's 'display card'  
![image](https://user-images.githubusercontent.com/61888437/170977692-8d649452-4934-4445-ab1a-c53bf10d3b93.png) ![image](https://user-images.githubusercontent.com/61888437/170977542-56fdaf0e-57a7-4d79-bfff-be43cfb0430f.png)  

  - don't screen-cap the character themselves because the background is different depending on whether they are leader or not

  - if a name on the 'display card' takes two lines, screen-cap (parts of) the second line

  - try to screen-cap parts of the name that don't overlap with the image (yellow area in picture 2), while also avoiding the side-edges (use the discoloration of the parchment as a guide and add a little more distance to be safe)

  - from my testing, screen-capping parts of an area within the yellow box in the second picture is enough for image recognition to succeed

- a new window will open with a preview of the screen-cap and a dropdown-menu to select the corresponding member from  
![image](https://user-images.githubusercontent.com/61888437/169764392-b38dfe29-026c-4f50-9673-a3db512c0608.png)

  - upon clicking a name, the screen-cap will be saved and that member should be detectable via image recognition

- [example video](https://www.youtube.com/watch?v=2PWxhFZv2Qw) of this process
***
## Image recognition: usage
- this feature can also be used with image recognition instead of text-searches, but additional setup is required

- navigation and usage is a bit different in image-recogniton-mode:

  - you can hover over a syndicate member and press the omni-key to automatically load the corresponding info-sheet

  - long-pressing the omni-key will initiate screen-capping via the Windows snipping tool

  - advanced searches are performed by pressing shift + omni-key, which opens the regular search field (which automatically closes after each search in image-recognition mode)
***
## Compatibility: older Windows versions
- it is possible that Windows versions older than 10 don't have the snipping tool that this method of screen-capping uses

- you will have to take screenshots and do the snipping manually, then save the images as bitmap-files

  - the betrayal-info section in the settings menu has a button to open the image folder where the files have to be saved

  - the files need to contain the members' names, e.g. aisling.bmp, leo.bmp, etc.
***
## Remarks
- this is my take on cheat-sheets that go around on reddit, and on how to incorporate their information into the client

- I only use a single monitor and hate alt-tabbing, so that's how this came to be

- personally, I also find those cheat-sheets somewhat lacking in readability and presentation

- this is more or less a test run for potential info-sheets for future leagues/mechanics that are more complex than betrayal (but similar in structure)