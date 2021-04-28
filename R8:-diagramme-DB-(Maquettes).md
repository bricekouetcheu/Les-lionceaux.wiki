![db](https://github.com/bricekouetcheu/Les-lionceaux/blob/joel/Base%20de%20donnee/imageDBcreche/Bd_PrototypeV2.jpg)

Pour la base de donnée, nous avons créer plusieurs tables à savoir:
 * La table 'Enfant' qui contient les informations relatives à l'enfant(nom, prénom, groupe...) et qui est liée:
     * A la table 'Parent' par une clé étrangère 'id_parent'
     * A la table groupe par la clé étrangère 'groupeid_groupe'
 * la table 'Parent' qui contient les informations relatives aux différents parents et qui est liée:
     * A la table login par la clé étrangère 'id_login'
* La table 'Facturation' qui contiendra les facturations des parents et est liée à la table 'Parent4 par la clé étrangère 'id_parent'
* La table 'Groupe' qui contiendra les différents groupes d'enfants de la crèche sélectionné par tranche d'âge 
* La table 'Login' qui contiendra les identifiants de tout utilisateur nécessitant une identification pour accéder aux différentes pages qui leurs sont autorisées.
* La table 'Employés' qui contiendra les différents employés de la crèche autre que la directrice et qui est liée:
     * A la table 'Login' par la clé étrangère 'id_login'.
     * A la table 'Groupe' par la clé étrangère 'idgroupe'.
* La table 'Directrice' qui contiendra les données relatives à la directrice. Elle est liée à la table 'Fonction' par la clé étrangère 'id_fonction'. 