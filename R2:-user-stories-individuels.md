# Description des Users Stories<br>
Générale :
 
### Aurelle Awountsa

**Titre** : « Faire la page de présentation du site de la crèche les lionceaux»

**Description** :

En tant que visiteur,
j'aimerais voir une présentation de la crèche afin de décider si le cadre est propice ou non pour mon enfant

La page de présentation de la crèche nous permet de donner une première vue sur la crèche aux différents visiteurs .
Quand un visiteur est sur la page d'accueil du site, il a un avis assez soutenu sur la crèche c’est-à-dire il sait voir : le fonctionnement de la crèche, sa date de création, la hiérarchie et une vu sur le cadre 

**Règles métiers** :

Une barre de navigation contiendra les liens vers les pages: Accueil, Galerie Photo, Blog, Agenda, Projet pédagogique.
Quand je fais un clic sur un lien ca me renvoie vers la page dédiée à celle-ci

**Critères d’acceptances** :

**Scénario**:

Étant donnée que je suis un  visiteur  sur la page de présentation du site je sais avoir une vue d’ensemble sur le cadre qu’offre la crèche <br>
Et je sais voir l'onglet qui mène à la galerie photo de la crèches<br>
Et je sais voir l'onglet qui mène au blog<br>
Et je sais voir l'onglet qui mène au projet pédagogique de la crèche <br>
Et je sais aussi avoir le contact de la crèche<br>
Quand je clique sur l’onglet Home<br><br>
Ce qu'il se passe en cas d'erreur:<br>

Étant donnée que je suis un  visiteur et que je veux accéder à la page de présentation du site<br> 
Si je fais une erreur sur le lien d'accès de la page de presentation <br>
Je reçois un message d’erreur NOT FOUND 404<br>


Pour réaliser cette User Storie il faut comme librairies:
* react-dom (ReactDom)
* react-router-dom(BrowserRouter, Switch, Route) pour faire le routage et la navigation entre les différentes pages du site
* node-sass pour le style de la page
* react(React)  

