## Base de données( 4.3)


Parmi les plus connus SGBDR (système de gestion de base de données relationnelles) existants:
* PostgreSQL, 
* MySQL, 
* SQLite, 
* MariaDB, 
* Oracle, 
* Microsoft SQL Server.

 notre choix se porte uniquement sur SGBDR open source  et uniquement orienté **client/serveur**  dont MySQL, SQLite, MariaDB 
 
 
Cependant, Pour le cas de notre projet, nous avons besoin d’une base de données relationnelle,  PostgreSQL reste intéressant  mais apporte comme inconvénient sa lourdeur en lecture. 
 De même ,  SQLite est utilisé pour les petits projets mais ne répond donc pas à la logique client-serveur.  
 
 
Sachant que MariaDB est un clone de Mysql,  il  possède donc  les fonctionnalités de MySQL (MariaDB peut remplacer MySQL) . Ces deux SGBDR offrent les fonctionnalités recherchées dans notre projet et nous avons opté d’utiliser **Mysql**  car le nombre d’utilisateur reste faible et nous n'aurons qu'un petit volume de données à traiter. 

