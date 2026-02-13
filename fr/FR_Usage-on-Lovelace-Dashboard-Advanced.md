## Utilisation avancée du tableau de bord

### Utilisation/historique vue temporelle

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsTimeline.png)

Si votre Home Assistant persiste l'état de vos entités dans le temps, vous pouvez alors par
défaut afficher les historiques des états des entités telles que le status ON/OFF de votre
Recalbox, le jeu en cours, et la console. Vous voyez ainsi sur ce graphique quel jeu/console
a été lancé, quand, combien de temps...

Pour accéder à cet historique, allez dans le menu Historique depuis le menu principal dans Home Assistant,
ou créez une carte historique sur le tableau de bord, avec ce yaml comme exemple
(adaptez-le avec vos propres entités et textes) :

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

### Histogramme vertical des durées de jeux

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurations.png)

Nous utilisons ici l'intégration de https://github.com/dbuezas/lovelace-plotly-graph-card 
pour afficher des graphiques basés sur l'historique de nos entités.

Si vous ne l'avez pas encore, installez cette intégration de tableau de bord via HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=dbuezas&repository=lovelace-plotly-graph-card&category=lovelace)

Ensuite, allez dans votre tableau de bord, ajoutez une carte,
et éditez le yaml avec ce contenu (adaptez votre entité dans "sensor....", et vos textes) :


```yaml
type: custom:plotly-graph
hours_to_show: 1d
title: Durée d'utilisation des jeux (dernières 24h)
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
      }
    x: $ex Object.keys(vars.durationsData)
    "y": $ex Object.values(vars.durationsData)
    text: $ex Object.values(vars.durationsData).map(vars.durationToText)
    textposition: inside
    hovertemplate: <b>%{x}</b><br>%{text}<extra></extra>
layout:
  height: 450
  staticPlot: true
  dragmode: false
  barmode: stack
  transition:
    duration: 1000
    easing: cubic-in-out
  margin:
    b: 200
    l: 30
  xaxis:
    type: category
    autorange: true
    categoryorder: total descending
    showgrid: false
    autotickangles:
      - 0
      - 90
  yaxis:
    title: Durée (minutes)
    rangemode: tozero
    fixedrange: true
    showgrid: false
    visible: false
config:
  scrollZoom: false

```

Si vous avez plusieurs Recalbox, mettez l'entité jeu de chacune, pour voir un bar chart cumulé sur les jeux en commun.

<img src="https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsStack.png" width="300px"/>

Comme illustré, vous pouvez aussi désigner l'entité System (`entity`) pour voir les durées d'utilisation des
consoles (pensez alors à changer le titre `title`), ou l'adapter pour ne pas mesurer les durées,
mais compter les lancements.


### Histogrammes horizontaux

#### Alignement au centre

```yaml
type: custom:plotly-graph
hours_to_show: 1d
title: Durée d'utilisation des jeux (dernières 24h)
entities:
  - entity: sensor.game_2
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
        console.log('durations:',durations);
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

        // dimensions calculées
        vars.calculatedHeight = Object.keys(durations).length * 24 + 50;
        vars.dynamicMargin = vars.width;
      }
    type: bar
    orientation: h
    x: $ex Object.values(vars.durationsData)
    "y": $ex Object.keys(vars.durationsData)
    text: $ex Object.values(vars.durationsData).map(vars.durationToText)
    hovertemplate: <b>%{y}</b><br>%{text}<extra></extra>
layout:
  height: $ex vars.calculatedHeight
  staticPlot: true
  dragmode: false
  transition:
    duration: 1000
    easing: cubic-in-out
  margin:
    b: 20
    l: 30
    r: 220
    t: 20
  xaxis:
    title: Durée (minutes)
    rangemode: tozero
    showgrid: false
    visible: false
    autorange: reversed
    staticPlot: true
  yaxis:
    type: category
    categoryorder: total ascending
    showgrid: false
    side: right
config:
  scrollZoom: false

```

#### Alignement à gauche

```yaml
type: custom:plotly-graph
hours_to_show: 1d
title: Durée d'utilisation des jeux (dernières 24h)
entities:
  - entity: sensor.game_2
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
        console.log('durations:',durations);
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
        
        let keys = Object.keys(durations);
        // On crée les annotations dynamiquement
        vars.annotations = keys.map((name, i) => ({
          text: name,
          xref: "x",   // Référence à la largeur du graph (0 à 1)
          yref: "y",       // Référence à la position sur l'axe Y
          x: durations[name],         // Juste à droite de la zone de tracé (102%)
          y: name,
          xanchor: "left",
          yanchor: "middle",
          xshift: 10,
          showarrow: false,
          font: { size: 12 }
        }));

        // dimensions calculées
        vars.calculatedHeight = Object.keys(durations).length * 24 + 50;
        let cardWidth = hass.states['sensor.game_2']._element ? hass.states['sensor.game_2']._element.clientWidth : 400;
        console.log("cardWidth:", cardWidth);
        vars.dynamicMargin = 200;
      }
    type: bar
    orientation: h
    x: $ex Object.values(vars.durationsData)
    "y": $ex Object.keys(vars.durationsData)
    text: $ex Object.values(vars.durationsData).map(vars.durationToText)
    hovertemplate: <b>%{y}</b><br>%{text}<extra></extra>
layout:
  barmode: stack
  height: $ex vars.calculatedHeight
  staticPlot: true
  dragmode: false
  transition:
    duration: 1000
    easing: cubic-in-out
  margin:
    b: 20
    l: 30
    r: 30
    t: 20
  annotations: $ex vars.annotations
  xaxis:
    title: Durée (minutes)
    rangemode: tozero
    showgrid: false
    visible: false
    autorange: true
    staticPlot: true
  yaxis:
    type: category
    categoryorder: total ascending
    showgrid: false
    side: right
    visible: false
    fixedrange: true
config:
  scrollZoom: false

```

### Camembert des durées des jeux

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsPie.png)

Si vous préférez une visualisation sous forme de camembert, plutôt qu'un graphique en barres ci-dessus,
optez pour ce yaml :


```yaml
type: custom:plotly-graph
hours_to_show: 1d
title: Durée d'utilisation des jeux (dernières 24h)
entities:
  - entity: sensor.game_2
    type: pie
    hole: 0.4
    computeDurationsData: |
      $ex {
        const storageKey = 'plotly_pie_pull_' + getFromConfig("entities.0.entity");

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
           vars.pullArray = window[storageKey] || Object.keys(durations).map(() => 0);
           console.log('Init pull array');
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
          vars.pullArray = vars.pullArray.map((v, i) => (i === index && v==0.0) ? 0.1 : 0.0);
          // persistance
          window[storageKey] = vars.pullArray;
          console.log("vars.pullArray is now:", vars.pullArray);
          // "plotly_restyle"
          let gd = event.event.currentTarget;
          while (gd && !gd.classList.contains('js-plotly-plot')) {
            gd = gd.parentElement;
          }
          gd.dispatchEvent(new Event('plotly_relayout'));
          const card = gd.getRootNode().host || gd.closest('plotly-graph') || gd.parentElement;
          if (card && typeof card.plot === 'function') {
            console.log("Appel de card.plot()...");
            card.onRelayout(); 
          }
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