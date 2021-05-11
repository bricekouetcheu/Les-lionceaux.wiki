## Frontend  (5.1)
Dans le monde de l'informatique, il existe plusieurs Framework Frontend développés en JavaScript parmi lesquels: Angular, Vue, React et bien 'autres.
Chacune de ces technologies possède une architecture propre a elle.

1. Angular.js 
est un Framework open-source qui a l’avantage d’être hyper compétitif sur le critère du coût. C’est aussi le choix idéal pour créer une application web en structure complète CURD (Create, Read, Update et Delete) avec des possibilités avancées de modification

2. React 
est une librairie JavaScript qui a fait ses preuves sur Facebook, Instagram et d’autres plateformes de social community development. Son principal avantage est qu’il permet de visualiser une page web dynamique ou interactive de manière simple, directe et rapide.

3. Vue.js 
Direct et simple d’utilisation, Vue.js est parfait pour les débutants qui souhaitent apprendre le développement des applications web de façon 
intéressante.
 

Cependant pour le développement Frontend de notre application web, nous avons décidé d'utiliser ReactJS pour plusieurs raisons. 

* il possède un Haut niveau de flexibilité et de réactivité  maximum.

* il possède DOM virtuel (modèle d'objet de document) qui permet d'organiser des documents au format HTML, XHTML ou XML dans un arbre à partir duquel est mieux accepté par les navigateurs Web tout en analysant différents éléments de l'application Web.
 
* Librairie JavaScript 100% open source qui reçoit beaucoup de mises à jour et d'améliorations quotidiennes en fonction des contributions des développeurs du monde entier.
* Il produit du code « propre » (simple à lire), sa lecture permet de déterminer immédiatement quelles sont les fonctionnalités de notre application. Ce qui est essentiel pour la maintenance et l’expansion de notre projet dans le temps.

* Il a un contenu référençable : C’est la fonctionnalité qui fait la différence par rapport aux autres frameworks. Grâce à l’utilisation d’un serveur Node, le code va pouvoir être généré côté client et côté serveur.


Comparé à Angular , ReactJS est beaucoup plus léger et facilite l'apprentissage cependant  il aura comme  inconvénient sa documentation qui n'est pas assez fournie






## Architecture frontend 

!![frontend](https://github.com/bricekouetcheu/Les-lionceaux/blob/brice/architecture%20react.PNG)

Description
le projet frontend est repartie comme suit:
1.repertoire public qui contient tous les fichiers html et les fichiers de styles
2. un répertoire src
* Components qui contiendra évidemment tous les components du projet
* images dans lequel seront disponibles toutes les images du projet
* page: dans ce répertoire on créa toutes les pages du projet afin de faciliter la navigation d'une page a l'autre. 
 c'est dans ces pages qu'on appellera les différents components crées


2. APP.js qui est le fichier racine dans lequel on appellera toutes les pages crées
3. index.css qui est le fichier racine css dans lequel on appellera les différents fichiers css liés aux components
4. App.test.js ce répertoire contiendra l'ensemble de nos test unitaires

