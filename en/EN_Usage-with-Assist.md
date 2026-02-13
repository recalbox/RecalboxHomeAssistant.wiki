
> Demonstration (fr) : https://youtube.com/shorts/TIOIKZNCbBE?si=my2BR19OPJmfDUWc  
> In this demo, I'm using an ESP32 S3 Audio Board from Waveshare, with ESP-Home yaml from https://github.com/sw3Dan/waveshare-s2-audio_esphome_voice/ by sw3Dan who made an amazing job

> Since v0.2.0, a script auto installs the sentences and sentences updates.
> Check the dashboard custom card to see if the HA needs a restarts to update the sentences.

## Get current game

Examples :
  - "What's the current game on Recalbox?"
  - "Which game is running on the Recalbox?"

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/currentGameAssist.png?raw=true)


## Launch a game

Examples :
  - "Launch Sonic 3 on megadrive"
  - "Run Final Fantasy on Playstation"
  - "Start Mario on Nintendo 64 on Recalbox"
  - "Play Mario on Nintendo 64 on Recalbox"

  ![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/launchGame.png?raw=true)

> The search ignores case, and can find roms with words in between your search.
> Example : Searching for "Pokemon Jaune", can find the rom "Pokemon - Version Jaune - Edition Speciale Pikachu".


## Stop the current game


Examples :
  - "Quit the current game"
  - "Stop the game on Recalbox"



## Pause/Resume the current game


Examples :
  - "Pause the current game"
  - "Resume the game on Recalbox"


## Take a screenshot

You can make a game screenshot, simply pushing the screenshot button on your dashboard.  
You can also make a screenshot via Assist. 

Examples :
  - "Take a screenshot of the game"
  - "Make a game screen shot"

> We try doing the screenshot in two ways :
> - a UDP command screenshot
> - an API call
>
> Before v1.6.5, we tried to send the UDP command, and if it failed, then we tried with API, no matter the device.  
> Since v1.6.5, it depends on the hardware :
> - if Raspberry Pi 3, we try first via UDP, and else API
> - on other devices, we try first API, and else UDP


## Save current game state

Examples :
- "Save the current game"
- "Save my game state on Recalbox"


## Load last game state

Examples :
- "Load my last game state"
- "Load the last save"


## Turn OFF recalbox

> This uses the Home Assistant intent to turn OFF the Recalbox, recognized as a switch.
> Please ensure that you give an easy name of your Recalbox Entity, to help
> Home Assistant Assist to recognize the device you want to turn OFF.

Examples :
- "Turn off Recalbox"


## Quit Kodi

> This uses port 8081 by default. It only works if Kodi is currently running.

Examples :
- "Quit Kodi"
- "Exit Kodi"

