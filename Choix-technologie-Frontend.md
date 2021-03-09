## Frontend  (5.1)
Dans le monde de l'informatique, il existe plusieurs Framework Frontend développés en JavaScript parmi lesquels: Angular, Vue, React et bien 'autres.
Chacune de ces technologies possède une architecture propre a elle.

1. Angular.js 
est un Framework open-source qui a l’avantage d’être hyper compétitif sur le critère du coût. C’est aussi le choix idéal pour créer une application web en structure complète CURD (Create, Read, Update et Delete) avec des possibilités avancées de modification

2. React 
est une librairie JavaScript qui a fait ses preuves sur Facebook, Instagram et d’autres plateformes de social community development. Son principal avantage est qu’il permet de visualiser une page web dynamique ou interactive de manière simple, directe et rapide.

3. Vue.js 
Direct et simple d’utilisation, Vue.js est parfait pour les débutants qui souhaitent apprendre le développement des applications web de façon intéressante.

Ce pendant pour le développement Frontend de notre application web, nous avons décidé d'utiliser Angular. 

AngularJS est un Framework JavaScript qui peut être ajouté à une page HTML avec une balise <script>.Il a été conçu pour aider dans le développement du Frontend des application web.
* Il permet de faire des applications d'une seule page (qui est le cas pour notre application web)
      
* il est utilisable sur toutes les plateformes (Windows, Mac, Linux) ce qui permettra à tous les membres du groupes de travailler sans se faire de soucis.
     
* il dispose des tests unitaires prêt à l'emploi ce qui nous permettra de gagner en temps lors des tests.
 
* il a une documentation très riche ce qui nous permettra de très rapidement étudier le Framework et de pouvoir résoudre au plus vite si besoin est les problèmes rencontrés au cours de la réalisation de notre projet.

* il dispose de bibliothèques qui nous serons utiles dans la réalisation de notre projet comme :
	    
   * _ngx-translate_ qui nous permettra de gérer le coté multilingue de notre application web

   * _ng2-file-upload _qui permet de déposer et de télécharger les fichiers (dans notre site la directrice pourra déposer les photos des enfants et des activités et les parents pourront les télécharger).
   * _Matériel angulaire 2_ qui nous permettra de faire des boites de dialogue pour par exemple indiquer le chemin à suivre aux visiteurs du site.
	      
* Angular fournit des outils de routing ou de gestion du http ce qui nous permettront  de gérer beaucoup plus facilement les interactions avec l’api rest de notre projet

* il propose sans cesse des nouvelles fonctionnalités améliorées

* il utilise le modèle MVVM (Model-View-View-Model) permettant à plusieurs développeurs de travailler séparément sur une même section de l’application et en utilisant le même ensemble de données

 
Cependant, Angular dispose aussi d'inconvénient tels que :

   * Les problèmes de migration qui peuvent apparaître lors du passage de l’ancienne version aux plus récentes.
Pour contourner ce problème, nous installerons la dernière version de Angular afin de réduire les désagréments que pourront apporter cet inconvénient.

   * comparer aux autres Framework, il est très lourd (143kb angular, 43 kb react, 33.5 vue).

   *impossible de changer de version au cours du développement d'un projet.





## Structure du projet 
![cp5](https://github.com/bricekouetcheu/Les-lionceaux/blob/aurelle/images/cp5.PNG)

Lors de la création du projet avec Angular CLI la structure créée par défaut est la suivante:
-e2e
-src
-package json

