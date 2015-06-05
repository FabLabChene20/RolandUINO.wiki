Partant de la carte principale nous pouvons repérer les différentes connectiques menant aux moteurs pas-à-pas.    
Ces moteurs CKD de 24V portent la référence JS262.869 et indiquent un angle de pas de 3.75°.

Celui dirigeant l'axe des X se situe sur la droite de la Modela, juste en dessous de l'engrenage accueillant le câble du charriot.

![Moteur X](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/moteur_x.png "Moteur X")

Il est donc aisé de le raccorder avec notre configuration.

S'agissant de l'axe Y le moteur se trouve sur la partie inférieur de la machine.

![Moteur Y](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/moteur_y.png "Moteur Y")

Nous voulions suivre le chemin de câblage déjà présent sur la CNC. Il suffit pour cela de retirer la carte principale (vis à l'avant x2, et x2 également côté connectiques externes)...    
![Vis Carte](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/vis_carte.png "Vis Carte")     
...et d'ensuite retirer le cache métallique gris afin de pouvoir faire passer notre câble au même endroit que celui d'origine.

Enfin pour le moteur déplaçant la fraise en profondeur, il suffit de retirer la coque du chariot des X.

![Coque Fraise](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/coque_fraise.png "Coque Fraise")

Le moteur pas-à-pas se trouve juste en dessous...

![Moteur Z](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/moteur_z.png "Moteur Z")

Là encore le câblage reste simple, nous sommes juste passés par le petit couloir caoutchouteux afin de suivre le même chemin que l'original. 

Concernant maintenant le moteur de la fraise...    
La Modela MDX dispose de deux modules. Un premier pour le scanning et la numérisation de modèles (jaune), l'autre pour le fraisage (bleu).

![Scanning/Milling](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/modules.png "Scanning/Milling")

L'accès au moteur de ce dernier s'effectue facilement en retirant le cache bleu

![Milling Motor](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/RolandUINO/moteur_fraise.png "Milling Motor")

Il s'agit d'un moteur continu portant la référence
''TODO ajouter réf + connexions sur le shield + réf de branchement de Paul-André''