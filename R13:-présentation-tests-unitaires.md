
### Fonctionnement

Les tests unitaires de Django utilisent le module unittest de la bibliothèque Python standard. 
Ce module définit les tests selon une approche basée sur des classes dans tous les fichiers dont le nom commence par test , puis de construire automatiquement une suite de tests et d'exécuter cette suite.
 Pour notre projet , nous avons mis en place des tests unitaire  manuels  pour vérifier  la requête  vers l'api répondait correctement.
et les test automatisés pour rajouter les objets  via different paramètre (get, post ,delete)



### Couverture du code 

Après avoir effectué les tests unitaires, nous avons voulu mesurer la partie du code testé  par la mise en place d’un outil Coverage qui permet de surveiller quelles parties de code testées.
Grâce à une librairie Unittest installée par défaut dans le Framework Django qui permet de lancer les tests écrits.

### Test Automatisé

Pour l'automatisation de l'API nous avons utilisé le logiciel POSTMAN:
* Nous avons créer une collection
* Nous avons crée les différents tests avec différents paramètres Get, Post. <br/>
le but ici est lorsque nous lançons la collection (Run collection) que nous puissions de façon automatique lancé tous les tests prévu. 




### Test d'intégration



### end to end

https://crechesite.herokuapp.com/api/blog/,<br/>
https://crechesite.herokuapp.com/api/galerie/,<br/>
https://crechesite.herokuapp.com/api/utilisateur/,<br/>
https://crechesite.herokuapp.com/api/parent/,<br/>
https://crechesite.herokuapp.com/api/enfant/,<br/>
https://crechesite.herokuapp.com/api/groupe/,<br/>
https://crechesite.herokuapp.com/api/album/<br/>


