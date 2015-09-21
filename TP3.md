# TP3. Persistence JPA

### Récupérez le code source

Dans votre dépôt maven qui contient les sources de votre projet, ajoutez mon dépôt comme remote repository afin de pouvoir récupérer le code de base des TPs : 

```
git remote add jayblanc https://bitbucket.org/jayblanc/filestore.git
```

Afin de mettre à jour les référence vers mon dépôt lancez un 

```
git fetch jayblanc
```

Vous pouvez maintenant faire un merge de votre branche master (ou celle dans laquelle vous travaillez) avec la branche qui servira de base aux TP 3 : d3fg67)

```
git merge jayblanc/d3fg67
```

Vous constaterez que beaucoup de modifications ont été apportées par rapport à votre code du TP précédent. Vous pouvez repartir d'un dépôt GIT vierge si vous préférez.

La structure du projet a également changé, il contient désormais 3 modules maven supplémentaires. Les modules maven permettent de construire plusieurs artefacts simultanément. C'est utile notamment
pour les projets JEE qui contiennent souvent un artefact pour les EJBs (de type jar), un par module web (de type war) et un pour l'assemblage de l'application (de type ear).

Afin de ne pas créer de problèmes avec le noms des artefacts, nous utilisons tous les mêmes artefact id mais nous allons utiliser des groupes id différents.

Modifiez les 4 poms pour avoir un group id du genre fr.miage.<votre_pseudo> 

Vous constaterez également qu'un dépôt maven spécial (celui que j'ai créé sur openshift) a été configuré pour servir de base de téléchargement mais également pour publier vos artefacts (c'est pour ça qu'il faut un groupe id pour chacun).

Lorsque vous avez modifié les noms des groupes, essayez de faire un 

```
mvn clean package deploy
```

* Que se passe-t-il ?
* Que faudrait-il faire pour que la commande fonctionne ?


### Persistence JPA

Dans le code source, une classe FileItem (POJO) a été créée afin de modéliser les données associées à un Fichier qui sera déposé par un utilisateur.

Nous voudrions rendre cette classe persistente à l'aide de JPA (Java Persistence API). Ajoutez les annotations nécessaires afin de permettre cette persistence.

### Tester 

Quelles sont les possibilités pour tester notre Entité JPA dans un test JUnit ?

Ajouter le code permettant de tester cette entité.


### Voir le code SQL qui est généré

Trouvez le moyen d'afficher le code SQL que hibernate génère pour créer le schéma de la base de donnée et qu'il utilise pour charger les entités dans la base.

[[http://docs.jboss.org/hibernate/orm/5.0/userGuide/en-US/html_single/]]


### Création de requêtes spécifiques

Afin de pouvoir lister tous les fichiers, ajoutez une requête JPQL (NamedQuery) dans l'entité.

### Gestion d'un cache d'entités

Hibernate permet de gérer un cache d'objet et de requête, où pensez vous qu'il soit nécessaire d'agir pour activer ce cache ?





