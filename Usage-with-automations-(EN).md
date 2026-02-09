
> Demonstration (fr) : https://youtu.be/H2Tp9kacX0E?si=-ZFEbC_dkr6CJ-ky

You can also create automations, triggered when a game is launched for example.  
If interested in this example, copy [recalbox_automations.yaml](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/Home%20Assistant/automations/recalbox_automations.yaml) into `/config/automations/recalbox_automations.yaml`
and then add
```yaml
automation: !include automations.yaml
automation yaml: !include_dir_merge_list automations/
```
in `configuration.yaml`, to allow Home Assistant to read yaml files in `automations` subfolder.
