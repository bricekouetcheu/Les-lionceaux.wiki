## Frontend  (5.1)
Dans le monde de l'informatique, il existe plusieurs Framework Frontend développés en JavaScript parmi lesquels: Angular, Vue, React et bien 'autres.
Chacune de ces technologies possède une architecture propre a elle.

1. Angular.js 
est un Framework open-source qui a l’avantage d’être hyper compétitif sur le critère du coût. C’est aussi le choix idéal pour créer une application web en structure complète CURD (Create, Read, Update et Delete) avec des possibilités avancées de modification

2. React 
est une librairie JavaScript qui a fait ses preuves sur Facebook, Instagram et d’autres plateformes de social community development. Son principal avantage est qu’il permet de visualiser une page web dynamique ou interactive de manière simple, directe et rapide.

3. Vue.js 
Direct et simple d’utilisation, Vue.js est parfait pour les débutants qui souhaitent apprendre le développement des applications web de façon intéressante.

Cependant pour le développement Frontend de notre application web, nous avons décidé d'utiliser ReactJS pour plusieurs raisons. 

* il possède un Haut niveau de flexibilité et de réactivité  maximum.

* il possède DOM virtuel (modèle d'objet de document) qui permet d'organiser des documents au format HTML, XHTML ou XML dans un arbre à partir duquel est mieux accepté par les navigateurs Web tout en analysant différents éléments de l'application Web.
 
* Librairie JavaScript 100% open source qui reçoit beaucoup de mises à jour et d'améliorations quotidiennes en fonction des contributions des développeurs du monde entier.

par contre l'un des plus gros inconvénient de reactJS est qu'il ne dispose pas d'une documentation officielle








## Structure du projet 
![cp5](https://github.com/bricekouetcheu/Les-lionceaux/blob/aurelle/images/cp5.PNG)

Lors de la création du projet avec Angular CLI la structure créée par défaut est la suivante:
* e2e : ce dossier stock des scripts pour effectuer des tests unitaires, un ensemble de d'énoncé et d'instruction qui permettent de vérifier que son code fonctionne bien selon un certain cahier des charges.

* src  : c'est dans ce dossier seront stockés nos fichiers sources,le code quoi. C'est dans ce dossier que l'on passera 99% du temps.

* package json : fichier de configuration pour Node

* node_modules : c'est dans ce dossier que sont installés tous les plugins Node installé via npm.

* angular-cli.json : un fichier de configuration pour Angular CLI.

* protractor.conf.js : Protractor est un outil utilisé pour les Tests unitaires. Ce fichier de configuration est utilisé par lui.

* karma.conf.js : karma est un autre outil utilisé dans les tests unitaires. Tester son projet est une philosophie forte chez Angular.

Dans le fichier source, nous avons un fichier app constitué de : 

   * app.component.html qui permet de voir le code HTML correspondant à ce que nous voyons dans notre navigateur
   * app.component.scss qui permet de gérer le côté css de la page sur le navigateur
   * app.component.ts qui contient les selectors, mes templates et les fonctions qui seront appelé dans le app.component.html
