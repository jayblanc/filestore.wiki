# TP5. Logique métier (partie 2) - CDI, Intercepteurs

### Récupérez le code source

```
git merge jayblanc/bh6cde
```

Attention, ne mergez pas les groupeid de vos artefacts...


### Ne plus exposer le BinaryStore

Nous allons éviter à l'utlisateur de devoir orchestrer lui même le BinaryStore et le FileService. C'est donc le FileServcice qui devra "sous traiter" le stockage du flux binaire au BinaryStore. L'interface du FileService devra donc être modifiée pour prendre un InputStream (ou un Path ou un File) directement en paramètre.

Modifiez le code du FileService pour qu'il implémente cette nouvelle interface :

```
#!java

public interface FileService {

	public String postFile(String owner, List<String> receivers, String message, String name, InputStream stream) throws FileServiceException;

	public FileItem getFile(String id) throws FileServiceException;

	public InputStream getFileContent(String id) throws FileServiceException;

	public void deleteFile(String id) throws FileServiceException;

}
```

* Comment se passe l'appel au binary store depuis le file service ?
* Quelle incidence a cette modification sur les tests ?
* Quelles modifications proposez vous pour que ceux-ci fonctionnent à nouveau ?

Pour pouvoir vraiemnt tester le FileService, nous voulons injecter un mock du binary store lors des tests.

Ajoutez une dépendance à JMock dans le pom.xml :

```
#!xml

<dependency>
		<groupId>org.jmock</groupId>
		<artifactId>jmock-junit4</artifactId>
		<scope>test</scope>
</dependency>
```

Modifiez le FileServiceTest pour injecter un mock du binary store :

```
#!java

public class FileServiceTest {
  (...)
  private static BinaryStoreService store;
  private static Mockery context = new Mockery();

  @BeforeClass
  public static void setUp() throws Exception {
      (...)
      LOGGER.log(Level.INFO, "Building FileService");
      service = new FileServiceBean();
      ((FileServiceBean)service).em = em;

      store = context.mock(BinaryStoreService.class);
      ((FileServiceBean)service).store = store;
  }
```

Regardez la documentation de JMock pour ajouter les 'expectations' désirées pour votre test et vérifier qu'elles ont bien eu lieu (http://www.jmock.org/cookbook.html).

* Pourquoi les fichiers ne sont-ils pas stockés dans le repertoire du BinaryStore ?

```
#!java

context.checking(new Expectations() {{
     oneOf (store).put(with(any(InputStream.class)));
     oneOf (store).delete(with(any(String.class)));
}});
```


### Générer des métriques d'utilisation du service

Nous allons définir une interface permettant de proposer les métriques du service à publier. Il faudra également un moyen de collecter et de conserver ces métriques.

L'interface de gestion de métriques pourrait reseembler à ça :

```
#!java

public interface FileServiceMetrics {

	public int getTotalUploads() throws FileServiceException;

	public int getTotalDownloads() throws FileServiceException;

  public int getUptime() throws FileServiceException;

}
```

Ecrivez maintenant une classe qui implémente cette interface et qui intercepte les appels aux méthodes postFile() et getFileContent() du FileService pour incrémenter des compteurs. Les intercepteurs pouvant être placés sur des SessionBean, déclarez votre classe comme tel.

* Comment est-il possible de tester l'intercepteur ?

Pour utiliser Arquillian, il y a plusieurs dépendances à utiliser ; nous allons modifier le pom parent de notre projet pour inclure des nouvelles configurations de dependances :

```
#!xml

<project>
  <properties>
    (...)
    <version.shrinkwrap>1.2.2</version.shrinkwrap>
		<version.shrinkwrap-resolver>2.1.1</version.shrinkwrap-resolver>
		<version.arquillian>1.1.9.Final</version.arquillian>
		<version.wildfly-arquillian>8.2.1.Final</version.wildfly-arquillian>
  </properties>
  <dependencyManagement>
 	  <dependencies>
      (...)
      <dependency>
			  <groupId>org.jboss.shrinkwrap</groupId>
			  <artifactId>shrinkwrap-bom</artifactId>
			  <version>${version.shrinkwrap}</version>
			  <type>pom</type>
			  <scope>import</scope>
      </dependency>
      <dependency>
        <groupId>org.jboss.shrinkwrap.resolver</groupId>
        <artifactId>shrinkwrap-resolver-bom</artifactId>
        <version>${version.shrinkwrap-resolver}</version>
        <scope>import</scope>
        <type>pom</type>
      </dependency>
      <dependency>
        <groupId>org.jboss.arquillian</groupId>
        <artifactId>arquillian-bom</artifactId>
        <version>${version.arquillian}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <dependency>
        <groupId>org.wildfly</groupId>
        <artifactId>wildfly-arquillian-container-managed</artifactId>
        <version>${version.wildfly-arquillian}</version>
      </dependency>
    </dependencies>
  </dependencyManagement>
  (...)
</project>
```

