## Backend (4.1a)

Nous avons décidé pour notre projet d’utiliser le framework django .
Django est un framework open source  utilisé pour le développement web et basé sur le langage de programmation python.Il est le framework le plus utilisé de la communauté  python. comme avantages nous pouvons citer:

### Mapping relationnel-objet (ORM):
qui permet de definir un modèle de données entièrement en Python et permet egalement de disposer directement d'une riche API dynamique d'accès à la base de données, mais vousaussi qui offre la possibilité d’ écrire les requêtes en SQL si vous en ressentez le besoin.
### Interface d'administration automatisée :
qui permet d'ajouter et de modifier le contenu.Sur  Django, il se fait automatiquement, et  prêt pour la production.
### Système de template :
Il  utilise le puissant, extensible et designer-friendly langage de template de Django pour séparer design, contenu et code Python.
### Internationalisation :
Django dispose d'un support complet des applications en plusieurs langues, vous permettant de spécifier les chaînes de caractères à traduire et mettant à disposition des outils pour des fonctionnalités spécifiques au langage.
Il est à noter que Django est un framework qui s'inspire du principe MVC ou MTV (la vue est gérée par un template) composé de 3 parties distinctes :
### Un langage de template flexible qui permet de générer du HTML, XML ou tout autre format texte 
Un contrôleur fourni sous la forme d'un "remapping" d'URL à base d'expressions rationnelles ;
Une API html d'accès aux données est automatiquement générée par le framework compatible CRUD. Inutile d'écrire des requêtes SQL associées à des formulaires, les requêtes sql sont générées automatiquement par l' ORM


## Architecture et fichiers(4.1b)

Au niveau de l’ architecture, le framework Django utilise l'architecture MVT (Model-view -Templates) qui s'inspire de MVC ( Model-view-controller ) qui est utilisé dans d’autres langages de programmation.
Cette architecture ci-dessous  reprend les définitions de modèle et de vue 
Le template est un fichier HTML récupéré par la vue et envoyé au visiteur avec les données des modèles.

![MVT](https://github.com/bricekouetcheu/Les-lionceaux/blob/aurelle/Capture5.PNG)

## Base de données( 4.3)
Pour le choix du sgbd, nous avons décidé de travailler avec sqlite.
En effet SQLite est un système de base de données qui a la particularité de fonctionner sans serveur. 
On peut l'utiliser avec beaucoup de langages : PHP, Python, C# (.NET), Java, C/C++, Delphi, Ruby…

Il est très léger et rapide à mettre en place
- on peut s'en servir aussi bien pour stocker des données dans une vraie base de données  que sur une application pour smartphone (iPhone ou Android), pour une application Windows, ou sur un serveur web.
Django prend en charge les versions 3.8.3 et plus récentes de SQLite.

## Frontend  (5.1)

Pour ce projet, le choix de la technologie frontend se porte sur Bootstrap qui est un framework CSS;c’est donc un ensemble de fichiers CSS et JavaScript fonctionnant ensemble.Il utilise également les librairies externes comme Jquery

Nous l’avons choisi pour :

* le gain de temps ce qui limite  concrètement à écrire tout son code soi-même. 
* 100 % responsive (s'adapte à la taille de l'écran, que ce soit tablette, ordinateur, smartphone, etc.)
* sa compatibilité sur tous les navigateurs.
* sa sécurité  de part son appartenance à la grande société  Twitter


