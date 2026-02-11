## Advanced usage of dashboard

### Usage/history chart

If your Home Assistant uses the state history, then you can display the history of changes of
your Recalbox status, game, and system. You can then check which games or systems are the most
used, how long, etc.

To see this history, use the History main menu from Home Assistant, or create a
lovelace dashboard card, with this yaml content (that you must adapt with your own texts and entites) :

```yaml
title: Historique Recalbox (2h)
type: history-graph
hours_to_show: 2
entities:
  - entity: switch.recalbox_recalbox_local
    name: Etat
  - entity: sensor.recalbox_console
    name: Console
  - entity: sensor.recalbox_game
    name: Jeu
logarithmic_scale: false

```

