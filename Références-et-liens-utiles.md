## **Roland Modela MDX**  
- Roland fournit une [[brochure|http://www.rolanddg.com/PDF/mdx-20_15.pdf]] présentant sa CNC avec différentes spécifications techniques.
- Un [[mode d'emploi|http://www.roland.co.za/SupportPage/MDX-15/MDX-15-20_UM_French.pdf]] est également disponible.

## **CNC Shield**  
- La [[page de descriptif|http://blog.protoneer.co.nz/arduino-cnc-shield/]] de l'Arduino CNC Shield sur protoneer.co.nz.
- Le [[guide d'assemblage|http://blog.protoneer.co.nz/arduino-cnc-shield-v3-00-assembly-guide/]] du shield et les informations concernant la configuration des cavaliers.
- Une [[page wiki|http://www.elecfreaks.com/wiki/index.php?title=Stepper_driver_board]] détaillant les drivers A4988.

## **GRBL**  
- La [[page de téléchargement|https://github.com/grbl/grbl]] sur github
- Le [[wiki|https://github.com/grbl/grbl/wiki]] officiel
- Un [[article|http://www.civade.com/post/2014/01/02/Arduino-et-GRBL-l-incontournable-solution-pour-piloter-une-petite-CNC]] fort utile sur civade.com, il explique les principales fonctionnalités de GRBL et son déploiement sur Arduino
- ''TODO ajouter le fichier de config''

## **G-Code**  
- Une [[antisèche|https://thingiverse-production.s3.amazonaws.com/assets/87/b0/2c/f5/4c/CheatSheet.pdf]] de G-Code bien utile

## **Utilitaires de pilotage, création et envoi de commandes**  
_Une panoplie de petits utilitaires permettant de contrôler simplement une CNC existe..._  
- [[Universal G-Code Sender|https://github.com/winder/Universal-G-Code-Sender]] est un utilitaire codé en Java. Il utilise JSSC pour communiquer avec les ports série et envoyer des instructions à notre shield.
- Pour les aficionados de [[Processing|https://processing.org/]], cet [[article|http://www.thebox.myzen.co.uk/Hardware/CNC_Conversion.html]] intéressant mentionne justement un petit outil de contrôle codé avec.
- [[GRBL Controller|http://zapmaker.org/projects/grbl-controller-3-0/]]. Qui a dit que la JVM est lente ?! :) Il s'agit ici d'un outil similaire au précédent, codé cette fois en C++ avec Qt pour l'interface graphique.
- [[ReplicatorG|http://replicat.org/]] peut aussi convenir pour communiquer avec notre CNC.
- Une [[extension Chrome|https://chrome.google.com/webstore/detail/gcode-sender/ngncibnakmabjlfpadjagnbdjbhoelom]] existe même !  

_Côté dessin..._
- [[Inkscape|https://inkscape.org/fr/]] propose nativement un module pour générer les commandes d'un tracé voulu (Linux : Extensions > Chemin vers G-code... Windows : Extensions > Programmation de commande numérique > Chemin vers G-code...)
- Un [[article|http://www.equinoxefr.org/post/2012/01/21/flux-de-creation-de-fichiers-gcode-avec-des-outils-libres/]] listant plusieurs autres solutions libres pour générer du G-Code  

## **Articles en relation**  
- Un premier [[post d'introduction|http://www.fablab-chene20.ch/news/vers-la-construction-dune-cnc/]] au projet sur le blog de notre FabLab 