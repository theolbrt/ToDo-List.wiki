Audit de performance

Nous allons donc comparer, ici, la performance entre deux applications, notre application todo-list et l’application todo-list-me concurrente afin de définir les éventuelles modifications que l’on pourrais apporter a notre application afin d’optimiser cette dernière ou des fonctionnalités a ajouter pour l’améliorer.

Analyse avec GTMetrix :
-	Application concurrente :

![](https://github.com/theolbrt/ToDo-List/blob/master/img/Capture.PNG)



On peut voir sur cette capture provenant d’un test de performance a l’aide de l’outil GTMetrix, que la page met un certain temps a ce charger ( 4.4s ) ce qui reste un temps assez élevé. Ce temps peut être du au nombre élevé de requête envoyé au serveur ( 64 requêtes ) et notamment a la pub qui doit se charger sur la page.

-	Notre application :

![](https://github.com/theolbrt/ToDo-List/blob/master/img/Capture2.PNG)


On peut voir ici que contrairement a l’application concurrente, la page est assez rapide a se charger ( 1s ), ce qui représente plus de 4 fois moins de temps que l’application concurrente.
Le nombre de requête y est aussi beaucoup moins importante ainsi que le poids totale de la page.

Analyse avec DareBoost :

-	Application concurrente :

![](https://github.com/theolbrt/ToDo-List/blob/master/img/Capture3.PNG)


On peut retrouver ici, d’avantage d’information sur la performance de l’application concurrente. On peut notement voir que le serveur met un certain temps a repondre (0.53s).
De plus, on peut voir qu’un grand nombre de requetes ( 44% ) sont liée au chargement des différentes images de l’application.

-	Notre application :

![](https://github.com/theolbrt/ToDo-List/blob/master/img/Capture4.PNG)


Sur cette analyse, on remarque que notre application comporte moins de problèmes et des temps de chargement plus rapide que pour l’application concurrente.


-	Quelques graphes :

![](https://github.com/theolbrt/ToDo-List/blob/master/img/Captu5re.PNG)

-	Tableau récapitulatif :

|        |    Notre application    |   Application concurente |          |
| :------------ | :------------- | :------------- |:-----------|
| Poid       |     0.98Mb|        13.8Kb|     - Notre application est beaucoup plus legère que l’application concurrente, elle met donc moins de temps a se charger.       |
| Nombres de requetes     |  64    |  13 |  - L’application concurrente envoie un nombre important de requete, ce qui ralentit le chargement, il y’a en effet beaucoup de requetes liées aux images et aux fichiers javascript. Il serait possible de diminuer le nombres de requete en utilisant des sprites CSS et pour les images. Il est possible aussi de minimifier les code afin d'avoir un nombres de requetes moins importantes et de gagné en rapidité de chargement |
| Temps de chargement|     4.4s|       1s|  -  Au vue du temps de réponse du serveur de l’application concurente , un changement du serveur de ce denier pourrait etre effectuer afin d’améliorer le temps de chargement de l’application.  |
|W3C Validator|- 14 erreurs - 10 warning | - 1 erreurs - 1 warning| - Il est important pour une application que le code HTML sois valide, d’une part pour eviter les bugs d’affichage et d’autre part pour le referencement. En effet on peut voir que dans l’application concurrente, beaucoup d’attributs « alt » sont absente, ces attributs sont pourtant utile pour etre vu par les robots de moteur de recherche. -  On peut voir de plus, dans les détails de l’application concurente qu’il y’a des duplications d’ID, ce qui peut poser des soucis pour le bon fonctionnement de l’application. |
| Fonctionnalités |Plutôt complete|Manque de fonctionalité|- Pour notre application, il serait bien, comme l’application todolist, d’ajouter une fonctionnalité qui permetterais a l’utilisateur de créer différentes listes et de pouvoir les nommer.|
|CSS|Pas responssive|Pas responssive|- Il serait bien de rendre l’application responssive afin que l’utilisateur puisse avoir une version portable de l’application, ce qui pourrais la rendre beaucoup plus pratiqu et intéréssante.|

