# TP8. Interface d'accès - RMI, JNDI, Client Container

Documentation associée :

* http://blog.akquinet.de/2014/09/26/jboss-eap-wildfly-three-ways-to-invoke-remote-ejbs/
* https://docs.jboss.org/author/display/WFLY9/Remote+EJB+invocations+via+JNDI+-+EJB+client+API+or+remote-naming+project
* https://github.com/wildfly/quickstart/tree/9.x/app-client
* http://www.jmdoudoux.fr/java/dej/chap-jndi.htm



### Accéder aux EJB depuis un autre programme

Pour pouvoir accéder aux EJB depuis une autre JVM, RMI va être utilisé. Néanmoins, beaucoup de choses sont cachées. Avec l'écolution de JEE, plusieurs façon d'accéder aux EJB ont émergées :
* une méthode consiste à faire un lookup JNDI pou récupérer une référence à l'EJB côté serveur
* une autre méthode consiste à utiliser un nommage standard : ejb:/...
* enfin une dernière méthode consiste à packager une application qui sera lancée via le conteneur Client.

Nous allons ajouter un module à notre projet afin d'isoler les classes clientes du rest de l'application.

Il faut tout d'abord ajouter un module dans le projet parent ainsi qu'une gestion de la dépendance de wildfly ejb client.

```
#!xml

<dependencyManagement>  
  <dependencies>
    (...)
    <dependency>
			<groupId>org.wildfly</groupId>
			<artifactId>wildfly-ejb-client-bom</artifactId>
			<version>${version.wildfly-client}</version>
			<type>pom</type>
		</dependency>
	</dependencies>
</dependencyManagement>
(...)
<modules>
	<module>filestore-ejb</module>
	<module>filestore-web</module>
	<module>filestore-ear</module>
	<module>filestore-client</module>
</modules>
```

Ensuite il s'agit de créer un nouveau projet maven à l'intérieur du projet parent :

```
#!xml

<project
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd"
	xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<modelVersion>4.0.0</modelVersion>
	<artifactId>filestore-client</artifactId>
	<name>The FileStore : Client Module</name>
	<packaging>jar</packaging>

	<parent>
		<groupId>fr.miage.jayblanc</groupId>
		<artifactId>filestore</artifactId>
		<version>1.0.0-SNAPSHOT</version>
	</parent>

	<dependencies>
		<dependency>
			<groupId>javax</groupId>
			<artifactId>javaee-api</artifactId>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>fr.miage.jayblanc</groupId>
			<artifactId>filestore-ejb</artifactId>
			<type>ejb</type>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.wildfly</groupId>
			<artifactId>wildfly-ejb-client-bom</artifactId>
			<type>pom</type>
			<scope>provided</scope>
		</dependency>
	</dependencies>

</project>
```

#### Utiliser un lookup JNDI simple (remote-naming)

Nous allons écrire une classe avec un méthode main permettant d'envoyer un fichier depuis un simple appel en ligne de commande. Cette classe va donc devoir faire appel à notre EJB FileService en utilisant l'interface remote (RMI) exposée par le serveur Wildfly. Wildfly expose les EJB de deux manières, une en utilisant remote-naming et une autre utilisant un nommage standard ejb. Dans les deux cas, il faut passer par l'annuaire JNDI pour récupérer un Objet de type FileService et pour pouvoir appeler ses méthodes.

Nous allons encapsuler ses appels au service dans une classe client qui se chargera de faire le lookup nécessaire dans l'annuaire JNDI et de passer les paramètres.

```
#!java

public FileStoreClient {
  (...)

  public static void main(String args[]) throws FileServiceException,	IOException, NamingException {
		FileStoreClient client = new FileStoreClient();
		Path path = Paths.get(args[3]);
		client.postFile(args[0], Arrays.asList(args[1].split(",")), args[2], path.getFileName().toString(), path);
  }
}
```

Ajoutez le code qui permet de faire un lookup via JNDI permettant de récupérer une référence vers l'objet FileService. Les classes qui servent à l'API JNDI font partie de Java SE et sont toutes localisées dans le package javax.naming. La première chose à faire est d'initialiser un context JNDI :

```
#!java

InitialContext context = new InitialContext(env);
```

Cette classe InitialContext utilise une map en paramètre afin de configurer ce context. Le paramétrage du context est directement lié au type d'annuaire JNDI que nous allons utiliser (notamment l'implementation à utiliser). En parcourant la documentation de wildfly, identifiez les paramètres à passer au context pour pouvoir l'utiliser convenablement. Il vous suffira ensuite de faire un lookup comme ceci :

```
#!java

FileService service = (FileService) context.lookup("filestore-ear/filestore-ejb/fileservice!org.filestore.ejb.file.FileService");
```

Testez maintenant l'appel de méthode à distance.

* Pourriez vous appeler le service d'une autre machine (celle de votre voisin par exemple) ?

#### Utiliser un lookup JNDI basé sur un nom standard (ejb-remote)

Modifiez votre code pour récupérer l'objet FileService en utilisant la librairie EJB Client. Les modifications portent sur les paramètres du contexte mais également le nom sur lequel faire le lookup.

* Quelles différences y-a-t il à utiliser cette méthode ?

#### Ecrire un programme client à déployer dans le Client Container

Sur la base de ce code : https://github.com/wildfly/quickstart/tree/9.x/app-client  adaptez l'application pour permettre de la déployer dans le container client.

* Pensez vous qu'il soit nécessaire d'utiliser JNDI ? Pourquoi ?
