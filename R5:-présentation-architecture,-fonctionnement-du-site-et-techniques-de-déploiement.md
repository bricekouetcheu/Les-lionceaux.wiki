## Architecture et fichiers(4.1b)

Au niveau de l’ architecture, le framework Django utilise l'architecture MVT (Model-view -Templates) qui s'inspire de MVC ( Model-view-controller ) qui est utilisé dans d’autres langages de programmation.
Cette architecture ci-dessous  reprend les définitions de modèle et de vue.

Le template est un fichier HTML récupéré par la vue et envoyé au visiteur avec les données des modèles.

![MVT](https://github.com/bricekouetcheu/Les-lionceaux/blob/aurelle/Capture5.PNG)

# Techniques de déploiement <br><br>
comparatif  Heroku VS VPS <br><br>
**Heroku :**<br>

* Cloud "géré" (environnement déjà configuré)
* Exécute des instances AWS
* Polyvalent (exécute n'importe  application)
* Propriété de Salesforce
* De nombreux modules complémentaires
* Très évolutif
* Déploiement facile ( git push heroku master)
<br><br>
**VPS :** <br>
* Hébergement partagé
* Nous devons installer nous-même l'environnement
* Très difficile de garder les gemmes / rubis / rails à jour
* Coûte plus que Heroku
* Si quelqu'un d'autre cause des problèmes sur le serveur, notre application est également touchée.<br><br>

Pour notre projet côté Backend nous avons utiliser Heroku qui est une entreprise créant des logiciels pour serveur qui permettent le déploiement d'applications web.

il offre deux technique de déploiement 
* HEROKU CLI
* GITHUB

Pour notre projet, nous avons créer une application dans Heroku qui correspond à l'application que nous souhaitions déployer par la suite nous avons eu besoin des pipeline ce qui nous a permis de définir la façon dont nous devrions déployer notre application.

cependant, notre pipeline est composé de trois étapes:<br>

* Les Review Apps
* La staging
* La production

et étant donné que notre code est sur notre github, nous avons autoriser Heroku à se connecter à notre repositories.
Ainsi :

* pour les reviews app : lorsque nous créons une Pull Request (PR) sur notre repository GitHub, Heroku détecte notre PR et fais un déploiement automatique de notre app pour cette PR.
* La staging : elle est connecté directement à notre branche master et lorsque celle-ci subit une mise à jour , Heroku déploiera automatiquement une application de staging
* La production : la finalité de la pipeline, elle est connectée directement à votre branche master et c’est le même chose que pour la staging, Heroku déploiera automatiquement notre application en production.<br>
![deploieHeroku](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/deploiement1.JPG) <br><br>
![deploe2](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/maquettes/deploiement2.JPG) <br><br>

Actuellement, notre code source est hébergé  sur github (**frontend, backend**), nous utilisons le système CID de heroku pour faire le déploiement.<br><br>le stockage de donné est fait par postgres qui est hébergé sur **amazon**portant le nom de **service RDS**. les images sont stocké également via le **service S3 d’amazone.**




 



