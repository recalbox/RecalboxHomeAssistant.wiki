## Script Recalbox

### Problème de lancement du script Recalbox, à cause du `CRLF` / `LF`

Si votre Recalbox ne semble pas communiquer avec Home Assistant alors que
votre script est bien présent dans userscripts, veuillez vous assurer que le fichier `.sh`
utilise le séparateur de ligne "LF" :

- Vous pouvez tester via SSH en lançant `sh <path-to-the-script>` :  
  si des erreurs indiquent que "\r" est invalide,
  cela signifie que les séparateurs de ligne de votre fichier ont été
  modifiés, ce qui ne doit pas arriver.
- Vous pouvez aussi simplement ouvrir le fichier `.sh` dans un éditeur compatible,
  comme votre IDE ou Notepad++, et vérifier dans le coin inférieur droit s'il affiche
  `CRLF` (incorrect) ou `LF` (correct).

Si vous avez téléchargé le fichier via Git sous Windows, le séparateur de ligne a pu être automatiquement
remplacé par CRLF, alors que le script Recalbox n'accepte que le LF.
Dans ce cas, tapez `git config --global core.autocrlf input` dans votre terminal,
pour vous assurer que Git conserve le format "LF" d'origine sans le modifier.

Enfin, assurez-vous d'utiliser la dernière version du script.
Si votre version est trop ancienne, un message s'affichera sur votre carte Recalbox dans Home Assistant.


## Réseau

### IP v6

Quand Home Assistants résout le hostname de votre Recalbox, il peut obtenir une IPv6.
Il peu parfois y avoir des problème avec les IPv6 (au moins sur RPi3), et la Recalbox ne reçoit donc pas les requêtes de Home Assistant.
Un message apparait en bas de l'écran de Home Assistant, montrant une adresse IPv6.

Si cela se produit et vous bloque :
- depuis la v1.5.4, une option vous permet d'essayer le forcing de la résolution mDNS en IP v4
  ![](https://github.com/recalbox/RecalboxHomeAssistant/blob/master/docs/force_ipv4_resolution.png?raw=true)
- si cela ne suffit pas, essayez de désactiver l'IP v6 sur Home Assistant (Paramètres, Réseau, IPv6, désactiver)
- si ça ne suffit toujours pas, mettez l'IP de votre Recalbox au lieu du nom d'hôte dans les paramètres de l'intégration personnalisée

Related HA issues :
- https://github.com/home-assistant/core/issues/161174
- https://github.com/home-assistant/core/issues/161877
