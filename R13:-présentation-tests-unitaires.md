
### Fonctionnement

Les tests unitaires de Django utilisent le module unittest de la bibliothèque Python standard. 
Ce module définit les tests selon une approche basée sur des classes dans tous les fichiers dont le nom commence par test , puis de construire automatiquement une suite de tests et d'exécuter cette suite.
 Pour notre projet , nous avons mis en place des tests unitaire  manuels  pour vérifier  la requête  vers l'api répondait correctement.
et les test automatisés pour rajouter les objets  via different paramètre (get, post ,delete)



### Couverture du code 

Après avoir effectué les tests unitaires, nous avons voulu mesurer la partie du code testé  par la mise en place d’un outil Coverage qui permet de surveiller quelles parties de code testées.
Grâce à une librairie Unittest installée par défaut dans le Framework Django qui permet de lancer les tests écrits.

### Test d'integration
Pour pouvoir réaliser ces tests, nous avons utilisé le logiciel POSTMAN qui est un environnement de développement d'API complet.
On peut facilement les voir le résultat qu'on attend d'une API cela sous plusieurs formats: Json, Html, XML, text en fonction de notre preference et de comment on souhaiterait utiliser ces données.
Nous avons utiliser le logiciel ici pour tester l'API et automatiser ces tests

Pour le test et l'automatisation de l'API:
* Nous avons créer une collection et dans cette collection nous avons stocker les tests
* Nous avons écrit des tests sur base de certaines méthodes telles que GET,POST,PUT
le but ici est lorsque nous lançons la collection (Run collection) que nous puissions de façon automatique lancé tous les tests prévu.<br> 

![](https://github.com/bricekouetcheu/Les-lionceaux/blob/aurelle/cp2.PNG)

En haut nous avons la zone pour les tests et en bas la zone où est visualisé les résultats des tests en cliquant sur "send" on obtiens le résultat ci-dessous.<br>

![](https://github.com/bricekouetcheu/Les-lionceaux/blob/aurelle/cp3.PNG)
Nous avons le résultat après automatisation nous voyons bien les résultats de différentes requêtes.
### end to end

https://crechesite.herokuapp.com/api/blog/,<br/>
https://crechesite.herokuapp.com/api/galerie/,<br/>
https://crechesite.herokuapp.com/api/utilisateur/,<br/>
https://crechesite.herokuapp.com/api/parent/,<br/>
https://crechesite.herokuapp.com/api/enfant/,<br/>
https://crechesite.herokuapp.com/api/groupe/,<br/>
https://crechesite.herokuapp.com/api/album/<br/>


