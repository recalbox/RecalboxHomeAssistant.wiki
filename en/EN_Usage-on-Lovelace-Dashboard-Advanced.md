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
    computeDurationsData: |
      $ex {
        // https://github.com/dbuezas/lovelace-plotly-graph-card?tab=readme-ov-file#sharing-data-across-functions
        let durations = {};
        for (let i = 0; i < ys.length - 1; i++) {
          let currentValue = ys[i];
          if (!currentValue || ['unavailable', 'unknown', 'idle'].includes(currentValue.toLowerCase())) continue;
          let duration = (xs[i+1] - xs[i]) / (1000);
          // On cumule ici : si le jeu existe déjà, on ajoute la durée
          durations[currentValue] = (durations[currentValue] || 0) + duration;
        }
        vars.durationsData = durations;
      }
    x: $ex Object.keys(vars.durationsData)
    y: $ex Object.values(vars.durationsData)
    text: |
      $ex {
        return Object.values(vars.durationsData).map(totalSec => {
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
    textposition: inside
    hovertemplate: <b>%{x}</b><br>%{text}<extra></extra>
layout:
  height: 450
  barmode: stack
  margin:
    b: 200
    l: 30
  xaxis:
    type: category
    autorange: true
    categoryorder: total descending
    showgrid: false
    autotickangles: [0,90]
  yaxis:
    title: Durée (minutes)
    rangemode: tozero
    fixedrange: true
    showgrid: false
    visible: false
config:
  scrollZoom: false

```

If you have more than one Recalbox, set each useful entity, thet will be displayed as stacks if the same
game have been played on different Recalboxes.

<img src="https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsStack.png" width="300px"/>

Other examples are available to display stats on system usage (use the console `entity`, and change the `title`).




### Games playing duration pie chart

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsPie.png)

If you prefer pie chart instead of a bar chart, use this yaml :


```yaml
type: custom:plotly-graph
hours_to_show: 1d
title: Games playing duration (last 24h)
entities:
  - entity: sensor.game_2
    type: pie
    hole: 0.4
    computeDurationsData: |
      $ex {
        // https://github.com/dbuezas/lovelace-plotly-graph-card?tab=readme-ov-file#sharing-data-across-functions
        let durations = {};
        for (let i = 0; i < ys.length - 1; i++) {
          let currentValue = ys[i];
          if (!currentValue || ['unavailable', 'unknown', 'idle'].includes(currentValue.toLowerCase())) continue;
          let duration = (xs[i+1] - xs[i]) / (1000);
          // On cumule ici : si le jeu existe déjà, on ajoute la durée
          durations[currentValue] = (durations[currentValue] || 0) + duration;
        }
        vars.durationsData = durations;// Initialiser le tableau pull si ce n'est pas déjà fait
        if (!vars.pullArray) {
           vars.pullArray = Object.keys(durations).map(() => 0);
        }
        vars.durationToText = totalSec => {
          let h = Math.floor(totalSec / 3600);
          let m = Math.floor((totalSec % 3600) / 60);
          let s = Math.floor(totalSec % 60);

          let res = [];
          if (h > 0) res.push(h + "h");
          if (m > 0) res.push(m + "m");
          if (s > 0 || res.length === 0) res.push(s + "s");
          return res.join(" ");
        }
        vars.totalDurationText = vars.durationToText(Object.values(durations).reduce((acc, val) => acc + val, 0));
        vars.hoverEvent = (event) => {
          console.log("event:", event);
          const index = event.points[0].i;
          vars.pullArray = vars.pullArray.map((v, i) => (i === index && v==0.0) ? 0.2 : 0.0);
          console.log("vars.pullArray is now:", vars.pullArray);
        }
        vars.unhoverEvent = (event) => {
          console.log("event:", event);
          vars.pullArray = vars.pullArray.map(_ => 0.0);
          console.log("vars.pullArray is now:", vars.pullArray);
        }
      }
    labels: $ex Object.keys(vars.durationsData)
    values: $ex Object.values(vars.durationsData)
    pull: $ex vars.pullArray
    text: $ex Object.values(vars.durationsData).map(vars.durationToText)
    hovertemplate: <b>%{label}</b><br>%{text}<extra></extra>
    textinfo: label+text
    textposition: inside
    automargin: true
    insidetextorientation: auto
    on_click: $ex vars.hoverEvent
layout:
  height: 600
  staticPlot: false
  hovermode: closest
  transition:
    duration: 400
    easing: cubic-in-out
  legend:
    visible: true
    "y": -1
    itemclick: false
    itemdoubleclick: false
  margin:
    t: 20
    b: 0
    l: 20
  annotations:
    - text: $ex vars.totalDurationText
      captureevents: false
      showarrow: false
      x: 0.5
      "y": 0.5
      xref: paper
      yref: paper
      font:
        size: 14

```

