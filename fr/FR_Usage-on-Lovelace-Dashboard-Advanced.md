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

### Histogramme des durées de jeux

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
title: Durée des jeux (dernières 24h)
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

Comme illustré, vous pouvez aussi désigner l'entité System pour voir les durées d'utilisation des
consoles, ou d'adapter pour ne pas mesurer les durées, mais compter les lancements.
