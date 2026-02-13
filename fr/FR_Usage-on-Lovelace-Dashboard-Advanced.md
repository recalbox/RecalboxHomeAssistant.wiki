## Utilisation avancée du tableau de bord


Si votre Home Assistant persiste l'état de vos entités dans le temps, vous pouvez alors par
défaut afficher les historiques des états des entités telles que le status ON/OFF de votre
Recalbox, le jeu en cours, et la console. Vous voyez ainsi sur ce graphique quel jeu/console
a été lancé, quand, combien de temps...

### Timeline (Utilisation/Historique)

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsTimeline.png?raw=true)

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

---

### Histogrammes (Durées de jeux)

Nous utilisons ici l'intégration de https://github.com/dbuezas/lovelace-plotly-graph-card
pour afficher des graphiques basés sur l'historique de nos entités.

Si vous ne l'avez pas encore, installez cette intégration de tableau de bord via HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=dbuezas&repository=lovelace-plotly-graph-card&category=lovelace)



#### Vertical

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurations.png?raw=true)


Ensuite, allez dans votre tableau de bord, ajoutez une carte,
et éditez le yaml avec ce contenu (adaptez votre entité dans "sensor....", et vos textes) :

[Ouvrir le fichier yaml](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_vertical_duration_histogram.yaml)



##### Stack : cumuler plusieurs Recalbox


Si vous avez plusieurs Recalbox, mettez l'entité jeu de chacune, pour voir un bar chart cumulé sur les jeux en commun.

<img src="https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsStack.png?raw=true" width="300px"/>


##### Graphique des durées pour les consoles

Comme illustré, vous pouvez aussi désigner l'entité System (`entity`) pour voir les durées d'utilisation des
consoles (pensez alors à changer le titre `title`), ou l'adapter pour ne pas mesurer les durées,
mais compter les lancements.


---

#### Horizontal, aligné au center

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsHorizontalCenter.png?raw=true)

[Ouvrir le fichier yaml](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_horizontal_duration_histogram_center.yaml)

---

#### Horizontal, aligné à gauche

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsHorizontalLeft.png?raw=true)

[Ouvrir le fichier yaml](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_horizontal_duration_histogram_left.yaml)

---

### Camembert (Durées de jeux)

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsPie.png?raw=true)

[Ouvrir le fichier yaml](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_donut_duration.yaml)

