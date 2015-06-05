# La commande $H 
Obligatoirement exécutée à la mise sous tension de la machine ($22=1) dans notre [Configuration]

Elle entraine les moteurs vers les switchs de homing sur les 3 axes.
* Z (d'abord)  
* X & Y (ensuite)

La disposition de nos switchs, le choix du sens de rotation des moteurs, le masque de la variable $23 positionné à 7 (00000111) dans notre [Configuration] font que :
* La broche monte pour atteindre l'ouverture du switch sur l'axe Z
* La broche se déplace vers la gauche et à l'arrière de la machine por chercher les switchs d'origine sur X,Y

Ceci fait, nous avons notre point d'origine et travaillant en mode **soft limit** ($20=1), un arret d'urgence sera provoqué par toute tentative de sortir des valeurs fixées par les variables $ 
