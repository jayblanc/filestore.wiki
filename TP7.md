# TP7. Scheduler et Sécurité - EJB, Batch, JAAS


### Nettoyer les FileItem périmés

Nous voudrions supprimer les fichiers qui n'ont pas été téléchargés depuis un certain temps afin de ne pas saturer l'espace du serveur inutilement. Pour cela, nous allons écrire une méthode qui s'execute périodiquement (une sorte de cron) afin de trouver et de supprimer les fichiers périmés. Cette méthode pourrait prendre du temps et nécessiter d'petre découpée en plus petites tâches. Dans ce cas il conviendrait de créer un Job de nettoyage. JEE propose un API pour faire ce genre de choses : Batch (https://www.jcp.org/en/jsr/detail?id=352).

Dans notre cas, nous voulons seulement enregistrer une opération à executer régulièrement (toute les heures par exemple) et l'API EJB propose un méchanisme simple pour gérer ça (http://docs.oracle.com/javaee/6/api/index.html?javax/ejb/EJB.html)

Il suffit d'écrire une méthode cleanExpiredFiles() dans notre FileServiceBean et de l'annoter en @Schedule pour que le conteneur d'EJB execute automatiquement cette méthode en temps voulu.

```
#!java

@Schedule(minute="*/10", hour="*")
@TransactionAttribute(TransactionAttributeType.REQUIRED)
public void cleanExpiredFiles() {
	LOGGER.log(Level.INFO, "Clean Expired File called");
	Date limit = new Date(System.currentTimeMillis() - 600000);
	List<FileItem> items = em.createNamedQuery("findExpiredFiles", FileItem.class).setParameter("limit", limit,  TemporalType.TIMESTAMP).getResultList();
	LOGGER.log(Level.INFO, items.size() + " files expired found, cleaning...");
	for (FileItem item : items) {
		em.remove(item);
		try {
			store.delete(item.getStream());
		} catch ( BinaryStreamNotFoundException | BinaryStoreServiceException e ) {
			LOGGER.log(Level.WARNING, "unable to delete binary content, may result in orphean file", e);
		}
	}
}
```

L'opération va s'executer toutes les 10 minutes. Dans le cas où cette opération ne s'exécuterait que la nuit, il se pourrait qu'elle trouve des milliers de fichiers à supprimer et donc qu'elle prenne beaucoup de temps à s'exécuter introduisant un dépassement du temps maximum d'une transaction. Dans ce cas, il serait intéressant de créer des Jobs de paquets de fichiers à supprimer afin d'executer la recherche de fichiers périmés la nuit et de planifier des jobs pour réaliser ces suppressions.

* Présentation de Batch API: http://fr.slideshare.net/radcortez/con2818-java-ee-7-batch-processing-in-the-real-world
* Exemples de code sur jee7: https://github.com/javaee-samples/javaee7-samples

Dans notre cas, il faut tout d'abord créer une définition d'un job dans /src/main/resources/META-INF/batch-jobs/purge.xml :

```
#!xml

<?xml version="1.0" encoding="UTF-8"?>
<job id="purgeStaleFiles" xmlns="http://xmlns.jcp.org/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/jobXML_1_0.xsd"
	version="1.0">
	<step id="deleteStaleFiles">
		<chunk>
			<reader ref="staleFileReader" />
			<processor ref="staleFileProcessor" />
			<writer ref="staleFileWriter" />
		</chunk>
	</step>
</job>
```

Il faut ensuite proposer l'implémentation des différents éléments qui constituent ce job :
* soit en utilisant un Batchlet
* soit en utilisant un ItemReader, un ItemProcessor et un ItemWriter

Ici l'ItemReader va faire une requête sur le service d'admin permettant de récupérer le prochain Fichier à supprimer.

```
#!java

@Named(value="staleFileReader")
public class StaleFileReader extends AbstractItemReader {

	private static final Logger LOGGER = Logger.getLogger(StaleFileReader.class.getName());

	@EJB
	private FileServiceAdmin admin;

    public StaleFileReader() {
    	LOGGER.log(Level.INFO, "stale file reader instanciated");
    }

    @Override
    public FileItem readItem() {
        LOGGER.log(Level.INFO, "reading next stale file item");
        try {
			return admin.getNextStaleFile();
		} catch (FileServiceException e) {
			LOGGER.log(Level.INFO, "unable to read next stale file item", e);
		}
        return null;
    }
}
```

Ensuite l'ItemProcessor va se charger de la suppression réelle.

```
#!java

@Named(value="staleFileProcessor")
public class StaleFileProcessor implements ItemProcessor {

	private static final Logger LOGGER = Logger.getLogger(StaleFileProcessor.class.getName());

	@EJB
	private FileService service;

	public StaleFileProcessor() {
    	LOGGER.log(Level.INFO, "stale file processor instanciated");
    }

	@Override
	public String processItem(Object item) {
		LOGGER.log(Level.INFO, "processing file item : " + ((FileItem)item).getId());
		try {
			service.deleteFile(((FileItem)item).getId());
			return ((FileItem)item).getId();
		} catch ( FileServiceException e ) {
			LOGGER.log(Level.INFO, "unable to process file item : " + ((FileItem)item).getId(), e);
			return null;
		}
	}
}
```

Enfin l'ItemWriter est là pour logguer ce qu'il s'est passé.

```
#!java

@Named(value="staleFileWriter")
public class StaleFileWriter extends AbstractItemWriter {

	private static final Logger LOGGER = Logger.getLogger(StaleFileWriter.class.getName());

	public StaleFileWriter() {
    	LOGGER.log(Level.INFO, "stale file writer instanciated");
    }

	@Override
	public void writeItems(List<Object> items) throws Exception {
		for ( Object item : items ) {
			LOGGER.log(Level.INFO, "item deleted: " + item);
		}
	}
}
```

Pour que ceci fonctionne, il faut également ajouter un fichier beans.xml dans src/main/resources/META-INF afin que les NamedBeans (CDI) soient reconnus dans notre application.

```
#!xml

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://xmlns.jcp.org/xml/ns/javaee"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
       http://xmlns.jcp.org/xml/ns/javaee/beans_1_1.xsd"
       bean-discovery-mode="all">
</beans>
```

Dans notre cas, CDI est configuré pour découvrir automatiquement les Beans annotés, mais on aurait pu les déclarer ici un par un.

Pour finir, il faudra bien sur modifier la façon dont les fichiers étaient purgés pour utiliser le traitement par batch au lieu du traitement en direct :

```
#!java

@Schedule(minute="*/2", hour="*")
@TransactionAttribute(TransactionAttributeType.REQUIRED)
public void cleanExpiredFiles() {
	LOGGER.log(Level.INFO, "Clean Expired File called");
	JobOperator jo = BatchRuntime.getJobOperator();
    long jid = jo.start("purge", new Properties());
    LOGGER.log(Level.INFO, "batch job started with id: " + jid);
}
```

### Ecrire une interface d'administration du service

Il s'agit maintenant de disposer d'une interface spéciale qui sera dédiée uniquement aux administrateurs et qui permettrat de voir tous les fichiers déposés mais également de les supprimer. Cette interface ne devrait pas pouvoir être appelée par un utilisateur qui ne serait pas administrateur et devra donc être protégée.

* Documentation sur la sécurité dans JEE (http://docs.oracle.com/cd/E19226-01/820-7627/gijrp/index.html)
* Documentation sur la sécurisation des EJBs dans wildfly (https://docs.jboss.org/author/display/WFLY9/Securing+EJBs)

En premier lieu nous allons définir l'interface d'administration FileServiceAdmin :

```
#!java

public interface FileServiceAdmin {

	public List<FileItem> listAllFiles() throws FileServiceException;

	public FileItem getNextStaleFile() throws FileServiceException;

}
```

Implémentez cette interface pour permettre le listing de tous les fichiers présents dans le service.

Il s'agit maintenant de protéger notre application pour qu'elle vérifie si celui qui appel une méthode de cette interface d'administration est bien autorisé à le faire. Il faut donc définir le Rôle que doit avoir l'appelant afin de restreindre l'accès à cette méthode. C'est grace à l'annotation @RolesAllowed que nous allons pouvoir faire ça.

Dans le Bean d'implémentation nous allons annoter les méthodes correspondantes comme suit :

```
#!java

@Override
@RolesAllowed({"admin", "system"})
@TransactionAttribute(TransactionAttributeType.SUPPORTS)
public FileItem getNextStaleFile() throws FileServiceException {
    (...)
}
```

Afin que notre job puisse continuer de fonctionner, nous allons utiliser une annotation qui permet à un bean d'appeler un autre bean en bénéficiant d'un rôle préétabli :

```
#!java

@Named(value="staleFileReader")
@RunAs("system")
public class StaleFileReader extends AbstractItemReader {
    (...)
}
```

Enfin, il va falloir tester l'appel à une méthode de notre interface Admin. Modifiez le code du test FileServiceMetricsTest afin d'injecter le FileServiceAdmin et utilisez le pour appeler la méthode listAllFiles()

* Que constatez vous ?

Les EJBs ne permettent pas de définir comment sera appliqué les contraintes de Role que nous avons placées. C'est la responsabilité du conteneur de définir comment mettre en place cette sécurité. Ainsi, notre code va devenir dépendant du serveur d'application. Dans Wildfly, il faut définir un domaine de sécurité pour configurer les contraintes à appliquer et notamment les LoginModules à utiliser pour récupérer les informations d'authentification des utilisateurs. Wildfly fournit une annotation spéciale @SecurityDomain qui permet de définir le domaine auquel appartiendra un EJB. Il est également possible de proposer un fichier jboss-ejb.xml qui dénfinira le domaine à appliquer pour les EJB de l'application. Dans ce cas, la dépendance avec les classes Jboss n'est plus nécessaire et le code reste plus portable...

Lorsqu'un domaine de sécurité est utilisé dans une application pour protéger les EJBs, ce domaine doit exister et être configuré dans le serveur wildfly également.

Des exemples d'applications mettant en oeuvre différentes technologies de JEE/Wildfly existent et notamment une sur la sécurité :  https://github.com/wildfly/quickstart/tree/9.x/ejb-security

* Pourriez vous appliquer les principes de securisation de cet exemple dans notre code ?

Pour faire fonctionner l'authentification depuis Arquillian, les choses sont un peu plus compliquées mais une bonne explication existe ici : https://developer.jboss.org/wiki/TestingSecuredEJBsOnWildFly81xWithArquillian

```
#!java
<security-domain name="filestore" cache-type="default">
 <authentication>
    <login-module code="UsersRoles" flag="sufficient">
      <module-option name="usersProperties" value="${jboss.server.config.dir}/users.properties"/>
      <module-option name="rolesProperties" value="${jboss.server.config.dir}/roles.properties"/>
      <module-option name="hashUserPassword" value="false"/>
    </login-module>
    <login-module code="Identity" flag="required">
      <module-option name="principal" value="guest"/>
      <module-option name="roles" value="guest"/>
    </login-module>
  </authentication>
</security-domain>
```
