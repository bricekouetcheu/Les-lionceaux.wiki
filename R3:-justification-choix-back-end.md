## Backend (4.1a)

Pour notre projet afin d’approfondir nos connaissances avec le langage Python, nous nous sommes orientés vers les Framework Python. Nous avons constaté qu’il existe plusieurs variétés notamment Flask, Tornado, CherryPy, Web2Py, Bootle, Django. Cependant deux d’entre eux  dont Flask et Django ont retenu notre attention parce qu’ils sont plus connus et plus utilisés dans  l’ensemble assez similaires  mais encore adaptés pour réaliser notre projet. 
 
Flask   est un Framework simple, très léger, minimaliste mais qui offre moins de fonctionnalités que le Framework Django   qui est très lourd mais qui facilite à ses utilisateurs certaines taches communes de développement, comme l’authentification, le routage d’URL, ou encore la migration des schémas de base de données.  
 
 
Revenons sur notre application, après avoir comparé ces deux Framework qui sont intéressant l’une à l’autres, notre choix s’est orienté vers Django comme Framework backend  parce qu’il nous impose déjà une structure de projet (MVT) ce qui nous permettra d’emblée d’avoir une organisation rigoureuse de notre structure et un gain de temps contrairement à Flask qui 
nous laisse la liberté sur l’organisation de la structure du projet. 
Nous l’avons également choisi pour sa popularité ce qui nous garantit un support en cas de problème.

## Architecture Backend (4.1a)
 


![structure](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/structure%20Backend.JPG)<br><br>
![procfile](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/profile.JPG)
<br><br>

l'architecture suivante est constituer d'un répertoire backend dans lequel, nous avons créer notre projet **crechesite** à l'intérieur se trouve notre  application **crecheapp**.<br>
Dans le même répertoire "Backend",  à l'intérieur se trouve deux fichier : <br>
* requirements  : pour les installables ou packages nécessaires pour faire tourner le projet .
* le procfile  : ce dernier informe de l'emplacement du WSGI dans le projet lors du deploiement  sur heroku.
 

