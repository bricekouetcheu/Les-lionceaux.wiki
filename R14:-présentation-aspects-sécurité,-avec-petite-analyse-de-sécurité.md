 **Présentation aspects sécurité**
 
Par mesure de sécurité de l’application, nous entendons la confidentialité des données échangées, leur intégrité et l’authentification.

 # **Partie logicielle** <br>
Pour pallier tous les problèmes de sécurité, nous avons utilisé un framework Django qui  apporte des modules de sécurités comme par exemple  les réglages **SESSION_COOKIE_SECURE** et **CSRF_COOKIE_SECURE**  que nous avons mis à True dans notre projets (voir settings middleware). 
Cela indique au navigateur qu’il ne doit envoyer les cookies que par des connexions HTTPS. Notez que cela signifie que les sessions ne fonctionneront pas en HTTP et que la protection CSRF empêchera l’acceptation de données POST par HTTP.<br>
 
# **Partie DB** <br>
Concernant les attaques malveillants , nous avons également protéger notre site contre les attaques de type **Cross site request forgery**  (CSRF) en activant **django.middleware.csrf.CsrfViewMiddleware**. Ce type d’attaque se produit quand un site Web malveillant contient un lien, un bouton de formulaire  destiné à effectuer une action sur votre site Web ,en utilisant les informations d’identification d’un utilisateur connecté qui visite le site malveillant dans son navigateur.<br>
# **Partie serveur**
Au niveau du serveur , nous avons opté de migrer nos données sur une base de données PostgreSQL se trouvant dans le cloud Amazon Web Services (AWS)  et de stocker tout nos fichiers sur un serveurs de stockage S3 .<br>
AWS est la plateforme cloud la plus complète conçu pour permettre aux fournisseurs d'applications d'héberger rapidement et de manière sécurisée les applications.<br/>
Nous avons choisi d'héberger les données sur le cloud Amazon  pour éviter le risque de perdre les données des utilisateurs et pour la disponibilité de notre site.

En plus de la sécurité de l’application qu’offre AWS, il propose  également une infrastructure sécurisée et fiable.

Pour accéder aux données personnelles des utilisateurs, nous avons mis en place un système d’authentification. Grâce à AWS les mots de passe seront automatiquement chiffré et respecte les exigences de complexité des mots de passes.
###  Rapport test sécurité du site

[rapport sécurité du site](https://github.com/bricekouetcheu/Les-lionceaux/tree/nadia/Rapport_s%C3%A9curit%C3%A9)
