## Sur Recalbox


> - Ce script est **obligatoire** pour toute version de l'intégration <= v1.6.2.  
> - Depuis la version v1.6.3, ce script n'est plus obligatoire, mais fortement recommandé. Avec ce script, les données seront remontées à Home Assistant en temps réel. Sinon, Home Assistant ira chercher les données toutes les 30 secondes.


- Copiez le script `Recalbox/userscripts/home_assistant_notifier.sh` dans le dossier `userscripts` de la Recalbox. Optimisé depuis la version v1.3.1.

  > Si votre Home Assistant est accessible par un autre hôte que `homeassistant.local`,
  > changez la variable "HOME_ASSISTANT_DOMAIN" en haut du script.


## Sur Home Assistant

- Si vous ne l'avez pas encore, [installez HACS](https://www.hacs.xyz/docs/use/download/download/)

- Installez cette **intégration Recalbox** via ce bouton :<br/>  
  [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=recalbox&repository=RecalboxHomeAssistant&category=integration)
  > Ou manuellement, ajoutez `https://github.com/recalbox/RecalboxHomeAssistant` comme dépôt, de type Integration.
  Cliquez sur télécharger, et acceptez de redémarrer.

  Cela ajoutera l'intégration Recalbox dans votre Home Assistant
  (la nouvelle intégration "Recalbox" sera visible seulement après le redémarrage, dans le menu Appareils & Service).

- Ajouter une **nouvelle Recalbox** avec ce simple bouton :<br/>  
  [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=recalbox)
  > Ou, manuellement, allez dans le menu Appareils & Services, "+ add integration", et recherchez "Recalbox".

  Un formulaire vous demandera l'Hôst/IP de votre Recalbox (par défaut "recalbox.local"), et les ports par défaut peuvent être changés si besoin.
  Si votre Recalbox est allumée, activez "Test connection" pour valider vos paramètres.

  ![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/DeviceIntegrationSelectAndConfig.png?raw=true)

  > Vous pouvez avoir plusieurs Recalbox sur votre réseau, et dans cette intégration Home Assistant.  
  Selon votre infrastructure, vous aurez probablement des adresses IP dynamiques : veuillez donc utiliser les noms d'hôtes,
  différents, au lieu des adresses IP, puisque celles-ci peuvent changer dans le temps.


   - Vous êtes maintenant prêt pour [ajouter votre Recalbox à votre tableau de bord !](FR_Usage-on-Lovelace-Dashboard)
