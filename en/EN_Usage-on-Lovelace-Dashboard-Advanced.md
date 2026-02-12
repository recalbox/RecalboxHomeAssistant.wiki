## Advanced usage of dashboard

### Usage/history timeline chart

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsTimeline.png)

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

### Games playing duration histogram

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurations.png)

Here, we are using https://github.com/dbuezas/lovelace-plotly-graph-card to display easily
a chart based on our entities history.

If not installed yet, you'll need to install it on HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=dbuezas&repository=lovelace-plotly-graph-card&category=lovelace)

Then, go to your dashboard and create a new card, and edit it in yaml mode with this data (adapt to your entity name "sensor....") :


```yaml
type: custom:plotly-graph
hours_to_show: 1d
title: Games playing duration (last 24h)
entities:
  - entity: sensor.game_2
    type: bar
    x: |
      $ex {
        // https://github.com/dbuezas/lovelace-plotly-graph-card
        let durations = {};
        for (let i = 0; i < ys.length - 1; i++) {
          let game = ys[i];
          if (!game || ['unavailable', 'unknown', 'idle'].includes(game.toLowerCase())) continue;
          let duration = (xs[i+1] - xs[i]) / (1000 * 60);
          // On cumule ici : si le jeu existe déjà, on ajoute la durée
          durations[game] = (durations[game] || 0) + duration;
        }
        return Object.keys(durations); // Renvoie les noms des jeux
      }
    "y": |
      $ex {
        let durations = {};
        for (let i = 0; i < ys.length - 1; i++) {
          let game = ys[i];
          if (!game || ['unavailable', 'unknown', 'idle'].includes(game.toLowerCase())) continue;
          let duration = (xs[i+1] - xs[i]) / (1000 * 60);
          durations[game] = (durations[game] || 0) + duration;
        }
        return Object.values(durations); // Renvoie les minutes cumulées
      }
    text: |
      $ex {
        let durations = {};
        for (let i = 0; i < ys.length - 1; i++) {
          let game = ys[i];
          if (!game || ['unavailable', 'unknown', 'idle'].includes(game.toLowerCase())) continue;
          let duration = (xs[i+1] - xs[i]) / 1000; // on travaille en secondes ici
          durations[game] = (durations[game] || 0) + duration;
        }

        return Object.values(durations).map(totalSec => {
          let h = Math.floor(totalSec / 3600);
          let m = Math.floor((totalSec % 3600) / 60);
          let s = Math.floor(totalSec % 60);

          let res = [];
          if (h > 0) res.push(h + "h");
          if (m > 0) res.push(m + "m");
          if (s > 0 || res.length === 0) res.push(s + "s");
          return res.join(" ");
        });
      }
    hovertemplate: <b>%{x}</b><br>%{text}<extra></extra>
layout:
  height: 450
  margin:
    b: 200
    l: 30
  xaxis:
    type: category
    autorange: true
    categoryorder: total descending
    showgrid: false
  yaxis:
    title: Durée (minutes)
    rangemode: tozero
    fixedrange: true
    showgrid: false
    visible: false
config:
  scrollZoom: false
```

Other examples are available to display stats on system usage (use the console entity, and change the title).
