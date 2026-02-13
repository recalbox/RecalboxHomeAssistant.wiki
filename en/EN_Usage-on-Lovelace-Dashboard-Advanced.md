## Advanced usage of dashboard


If your Home Assistant uses the state history, then you can display the history of changes of
your Recalbox status, game, and system. You can then check which games or systems are the most
used, how long, etc.

### Timeline chart (Usage/history)

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsTimeline.png?raw=true)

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

---

### Histograms (Games playing duration)

Here, we are using https://github.com/dbuezas/lovelace-plotly-graph-card to display easily
a chart based on our entities history.

If not installed yet, you'll need to install it on HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=dbuezas&repository=lovelace-plotly-graph-card&category=lovelace)



#### Vertical

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurations.png?raw=true)


Then, go to your dashboard and create a new card, and edit it in yaml mode with this file content (adapt to your entity name "sensor....") :

[Open the yaml file](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_vertical_duration_histogram.yaml)



##### Stack multiple Recalboxes

If you have more than one Recalbox, set each useful entity, they will be displayed as stacks if the same
game have been played on different Recalboxes.

<img src="https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsStack.png?raw=true" width="300px"/>


##### Chart for consoles entity

You can use the same file model to display your systems instead of games :
- use your System entity instead of Game entity in the field `entity`
- change the chart `title`


---

#### Horizontal, align on center

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsHorizontalCenter.png?raw=true)

[Open the yaml file](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_horizontal_duration_histogram_center.yaml)

---

#### Horizontal, align to the left

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsHorizontalLeft.png?raw=true)

[Open the yaml file](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_horizontal_duration_histogram_left.yaml)

---

### Pie chart (Games playing duration)

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/StatisticsDurationsPie.png?raw=true)

[Open the yaml file](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/dashboards/plotly_statistics/Plotly_donut_duration.yaml)


