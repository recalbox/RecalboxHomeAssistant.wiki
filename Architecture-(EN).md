## Architecture

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/RecalboxHomeAssistantArchitecture.png?raw=true)

### Recalbox to Home Assistant

On the Recalbox, a script listens on local events, based on [Scripts sur événements d'EmulationStation | Recalbox Wiki](https://wiki.recalbox.com/fr/advanced-usage/scripts-on-emulationstation-events) .
The scripts reads the needed data for game information, and sends a message to Home Assistant with JSON data.
Home Assistant can then update its "Recalbox" entity with the current game.

> The attributes read by Home Assistant are, through this JSON :
> - `game`
> - `console`
> - `rom`
> - `genre`
> - `genreId`
> - `imageUrl`
> - `recalboxIpAddress`
> - `recalboxVersion` : Version of the Recalbox OS
> - `hardware` : Device running the Recalbox
> - `scriptVersion` : Version of the integration script in the Recalbox


### Home Assistant to Recalbox

On Home Assistant, orders are sent to Recalbox via API and UDP commands :
- Stop, reboot, screenshot commands via API
- Game list via API
- Launch a game via UDP

Assist integration for voice/text control has also been implemented in order to
control, get information, or find a game to launch.  
It uses the same services just listed.