Comme vous pouvez le constater, nous importons des artefacts de type pom avec un scope de type import. Ceci permet d'importer un lot d'autres dépendances qui vont avec cet artefact. Le nom de l'artefact porte d'ailleurs un suffix -bom qui (par convention d'usage uniquement) renseigne sur le fait qu'il s'agit d'un 'Bill Of Material' permettant de fixer tout un lot de versions de dépendances cohérentes.

Il faut ensuite déclarer des dépendances dans notre module ejb également ; ici les versions des artefacts sont ignorée puisqu'elles sont définies dans les BOM importés dans le parent :

```
#!xml

<dependency>
	<groupId>org.jboss.arquillian.junit</groupId>
  <artifactId>arquillian-junit-container</artifactId>
	<scope>test</scope>
</dependency>
<dependency>
	<groupId>org.wildfly</groupId>
	<artifactId>wildfly-arquillian-container-managed</artifactId>
	<scope>test</scope>
</dependency>
<dependency>
	<groupId>org.jboss.shrinkwrap.resolver</groupId>
	<artifactId>shrinkwrap-resolver-depchain</artifactId>
	<type>pom</type>
	<scope>test</scope>
</dependency>
```

Enfin il est alors possible d'écrire un test qui va utiliser Arquillian :

Il s'agit d'abord de créer une archive des classes à déployer (un ear donc) programmatiquement. Puis cet archive sera déployée dans le serveur d'application par arquillian. Enfin les tests seront executés.

```
#!java

@RunWith(Arquillian.class)
public class FileServiceMetricsTest {

	private static final Logger LOGGER = Logger.getLogger(FileServiceMetricsTest.class.getName());

	@EJB
	private FileService service;
	@EJB
	private FileServiceMetrics metrics;
	@ArquillianResource
	InitialContext initialContext;

	@Deployment
	public static EnterpriseArchive createDeployment() {
		JavaArchive jar = ShrinkWrap.create(JavaArchive.class, "filestore-ejb.jar");
		jar.addPackage("org.filestore.ejb.config");
		jar.addPackage("org.filestore.ejb.file");
		jar.addPackage("org.filestore.ejb.file.entity");
		jar.addPackage("org.filestore.ejb.file.metrics");
		jar.addPackage("org.filestore.ejb.store");
		jar.addAsManifestResource("test-persistence.xml", "persistence.xml");
		LOGGER.log(Level.INFO, "Created JAR for test : " + jar.toString(true));

		EnterpriseArchive ear = ShrinkWrap.create(EnterpriseArchive.class, "filestore-ear.ear");
		ear.addAsModule(jar);
		LOGGER.log(Level.INFO, "Created EAR for test : " + ear.toString(true));

		return ear;
	}

	@Test
	public void testUploadFiles() throws FileServiceException, IOException {

		int uploadsBefore = metrics.getTotalUploads();
		int downloadsBefore = metrics.getTotalDownloads();

		List<String> receivers = new ArrayList<String> ();
		receivers.add("sheldon@tbbt.org");
		ByteArrayInputStream stream = new ByteArrayInputStream("BAZINGA !!".getBytes());
		String key = service.postFile("jayblanc@gmail.com", receivers, "This is a message for you", "file.txt", stream);
		assertNotNull(key);

		int nbdownloads = 3;
		for (int i=0; i<nbdownloads; i++) {
			InputStream is = service.getFileContent(key);
			is.close();
		}

		int uploadsAfter = metrics.getTotalUploads();
		int downloadAfter = metrics.getTotalDownloads();
		assertEquals(uploadsAfter, uploadsBefore + 1);
		assertEquals(downloadAfter, downloadsBefore + nbdownloads);

	}
}
```

* Quel problème constatez vous quand vous essayez de lancer le test ? Quelle solution proposez vous ?