![](https://raw.githubusercontent.com/bricekouetcheu/Les-lionceaux/joel/maquettes/HomePage.JPG)
 ### capture
<a href='https://github.com/bricekouetcheu/Les-lionceaux/blob/master/cp1.PNG'> home page</a>
********************************************************************************************************************************

## BRICE KOUETCHEU

Titre : gerer l’agenda

Description :
En tant que directrice, j’aimerais gérer un agenda afin de planifier les activités futures.


Règles métiers :
lorsqu'on rentre dans la page Agenda depuis le home page ,un petit formulaire contenant les informations de l’activité apparait quand je tape sur le bouton « ajouter une nouvelle activite »<br>
une liste des activités a venir apparait lorsque je clique sur le bouton « consulter l’agenda »<br>
**Prérequis** :  <br>
Mise en place de la base de données <br>
Disponibilité de la page d'accueil <br>

Critère d’acceptation 1:<br>
ETANT DONNEE : que je souhaite ajouter une nouvelle activité<br>
ET : la date de cette activité est déjà réservée par une autre activité<br>
ET : l’heure de cette activité est déjà réservée par une autre activité<br>
QUAND : la directrice appuie sur le bouton valider du formulaire d’ajout<br>
ALORS: pas d’enregistrement de la nouvelle activité <br>
ET : notification pop-up contenant le message "operation impossible! cette plage horaire est deja reservée" <br> 

critere d'acceptation 2:<br> 

ETANT DONNEE : que je souhaite ajouter une nouvelle activité <br> 
ET : la date de cette activité n'est pas déjà réservée par une autre activité <br> 
ET : l’heure de cette activité n'est pas déjà réservée par une autre activité <br> 
QUAND : la directrice appuie sur le bouton valider du formulaire d’ajout<br> 
ALORS: 	Ajout de la nouvelle activité <br> 
ET : notification pop-up avec comme message "nouvelle activité enregistrée" <br> 

critere d'acceptation 3:<br> 

ETANT DONNEE : que je souhaite modifier une activité deja encodée <br> 
ET : la date de cette activité est déjà réservée par une autre activité<br> 
ET : l’heure de cette activité est déjà réservée par une autre activite<br> 
QUAND : la directrice clique sur le bouton "modifier" de l'activité<br> 
ALORS : pas de modification <br>  
ET: notification pop-up contenant le message "operation impossible! cette plage horaire est deja reservée" <br> 


critere d'acceptation 4:<br> 

ETANT DONNEE: que je souhaite supprimer une activité<br> 
QUAND: la directrice clique sur le bouton "supprimer"<br> 
ALORS: retrait de l'activité de la liste des activités a venir et de la base de données<br> 
ET: notification pop-up avec comme message "suppression reussie" <br> 

critere d'acceptation 5:<br> 

ETANT DONNEE : que je souhaites consulter les activités a venir<br> 
ET:  la liste des activités n'est pas vide <br> 
QUAND : la directrice clique sur le bouton "consulter"<br> 
ALORS : affichages des differents activités a venir<br>

URL utilisé pour la realisation `b`
https://ej2.syncfusion.com/react/documentation/api/accordion/overview/
![agenda](https://github.com/bricekouetcheu/Les-lionceaux/blob/master/maquettes/Capture.PNG)

***********************************************************************************************************************
 

## Nadia Mbarushimana

### User story

**Titre  : Gestion d’un blog**

 **Description** 

En tant que directrice, j’aimerais mettre à disposition des parents un blog afin de leur fournir des conseils sur l’enfance ainsi que les éphémérides.


 
**Règles métiers** :

Implémentation d’une page  web  qui contiendra des conseils sur l’enfance  .   Cette page doit contenir un champ texte qu’on peut éditer ou supprimer  grâce à  différents boutons qui permettent de modifier , ajouter  et supprimer  les informations  .
Ces informations pourront par la suite être sauvegardées  et  adaptées dans le blog .

**Prérequis** :  <br>
Mise en place de la base de données <br>
Disponibilité de la page d'accueil <br>
 
**Critères d'acceptance**:

critère d'acceptation 1:<br> 

ETANT DONNEE : que je souhaite ajouter un article dans le blog contenant le titre ,la description, l'auteur de l'article  et le lien de la page ,la date  et l'heure de création de l'article <br>
QUAND : J' appuie sur le bouton "rédiger" <br>
ALORS: Une section contenant des champs pour le titre ,la description, l'auteur et la date de création de l'article est crée   <br>

critère d'acceptation 2:<br> 

ETANT DONNEE : que je souhaite publier l'article rédigé <br>
QUAND : J'appuie sur le bouton "publier" <br>
ALORS: Une autre page s'ouvre pour afficher l'article  <br>
ET en cas d'erreur ou champs vide, le bouton est désactivé  <br>

critère d'acceptation 3:<br> 

ETANT DONNEE : que je souhaite modifier l'article publié <br>
QUAND : J' appuie sur le bouton "modifier" <br>
ALORS: Dans la section description , je peux mettre à jour les informations se trouvant dans l'article <br>

critère d'acceptation 4:<br> 

ETANT DONNEE que l'article a été publié <br>
Et que j’ai besoin de le supprimer  <br>
QUAND je clique sur le bouton "supprimer" <br>
ALORS l'article et son contenu sera supprimées <br>

### Maquette du blog pour la directrice 
![maquette blog 1](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/blog_1.png)
![maquette du blog vue directrice](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/blog.png)
![maquette blog 3](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/blog_2_1.png)
![maquette blog 2](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/blog_2.png)


### API utilisée

Framework REST de Django pour le backend Django

* https://api/blog/
* https://api/blog/1/

GET
​/blog​/blog_list

POST
​/blog​/
blog_create

GET
​/blog​/{id}​/
blog_read

PUT
​/blog​/{id}​/
blog_update

PATCH
​/blog​/{id}​/
blog_partial_update

DELETE
​/blog​/{id}​/
blog_delete


### Librairies utilisées 

**Django**

* djangorestframework
* markdown
* django-filter  
* django-storages

**Reactjs**

* react
* react-dom
* react-redux
* react-router-dom
* node-sass
* react-scripts
* react-validation
* redux
 
******************************************************************************************************************************
## Joel Yepgang

Titre : « Pouvoir gérer une galerie photos»

Type : user story

Description :
En tant que directrice , je souhaiterai gérer une galerie photos afin de présenter nos activités.. (US3)

### Règles métiers :
Le bouton upload , download et delete permettent respectivement d’ajouter, télécharger et supprimer  les photos.
Quand j’ajoute une photo, un parent , visiteur ou accueillante peut consulter sur le site et  dans leur espace personnel respectif.<br>

Prérequis :  <br>

1. Disponibilité de la page d'accueil<br>

2. Mise en place de la base de données pour <br>
* stocker les images sous forme de fichier dans le système de fichiers et créer un enregistrement dans une table avec le chemin exact de l'image.
* stocker l'image elle-même dans une table en utilisant une "image" ou "données binaires" type de données du serveur de base de donnée <br>
* stocker les informations utilisateurs <br> 


Critères d’acceptances :<br>
Scénario:<br><br>
Etant donné que je suis sur la page de connexion <br>
Et que j'ai un accès à mon espace personnel (Directrice)<br> 
Quand je clique sur le bouton galerie<br>
Alors j'ai un accès aux différentes fonctionnalités (sélectionner un Album pour effectuer une suppression ou la modifier)<br><br>
Quand je clique sur ajouter un Album <br>
Alors je peux sélectionner un album existant, modifier son contenu, le supprimer <br>
Alors je peux ajouter des photo dans un album puis effectuer la sauvegarde.<br>
  * en cas de réussite les images correspondantes apparaitrons  dans l'album photo correspondante <br>
  * en cas d'erreur , je peux créer un nouvel album où je peux attribuer un titre puis le sauvegarder.<br><br>

Quand je sélectionne un Album de la galerie <br>
Alors je peux télécharger des photos depuis un support et le stocké dans cet album <br><br>
Quand je clique sur le bouton supprimé d'un Album <br>
Alors je supprime l'album sélectionner<br> 
* en cas de réussite l'album est supprimé de la galerie
* en cas d'erreur un aperçu de l'album et de son contenu reste disponible

### Maquette 

![ Maquettes Galerie Photo](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/selectionnerAlbum.JPG)
![ Maquettes Galerie Photo](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/modifieAlbum.JPG)
![ Maquettes Galerie Photo](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/creerAlbum.JPG)



### API utilisée

Framework REST de Django pour le backend Django

* https://api/galerie/
* https://api/galerie/2/ <br><br>

**galerie_list** <br>
GET​/galerie/ 
**galerie create** <br>
POST​/galerie​/

**galerie_read** <br>
GET/galerie/{id}​/

**galerie_update** <br>
PUT​/galerie/{id}​/

**galerie_partial_update** <br>
PATCH​/galerie​/{id}​/


**galerie_delete** <br>
DELETE/galerie/{id}​/


### Librairies utilisées 

**Django**
* pip install djangorestframework
* pip install markdown
* pip install django-filter  

**Reactjs**
* npm i -s react-dom
* npm i -s react-router
* npm i -s react-router-dom
* npm i -s node-sass
=============================================================================================================================
## Update
============================================================================================================================


## Titre : Gestion de l’Agenda

**Description :** <br>
En tant que directrice, j’aimerais gérer un agenda afin de planifier les activités futures. <br>

**Règles métiers :**  <br>
Implémentation d’une page Agenda  qui sera accessible depuis la page d’accueil . <br> 
Pour éditer  les informations dans l’agenda,un formulaire s’ouvrira pour permettre d’ajouter,  modifier ou sauvegarder  les activités. <br> 

**Prérequis :**  <br>
Mise en place de la base de données  <br>
Disponibilité de la page d'accueil <br>
 
**Critère d’acceptation 1:**  <br>
ETANT DONNÉ : que je souhaite ajouter une nouvelle activité dans l’agenda <br>
QUAND : j’ appuie sur le bouton “ajout activité” <br>
ALORS:  S’ouvre un formulaire qui me permet d’ajouter les informations comme date , heure, titre description  et catégorie(petit & grand) <br>

**Critère d’acceptation 2 :**  <br>
ETANT DONNÉ : que je souhaite  enregistrer/modifier une nouvelle activité  <br>
QUAND : tous les champs du formulaire sont correctement rempli <br>
ET :la plage horaire de cette activité est disponible pour la même catégorie d’enfant  <br>
ALORS : je peux cliquer  sur  “sauvegarder” <br>
ET : notification pop-up avec comme message "nouvelle activité enregistrée"  <br>  

**Critère d’acceptation 3 :**  <br>
ETANT DONNÉ : que je souhaite  enregistrer/modifier une nouvelle activité  <br>
QUAND : tous les champs du formulaire sont correctement rempli  <br>
ET :la plage horaire de cette activité est déjà réservée par la même catégorie d’enfant  <br>
ET : notification pop-up contenant le message "opération impossible! cette plage horaire est déjà réservée par le même groupe"  <br>

**Critère d'acceptation 4:**  <br>
ETANT DONNÉ: que je souhaite modifier une activité dans l’agenda  <br>
QUAND: je sélectionne l’activité se trouvant dans l’agenda  <br>
ALORS:  le formulaire s’ouvre   <br>
ET : après modification du formulaire , je clique sur  “sauvegarder”  <br>

**Critère d'acceptation 5:**  <br>
ETANT DONNÉ: que je souhaite supprimer une activité dans l’agenda. <br>
QUAND: je clique sur l’activité se trouvant dans l’agenda. <br>
ALORS:  le formulaire s’ouvre  et je peux cliquer sur le bouton “supprimer” pour supprimer  <br>
ET : notification pop-up contenant le message " l'événement supprimé ”   <br>

### Maquette 
![maquette agenda](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/Agenda.png)<br>
![maquette agenda 1](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/Agenda1.png)<br>
![maquette agenda 2](https://github.com/bricekouetcheu/Les-lionceaux/blob/nadia/maquettes/Agenda2.png)<br>


***
## Joel Yepgang



## Titre : gérer l’activité des enfants

**Description :** <br>
En tant qu’accueillante , j’aimerais me connecter afin de mettre à jour la fiche hebdomadaires des enfants(US10)

**Règles métiers :**  <br>
 Depuis la page d’accueil , lorsque je me connecte à mon espace accueillante, je dois pouvoir visualiser les activités déjà réaliser en fonction du  jour, la date et l’heure, par les groupes (grands ou  petits). Quand je clique sur le bouton ajouter, . je dois pouvoir éditer des remarques et/ou remplir la fiche hebdomadaire des enfants et aussi modifier ou supprimer une activité.
	
**Prérequis :**  <br>
Disponibilité  de la base de données
Disponibilité de la page d'accueil <br>

**Critère d'acceptation 1:**  <br>
ETANT DONNEE : que je souhaite ajouter une nouvelle activité hebdomadaire
QUAND : l’accueillante appuie sur le bouton valider du formulaire d’ajout
ALORS: Ajout de la nouvelle activité
ET : notification pop-up avec comme message "nouvelle activité hebdomadaire enregistrée" <br>

**Critère d'acceptation 2:**  <br>
ETANT DONNEE : que je souhaite modifier ou supprimer une activité déjà encodée
QUAND : je sélectionne une activité à "modifier" ou à supprimer
ALORS  je peux effectuer une modification et/ou la supprimer:  . 

en cas de réussite , notification pop-up contenant le message "opération réussite! 
En cas d’erreur « notification pop-up contant le message « Veuillez vérifier votre encodage » <br>
### Maquette <br>
![accueillante connexion](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/Accueillante%20connexion.JPG) <br>
![ajout activité](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/ajoutActivit%C3%A9.JPG) <br>
![modifcation activité](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/supprimerModifierActivit%C3%A9.JPG)



