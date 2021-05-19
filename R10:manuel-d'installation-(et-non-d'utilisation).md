## Introduction 

Il s'agit d'une simple application Web Les lionceaux construite à l'aide de React.js (front-end) et Django (back-end) .<br>
La mise en place de l'application commence par la création d'un environnement de travail  **IDE: pycharm (backend) , visual code (frontend)**
 ainsi  qu'un **github** pour héberger notre code source .<br>


## Organisation de travail 

Notre méthode nécessite de créer deux applications séparément d'abord l'application Django (views.py) et les urls (urls.py) et ensuite React (npm run build).<br> 

**Voir technologies utilisées** ([outils utilisés](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R18:--fonctionnement-du-groupe,---outils-utilis%C3%A9s#outils))

## Condition préalable

### Backend 
1. Installation et configuration du backend <br> 
 - création d'un répertoire  backend qui contiendra notre application django <br> 
 - mise en place  et activation d'un environnement virtuel : <br>
**python3 -m venv venv** <br>
**source venv/bin/activate** <br> 
 - Installez les dépendances :
**pip install -r requirements.txt**
 - création d'un nouveau projet Django nommé crechesite <br>
 - création d'une application django  appelé crecheapp <br>
 ensuite exécuter des migrations et démarrer le serveur.<br>
 
**Voir architecture backend** ([backend-architecture](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R3:-justification-choix-back-end#architecture-backend-41a))

2. Configuration API
- mise  à jour  de la section  INSTALLED_APPS dans le fichier backend/settings.py
- Pour permettre les opérations API CRUD entre le frontend et le backend, nous devons utiliser le Framework Django REST 
ainsi que les en- têtes Django CORS .<br>

En plus du framework Django REST puissante et flexible pour la création d'API Web, Django CORS Headers est une application Django permettant de gérer les en-têtes de serveur requis pour le partage de ressources cross-origin (CORS) .<br>
Django exporte les API REST à l'aide de Django REST Framework et interagit avec la DB à l'aide de Django Model.<br>
Après l'installation des dépendances requises,  nous  avons  ajouté rest_framework et corsheaders à la liste des applications installées( voir le fichier backend/crechesite/crechesite/settings.py) et   tout en adaptant les sections INSTALLED_APPS et en MIDDLEWARE en conséquence. <br>
- Création de sérialiseurs pour le modèle et les vues Django <br>
 Nous avons implémenté les sérialiseurs pour convertir les instances de modèle en JSON afin que le frontend puisse fonctionner facilement avec les données reçues, ce qui nécessite l'importation des sérialiseurs et la définition serializers.ModelSerializer comme  paramètre de classe de modèle (voir backend/crechesite/crecheapp/serializer.py). <br>
- Mise à jours le backend/crechesite/crechesite/urls.py <br>
nous sert de routeur pour effectuer les requêtes : crecheapp/api/id <br>

 voir API([API-documentation ](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R9-:--API))

### Frontend

1. Création d'une nouvelle application React <br>
Après l'installation de Node.js, vous pouvez démarrer rapidement la création de votre première application React dans un répertoire Frontend  à l'aide des commande suivante : <br>

**npx create-react-app frontend** <br>
**npm start** <br>


2. Développement l'application React 
 mise en place des dépendances nécessaires (voir [outils utilisés](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R18:--fonctionnement-du-groupe,---outils-utilis%C3%A9s#outils))

3. Connecter Django à React

Pour effectuer les requêtes aux points de terminaison de l'API sur le serveur Django, nous aurons besoin d'installer une bibliothèque JavaScript appelée **Axios**<br>
Axios est un client HTTP populaire basé sur la promesse, doté d'une API facile à utiliser et pouvant être utilisé à la fois dans le navigateur et Node.js <br>
Nous allons installer Axios : **npm install axios**  et vérifier  dans le package json si l'installation réussie et ensuite 
nous procéderons à  la  configuration d'un proxy dans le  dossier services/blog.service.js <br>
Le proxy aidera à tunneliser les requêtes API vers http: https://crechesite.herokuapp.com/api/ où l'application Django les gérera, afin que nous puissions simplifier l'écriture des requêtes.<br>

4. Testez l'application Web

Vous pouvez vérifier si tout fonctionne en exécutant simultanément React et Django<br>
**npm start** <br>
**python manage.py runserver** <br>

Voir arborescence des fichiers ([Frontend React](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R4:-justification-choix-front-end))

### Base de données et stockage de fichiers 
- Configuration d'un compte AWS 
- Création d'une base de donnée Postgrésql sur le cloud AWS Amazon via le service RDS.<br>
- Mise à jours de notre fichier settings et lancer les commandes de migrations. <br>
- Migration de la base de données SQLITe vers PostgresQL <br>
- Création d'un serveur de stockage de fichiers et images via le service S3 sur AWS Amazon<br>
- Mise à jour du fichier crechesite/storage_backend.py et installation des librairies nécessaires ([outils utilisés](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R18:--fonctionnement-du-groupe,---outils-utilis%C3%A9s#outils))<br>

 
### Déploiement 
 

Voir technique de déploiement [déploiement Héroku](https://github.com/bricekouetcheu/Les-lionceaux/wiki/R5:-pr%C3%A9sentation-architecture,-fonctionnement-du-site-et-techniques-de-d%C3%A9ploiement#techniques-de-d%C3%A9ploiement)


 ## Architecture du site
![architecture deploiements](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/architectureProjet2.png)

 ### Résumé  du fonctionnement du site

**RDS AWS**: Relational Database Service (ou Amazon RDS ) est un service de base de données relationnelle distribué par Amazon Web Services (AWS). Il s'agit d'un service Web fonctionnant «dans le cloud» conçu pour simplifier la configuration, le fonctionnement et la mise à l'échelle d'une base de données relationnelle. <br><br>
**DRF** : Django REST framework qui est une boite à outils puissante et flexible qui nous facilite la création d'application web API  <br><br>
**Axios** :Composant react utilisé pour les rappel de fonction enfant, elle permet le rendu des requêtes asynchrones.<br><br>
**Heroku** :Plateforme en tant que service (PaaS) qui permet de créer, d'exécuter et d'exploiter des applications entièrement dans le clou. <br><br>
**S3 AWS**: Simple Storage Service ,service de stockage d'objet offrant une évolutivité, une disponibilité des données, une sécurité et des performances de pointe.<br><br>
**Netlify** : services d'hébergement et de cloud computing qui fait de la CI / CD.

