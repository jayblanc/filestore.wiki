# TP4. Logique métier (partie 1) - EJB, JTA

### Récupérez le code source

Afin de mettre à jour les référence vers mon dépôt lancez un 

```
git fetch jayblanc
```

Vous pouvez maintenant faire un merge de votre branche master (ou celle dans laquelle vous travaillez) avec la branche qui servira de base aux TP 4 : 54bc12)

```
git merge jayblanc/54bc12
```

Attention, ne mergez pas les groupeid de vos artefacts...


### Faire du Binary Store un Session Bean

Nous allons en premier lieu transformer le binary store en un SessionBean qui s'initilisera au démarrage de l'application et qui n'aura qu'une seule instance (singleton).

Ajoutez les annotations qui permettent de faire cela dans la classe BinaryStoreServiceBean et BinaryStoreService.


### Téléchargez Wildfly 9.0.1.Final

Spécifiez l'emplacement de votre wildfly local dans une propriété de votre fichier settings.xml de maven : 

```
#!xml

<settings>
  (...)
  <profiles>
    <profile>
      <id>default</id>
      <properties>
        <wildfly-home>/opt/wildfly-9.0.1.Final</wildfly-home>
      </properties>
    </profile>
  </profiles> 
  <activeProfiles>
    <activeProfile>default</activeProfile>
  </activeProfiles>
</settings>
```

Utilisez la configuration de base standalone-full.xml pour démarrer wildfly puis utiliser le plugin wildfly pour deployer votre application dans le serveur : 

```
$WILDFLY_HOME/bin/standalone.sh -c standalone-full.xml
mvn clean package wildfly:deploy
```

* Que constatez vous sur les logs du serveur pendant le deploiement ?

Une interface d'administration vous permet de voir beaucoup d'informations sur le serveur et notamment les applications deployées : 

```
http://localhost:9990/console
```

### Intégrer la gestion de la persistence

Pour que la persistence fonctionne, il faut déclarer une persistence unit dans votre application (comme dans le test). A la différence des tests, la gestion des connections à la base de données
est assurée par le serveur. Dans le fichier de configuration de wildfly ($WILDFLY_HOME/standalone/config/standalone-full.xml), une data source est déjà créée. Localisez cette datasource et 
adaptez le fichier de persistence suivant pour qu'il l'utilise : 

```
#!xml

<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd"
	version="2.1">
	<persistence-unit name="filestore-pu">
		<jta-data-source> ${TODO: REPLACE_ME} </jta-data-source>
		<properties>
			<property name="hibernate.hbm2ddl.auto" value="create-update" />
			<property name="hibernate.show_sql" value="false" />
			<property name="hibernate.cache.use_second_level_cache" value="false" />
			<property name="hibernate.cache.use_query_cache" value="false" />
		</properties>
	</persistence-unit>
</persistence>
```

Utilisez maven pour redeployer votre application : 

```
mvn clean package widlfly:redeploy
```

* Que constatez vous comme changement dans les logs du serveur au deploiement ?

### Implémentez le FileStoreService pour permettre de persister les FileStore Item depuis le bean 

Déclarez le Session Bean avec une interface Remote et un logger: 

```
#!java

@Stateless(name = "fileservice")
@Remote(FileService.class)
public class FileServiceBean implements FileService {
	
	private static final Logger LOGGER = Logger.getLogger(FileServiceBean.class.getName());

}
```

Pour pouvoir utiliser l'entity manager, il faut l'injecter : 

```
#!java

@PersistenceContext(unitName="filestore-pu")
private EntityManager em;
```
