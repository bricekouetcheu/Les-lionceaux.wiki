# Description des Users Stories<br>
 
### Aurelle Awountsa

**Titre** : « Faire la page de présentation du site de la crèche les lionceaux»

**Type** : user story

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
Et je sais voir des photos de la crèches<br>
Et je sais voir le blog<br>
Et je sais voir le projet pédagogique de la crèche <br>
Et je sais aussi avoir le contact de la crèche<br>
Quand je clique sur l’onglet Home<br>


## BRICE KOUETCHEU

Titre : gerer l’agenda

Description :
En tant que directrice, j’aimerais gérer un agenda afin de planifier les activités futures.


Règles métiers :
un petit formulaire contenant les informations de l’activité apparait quand je tape sur le bouton « ajouter une nouvelle activite »<br>
une liste des activités a venir apparait lorsque je clique sur le bouton « consulter l’agenda »<br>

Critère d’acceptation :<br>
ETANT DONNEE : que je souhaite ajouter une nouvelle activité<br>
ET : la date de cette activité est déjà réservée par une autre activité<br>
ET : l’heure de cette activité est déjà réservée par une autre activité<br>
QUAND : la directrice appuie sur le bouton valider du formulaire d’ajout<br>
ALORS: pas d’enregistrement de la nouvelle activité <br>
ET : notification pop-up signalant qu’une activité est déjà programmée pour cette plage horaire<br> 

## Nadia Mbarushimana

Titre  : Gestion d’un blog 

 **Description** 

En tant que directrice, j’aimerais mettre à disposition des parents un blog afin de leur fournir des conseils sur l’enfance ainsi que les éphémérides.


**Règles métiers** :

Implémentation d’une page  web  qui contiendra des conseils sur l’enfance  ainsi que les éphémérides  sur la crèche .   Cette page doit contenir un champ texte qu’on peut éditer ou supprimer  grâce à  différents boutons qui permettent de modifier , ajouter  et supprimer  les informations  .
Ces informations pourront par la suite être sauvegardées  et  adaptées dans le blog .

 **Critères d’acceptances**:

**Scénario**

Etant donnée que je suis sur cette page <br>
Et que j’ai des informations à ajouter dans cette page <br>
Quand je  clique sur le bouton ajouter   les informations .<br>
Alors un champs texte  s’ouvre pour me permettre d’ajouter  un texte 


Etant donnée que je suis sur cette page <br>
Et que j’ai besoin  de modifier le contenu <br>
Quand je clique sur le bouton modifier  .<br>
Alors le  champs texte cible   s’ouvre pour me permettre de modifier le texte


Etant donnée que je suis sur cette page ,<br>
Et que J’ai besoin de sauvegarder les informations ajouter <br> 
Quand je clique sur le bouton sauvegarder <br>
Alors les informations sont mises à jours dans le blog 


Etant donnée que je suis sur cette page ,<br>
Et que J’ai besoin de supprimer le champs texte  pour en créer un autre <br>
Quand je clique sur le bouton supprimer <br>
Alors le champs contenant les informations  est supprimé

======================================

## Update


Critère d’acceptation :<br>
ETANT DONNEE : que je souhaite ajouter un article dans le blog
ET : le titre ,la description, l'auteur de l'article <br>
ET : la date  et l'heure de création de l'article <br>
QUAND : la directrice appuie sur le bouton "rédiger" <br>
ALORS: Une section contenant des champs pour le titre ,la description, l'auteur et la date de création de l'article est crée   <br>

ETANT DONNEE : que je souhaite une image de couverture dans l'article du blog <br>
ET  que j'ai déjà crée mon article <br>
QUAND : la directrice appuie sur le bouton "couverture" <br>
ALORS: Elle est rédigée vers les images se trouvant dans son répertoire en local pour un upload  <br>

ETANT DONNEE : que je souhaite voir un aperçu de l'article avant la publication <br>
Et que je peux modifier mon article <br>
QUAND : la directrice appuie sur le bouton "aperçu" <br>
ALORS: Une autre page s'ouvre pour afficher l'article  <br>

ETANT DONNEE : que je souhaite publier l'article <br>
QUAND : la directrice appuie sur le bouton "publier" <br>
ALORS: Dans la page blog , je peux voir les articles publiés <br>

ETANT DONNEE que l'article existe <br>
Et que J’ai besoin de le supprimer  <br>
QUAND la directrice clique sur le bouton "supprimer" <br>
ALORS l'article et son contenu sera supprimées <br>

***
## Joel Yepgang

Titre : « Pouvoir gérer une galerie photos»

Type : user story

Description :
En tant que directrice , j’aimerais gérer une galerie photos afin de présenter nos activités.. (US3)

### Règles métiers :
Le bouton upload , download et delete permettent respectivement d’ajouter, télécharger et supprimer  les photos.
Quand j’ajoute une photo, un parent , visiteur ou accueillante peut consulter sur le site  dans leur espace personnel dédié.

Tests d’acceptances :
Scénario:
* Etant donné que je suis sur la page de connexion

Et que j'ai un accès à mon espace personnel et à l’onglet galerie 
Quand je clique sur le bouton ajouter de galerie
Alors je suis redirigé vers un support de stockage pour uploader 

Quand je clique sur le bouton downloader de galerie 
Alors je peux télécharger des photos
Quand je clique sur le bouton delete de galerie 
Alors je supprime des photos




