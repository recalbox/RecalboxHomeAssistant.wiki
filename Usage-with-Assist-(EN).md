
> Demonstration (fr) : https://youtube.com/shorts/TIOIKZNCbBE?si=my2BR19OPJmfDUWc  
> In this demo, I'm using an ESP32 S3 Audio Board from Waveshare, with ESP-Home yaml from https://github.com/sw3Dan/waveshare-s2-audio_esphome_voice/ by sw3Dan who made an amazing job

> Since v0.2.0, a script auto installs the sentences and sentences updates.
> Check the dashboard custom card to see if the HA needs a restarts to update the sentences.

#### Get current game

Examples :
  - "What's the current game on Recalbox?"
  - "Which game is running on the Recalbox?"
  - "Quel est le jeu en cours [sur recalbox]"
  - "A quoi je joue [sur recalbox]"
  - "Qu'est-ce qui tourne sur la recalbox"
  - "Quel jeu est lancé [sur recalbox]"
  - "Quel est le jeu lancé [sur recalbox]"

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/currentGameAssist.png?raw=true)


#### Launch a game

Examples :
  - "Launch Sonic 3 on megadrive"
  - "Run Final Fantasy on Playstation"
  - "Start Mario on Nintendo 64 on Recalbox"
  - "Play Mario on Nintendo 64 on Recalbox"
  - "Recalbox lance Pokemon Jaune sur Game Boy"
  - "Recalbox lance Mario 64 sur nintendo 64"
  - "Joue à Mario 64 sur la Nintendo 64 sur Recalbox"
  - "Lance Mario 64 sur la Nintendo 64"
  - "Lance Sonic 1 sur megadrive"

  ![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/launchGame.png?raw=true)

> The search ignores case, and can find roms with words in between your search.
> Example : Searching for "Pokemon Jaune", can find the rom "Pokemon - Version Jaune - Edition Speciale Pikachu".


#### Stop the current game


Examples :
  - "Quit the current game"
  - "Stop the game on Recalbox"
  - "Arrête le jeu en cours sur Recalbox"



#### Pause/Resume the current game


Examples :
  - "Pause the current game"
  - "Resume the game on Recalbox"
  - "Mets le jeu en pause"


#### Take a screenshot

You can make a game screenshot, simply pushing the screenshot button on your dashboard.  
You can also make a screenshot via Assist. 

Examples :
  - "Take a screenshot of the game"
  - "Make a game screen shot"
  - "Prends une capture d'écran du jeu"
  - "Fais un screenshot du jeu"

> We try doing the screenshot in two ways :
> - trying first a UDP command screenshot, which is more integrated
> - if fails because of wrong port, then it tries using API.  
>   Note about API : on Recalbox 9.2.3 on Raspberry Pi 3, the screenshots via API are broken (also in the Recalbox Web Manager). That's why I chose UDP first.


#### Save current game state

Examples :
- "Save the current game"
- "Save my game state on Recalbox"
- "Enregistre la partie en cours"
- "Enregistre mon jeu"
- "Sauvegarde ma partie"


#### Load last game state

Examples :
- "Load my last game state"
- "Load the last save"
- "Recharge ma sauvegarde du jeu"
- "Recharge la dernière partie"


#### Turn OFF recalbox

> This uses the Home Assistant intent to turn OFF the Recalbox, recognized as a switch.
> Please ensure that you give an easy name of your Recalbox Entity, to help
> Home Assistant Assist to recognize the device you want to turn OFF.

Examples :
- "Turn off Recalbox"
- "Eteins Recalbox"


#### Quit Kodi

> This uses port 8081 by default. It only works if Kodi is currently running.

Examples :
- "Quit Kodi"
- "Exit Kodi"

