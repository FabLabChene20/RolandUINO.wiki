L'accès aux composants électroniques de la CNC s'opère sans trop de mal...

Il suffit de retirer les caches de protection de la partie droite de la machine. Deux visses sur l'élément avant et deux autres sur l'arrière permettent de retirer la coque centrale.

![Coque Droite](https://github.com/FabLabChene20/fablabchene20.github.io/raw/master/images/RolandUINO/coque_droite.png)

Nous pouvons désormais observer la carte principale.
On repère le transistor que nous soupçonnions défectueux, mais qui après remplacement ne s'est malheureusement pas avéré être responsable de la panne.

![Carte](https://github.com/FabLabChene20/fablabchene20.github.io/raw/master/images/RolandUINO/carte.png)

La carte frontale propose elle une interface manuelle pour la mise en marche de la machine, le réglage de hauteur des Z... ainsi qu'un feedback lumineux sur les connexions et l'état de la CNC.
Nous verrons par la suite comment retrouver un système similaire de ces commandes fortes utiles en les interfaçant directement sur les ports de notre carte Arduino/CNC...

![Interface Manuelle](https://github.com/FabLabChene20/fablabchene20.github.io/raw/master/images/RolandUINO/carte_interface.png)

Enfin une plus petite carte permet d'établir la connexion avec le module de scan ou de fraisage. Elle ne sert en fait que de simple pont pour accueillir leur port mini DIN et le relier à la carte mère.

![Pont Mini DIN](https://github.com/FabLabChene20/fablabchene20.github.io/raw/master/images/RolandUINO/pont_mini_din.png)

Disposant de suffisamment d'espace entre la carte principale et l'avant de l'interface, nous avons décidé d'installer notre carte Arduino et son shield CNC dans ce bloc en prenant prise sur les visseries existantes.

![Bloc Carte](https://github.com/FabLabChene20/fablabchene20.github.io/raw/master/images/RolandUINO/bloc_carte.png)