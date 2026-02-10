
<img src="https://github.com/recalbox/RecalboxHomeAssistant/blob/master/logo.png?raw=true" height="196px">

[ 🇺🇸 English version here ](Home.md)

## Introduction

Ce dépôt vous permet d'intégrer Recalbox dans votre Home Assistant :
- Dans votre tableau de bord :
  - Voir le status
  - Afficher le jeu en cours
  - Arrêter le jeu
  - Prendre une capture d'écran
  - Pause/reprendre l'émulateur
  - Enregistrer/charger la partie
  - Eteindre
  - Redémarrer
  - etc
- Déclencher vos automatisations.  
  Par exemple, changer la couleur des lumières selon le jeu lancé, envoyer des notifications, etc.
- Commandes vocales/textuelles Assist (EN/FR) :
  - Lancer un jeu par son titre (complet ou partiel)
  - Demander quel est le jeu en cours
  - Arrêter le jeu en cours
  - Demander une capture d'écran
  - Pause/reprendre le jeu
  - Enregistrer/charger la partie
  - Eteindre la Recalbox
  - etc

![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/RecalboxHomeAssistantIntegration.png?raw=true)


## Pré-requis

- Vous devez disposer d'au moins une `Recalbox` connectée au réseau.  
  Testé pour le moment seulement sur Recalbox 9.2.3, 10.0, sur Raspberry Pi 3 B+.  
  Vous devez disposer du "hostname" pour accéder à la Recalbox sur le réseau, via `recalbox.local` par example.
  > Ses ports pour l'API (80 et 81) et ports UDP (1337 et 55355) doivent être accessibles et ouverts sur le réseau local (ce qui est le cas par default sur la Recalbox).


- Vous devez disposer d'un `Home Assistant` sur le réseau.  
  Testé sur Home Assistant 2026.1, 2026.2, 2026.2.1, sur Raspberry Pi 3 B+.  
  Doit être sur le même réseau, accessible par défaut via `homeassistant.local`


<br/>
<a href="FR_Installation" style="background-color: #18BCF2; color: white; padding: 10px 20px; border-radius: 32px; text-decoration: none; margin: 32px;">
INSTALLATION
</a>
<br/>
<br/>