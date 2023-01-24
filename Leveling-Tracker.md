## General info
- [user-requested](https://github.com/Lailloken/Lailloken-UI/discussions/88), and based on leveling-guides generated via [exile-leveling](https://heartofphos.github.io/exile-leveling/) created by [HeartofPhos](https://github.com/HeartofPhos), who has been a huge help and implemented an export-feature based on this request

- categories: QoL, leveling

- description: set of features that track your leveling and campaign progress

- sub-features: dynamic leveling-guides, gear tracker, gem search-strings

- UI elements: leveling-tracker button ![image](https://user-images.githubusercontent.com/61888437/184589084-0c5bc62c-8602-45f4-89e3-9316ec00ceb6.png)

  - the button can be placed anywhere within the client-window by dragging

- general inputs:

  - clicking the tracker button will show/hide the guide overlay

  - right-clicking the tracker button will show/hide the gear tracker
<br>

## Requirements
- gem search-strings: vendor image-check has to be set up in the screen-checks menu
<br>

## Initial Setup
![image](https://user-images.githubusercontent.com/61888437/184589541-63002564-eb8f-4019-b740-35d7da23f968.png)

- open the LLK-UI settings menu and click leveling tracker

- enable the feature by checking the box, a leveling-tracker button ![image](https://user-images.githubusercontent.com/61888437/184589084-0c5bc62c-8602-45f4-89e3-9316ec00ceb6.png) will appear at the bottom edge of the screen

  - this button can be resized in the settings menu and re-positioned by dragging

  - left-clicking the button will toggle the dynamic guide-overlay

  - right-clicking the button will toggle the gear tracker

- UI settings can be changed once a guide has been imported
<br>

## Dynamic leveling-guide: info
![image](https://user-images.githubusercontent.com/61888437/184347444-0ee91762-4255-4f06-ab4f-11ac99b0ee92.png)

- generate leveling guides with [exile-leveling](https://heartofphos.github.io/exile-leveling/) created by [HeartofPhos](https://github.com/HeartofPhos) and import them into LLK-UI

- these overlays will track your campaign-progress and adjust dynamically

- it has built-in QoL for buying gems: you can press CTRL-F-V while the vendor window is open to paste a string into the search-field to highlight them automatically

  ![image](https://user-images.githubusercontent.com/61888437/184497513-bfdb6ab2-0288-4e77-8da3-2fd19708be93.png)
<br>

## Dynamic leveling-guide: setup
- open [exile-leveling](https://heartofphos.github.io/exile-leveling/)

- if you want to import a PoB-build with gems, click 'build' at the top of the UI

- when you're done, click the menu button and '3rd-party export'

  ![image](https://user-images.githubusercontent.com/61888437/214361526-41ea39db-9ec9-40c1-90ce-f0a366975b37.png)

- tab into the game, open the LLK-UI settings menu, go to leveling tracker, and click 'import guide'
<br>

## Dynamic leveling-guide: usage
- after successfully importing a guide, you can left-click ![image](https://user-images.githubusercontent.com/61888437/184589084-0c5bc62c-8602-45f4-89e3-9316ec00ceb6.png) to toggle the overlay:

  ![image](https://user-images.githubusercontent.com/61888437/184589813-90c09f12-af56-4ef9-917e-8bc39806c3aa.png)

  - its UI settings (font size/color, opacity) can be changed in the settings menu while it's on screen

- it will show at the bottom edge of the screen by default but can also be set to show at the top

- it does not block clicks (except for the '<' and '>' buttons which are used to go to the previous/next page)

- most of the time, it will show multiple steps of the guide and refer to a specific location in the last line

  - once you enter that specific location the overlay will switch to the next page and show the following steps

  - the whole campaign can be played without having to interact with the overlay manually (unless you want to skip certain steps, or have to go back a few steps because you accidentally triggered a switch too early)

- important note: tracking is only active while the overlay is on screen, so it needs to be up permanently (otherwise you'll have to do some manual catching up)

- if a step includes buying gems from the vendor, you can press ctrl-f-v while the vendor window is open to highlight these gems

  ![image](https://user-images.githubusercontent.com/61888437/184591280-7a62f217-f6c6-46f4-a318-674358d7ef9d.png)

<br>

## Gear tracker: info
![image](https://user-images.githubusercontent.com/61888437/184586843-10fe30cb-1825-4d77-8927-62eef5b67505.png)

- this is mainly designed around twink-leveling but can be used in different ways

- you can add items to this UI, and it will notify you once you have reached their level requirements

  ![image](https://user-images.githubusercontent.com/61888437/184587152-fa4f10dc-411c-43cc-8a40-34e405ccbce2.png)

- importing a build via [exile-leveling](https://heartofphos.github.io/exile-leveling/) will automatically add all gems in that build to the tracker, so you don't have to do it manually
<br>

## Gear tracker: usage
- this can be used without importing a guide/PoB-build beforehand (but they will also add all included gems to the tracker automatically)

- right-click ![image](https://user-images.githubusercontent.com/61888437/184589084-0c5bc62c-8602-45f4-89e3-9316ec00ceb6.png) to toggle the gear tracker panel:

  ![image](https://user-images.githubusercontent.com/61888437/184593593-7be0bcee-9872-415c-8080-57a2bbadba63.png)

- this panel will always be positioned at the bottom-edge of the client-window

- while this panel is open, a small black square is visible somewhere around where the flashing skill-point button is (might differ from resolution to resolution, especially UltraWide, but it's somewhere in the bottom-left in the client-window):

  ![image](https://user-images.githubusercontent.com/61888437/184594454-19da4166-6968-4eb8-b91b-9583337bcb4c.png)

  - this panel shows the number of items that can now be equipped

  - in this state, this square can be repositioned by dragging (I would recommend putting it somewhere on top of the skill-point button because you look at it so regularly while leveling)

  - once the gear-tracker panel is closed, this small one will switch to only showing the number and being unclickable:

    ![image](https://user-images.githubusercontent.com/61888437/184587152-fa4f10dc-411c-43cc-8a40-34e405ccbce2.png)

- the drop-down list contains the most recent characters found in the client-log; select the one you're going to play
  - characters have to be at least level 2 to appear in this list

- while the gear tracker is open, omni-clicking items (default: middle mouse-button) will add them to the tracker

  - it may need additional work regarding which items to accept, so please provide feedback

- by default, the tracker will only show items up to 5 levels above your character's level in order to not be too cluttered

  ![image](https://user-images.githubusercontent.com/61888437/184816697-ec67a9a6-2c5b-4aa3-8117-878101497a9f.png)

  - equippable items will be highlighted in green

  - left-click items to highlight them in game (for vendors or stash)

  - right-click items to remove them from the tracker

  - click the 'select character' label to highlight all green items (may not work correctly if too many items are green)

- the tracker can be closed by pressing ESC

- unlike the leveling-guide overlay, this panel is not meant to be on screen all the time (only open it if the indicator shows that gear is ready)
<br>

## PoB gem notes
- importing a guide with gems from exile-leveling will also import available notes on specific gems

  ![image](https://user-images.githubusercontent.com/61888437/206694951-de524bc2-d575-468e-be2f-d3c8547b1df9.png)

- long-pressing the omni-key while hovering over a gem will open a tooltip displaying the note
  - while the tooltip is open, a regular omni-click is enough to open the next tooltip for another gem

  - pressing ESC will close the tooltip
<br>

## Gem search-strings: info
- highlights all required gems for an imported build in the vendor window

- this is meant to be used for pre-/bulk-purchasing gems when starting a new character, or when switching guides halfway through
<br>

## Gem search-strings: setup
- requires 'vendor' image-check to be set up (limitation: Hideout-Lilly and Campaign-Lilly use different vendor windows)

  - if you use search-strings for general vendors, you'll have to buy gems from Act 10 Lilly when using the tracker-gems string

  - if you don't use search-strings for general vendors, you can calibrate the 'vendor' image-check with Hideout-Lilly's window
<br>

## Gem search-strings: usage
- when importing a guide for a build with gem information via [exile-leveling](https://heartofphos.github.io/exile-leveling/), an advanced search-string with all gems will be created automatically

- omni-clicking when a vendor-window is open will show the 'tracker gems' option in the context-menu (or execute it immediately if no other option is enabled):

  ![image](https://user-images.githubusercontent.com/61888437/184497751-1323e998-248a-4b15-930f-a2ba008da0e4.png)

- this search-string will highlight gems for each individual gem-tab in the vendor window in sequence

  - open the first vendor-tab and press the omni-key (click 'tracker gems' if the context-menu opens)

  - if gems are highlighted, buy them; if none are highlighted, switch vendor-tabs until you find highlighted gems and buy them

  - scroll down once: if gems are highlighted, buy them; if not, switch tabs again

  - repeat until every required gem has been bought
<br>

## Remarks
- using exile-leveling guides in dynamic overlays was user-requested, and I found that idea interesting enough to persue implementation (I also wanted to do something with the client-log, so this was a good opportunity)

- this quickly became a trip to Struggle Town because of miscommunication with the creator of exile-leveling, which almost made me drop this implementation

- the gear tracker and gem search-strings were random ideas and kept me going eventually