![db](https://github.com/bricekouetcheu/Les-lionceaux/blob/master/maquettes/dbUpdate.JPG)

Pour la base de donnée, nous avons créer plusieurs tables à savoir:<br>
 * La table 'Enfant' qui contient les informations relatives à l'enfant(nom, prénom, groupe...) et qui est liée: <br>
     * A la table 'Groupe' par une clé étrangère 'id_Groupe' <br>
     
 * la table 'Utilisateur' qui contient les informations relatives à la directrice, aux parents, à l'accueillante  est liée: <br>
    * A la table Galerie par la clé étrangère 'id_galerie'
    * A la table Album par la clé étrangère 'id_album'
    * A la table Blog par la clé étrangère 'id_blog'
    * A la table Activité par la clé étrangère 'id_activite'
    * A la table Agenda par la clé étrangère 'id_agenda' <br>

* La table 'Groupe' qui contiendra les différents groupes d'enfants de la crèche sélectionné par tranche d'âge 
* La table 'Galerie' qui contient les différents Album contenant des images. 
* La table 'Album' qui contient les différentes images de la creche. 
* La table 'Blog' qui contient les différentes articles éditer par la Directrice.
* La table 'Activité' qui contient l'ensemble des programmes de la crèche,qui est liée: <br>
   * A la table 'Groupe' par une clé étrangère 'id_Groupe'

* La table 'Agenda' les dates des activités des enfants en fonction des groupes auxquels ils appartiennent.
