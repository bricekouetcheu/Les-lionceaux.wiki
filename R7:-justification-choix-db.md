## Base de données( 4.3)


Parmi les plus connus SGBDR (système de gestion de base de données relationnelles) existants:
* PostgreSQL, 
* MySQL, 
* SQLite, 
* MariaDB, 
* Oracle, 
* Microsoft SQL Server.

 Par défaut, notre backend  Django vient avec une  BDD Sqlite3  mais qui est très rarement mis en production  parce que c’est une base de données de  développement ou de test . Cependant, notre choix s’est porté  uniquement sur le SGBDR open source  et orienté **client/serveur**  en l’instar de  MySQL, MariaDB et PostgreSQL.<br><br>
Pour notre projet , nous avons choisi  PostgreSQL non seulement parce qu’elle est basée sur le modèle client-serveur classique  et  compatible avec notre backend Django.<br><br>
Elle permet l'interaction multiple utilisateurs sans pertes  des données  contrairement  à la BD SQLite utilisée pour les petits projets mais qui ne répond pas à la logique client-serveur. C’est un SGBDR basé sur des fichiers, il stocke les données dans un seul fichier, ce qui signifie qu'il est simple de le copier, de le stocker et de le partager mais en cas de données volumineuses , ça peut ralentir l’accessibilité du site .<br><br>
 PostgreSQL reste intéressant pour l’'intégrité et la fiabilité des données mais aussi pour notre hébergement et déploiement   sur Heroku (plateforme d'hébergement gratuite en ligne ).
