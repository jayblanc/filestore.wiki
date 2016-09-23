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

Vous pouvez maintenant faire un merge de votre branche master (ou celle dans laquelle vous travaillez) avec la branche qui servira de base aux TP 3 : #DonnéParLeProf)

```
git merge jayblanc/#DonnéParLeProf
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

Ajouter le code permettant de tester cette entité :

Ajoutez un fichier src/test/resources/META-INF/persistence.xml

```xml

<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd"
	version="2.1">
	<persistence-unit name="testPU" transaction-type="RESOURCE_LOCAL">
	    <provider>org.hibernate.ejb.HibernatePersistence</provider>
	    <class>org.filestore.ejb.file.entity.FileItem</class>
	    <exclude-unlisted-classes>true</exclude-unlisted-classes>
	    <properties>
	        <property name="hibernate.connection.url" value="jdbc:derby:memory:unit-testing-jpa"/>
	        <property name="hibernate.connection.driver_class" value="org.apache.derby.jdbc.EmbeddedDriver"/>
	        <property name="hibernate.dialect" value="org.hibernate.dialect.DerbyDialect"/>
	        <property name="hibernate.hbm2ddl.auto" value="create"/>
	        <property name="hibernate.show_sql" value="true"/>
	        <property name="hibernate.connection.username" value=""/>
	        <property name="hibernate.connection.password" value=""/>
	    </properties>
	</persistence-unit>
</persistence>
```

Modifiez ou créez la classe FiteItemTest.java dans le dossier src/test/java/org/miage/file/store

```java

public class FileItemTest {

	private static Logger LOGGER = Logger.getLogger(FileItemTest.class.getName());

    private static EntityManagerFactory emFactory;
    private static EntityManager em;

    @BeforeClass
    public static void setUp() throws Exception {
        try {
        	LOGGER.log(Level.INFO, "Starting memory database for unit tests");
            Class.forName("org.apache.derby.jdbc.EmbeddedDriver");
            DriverManager.getConnection("jdbc:derby:memory:unit-testing-jpa;create=true").close();
        } catch (Exception e) {
        	LOGGER.log(Level.SEVERE, "unable to start database", e);
            fail("Exception during database startup.");
        }
        try {
        	LOGGER.log(Level.INFO, "Building Hibernate EntityManager for unit tests");
            emFactory = Persistence.createEntityManagerFactory("testPU");
            em = emFactory.createEntityManager();
        } catch (Exception ex) {
            ex.printStackTrace();
            fail("Exception during JPA EntityManager instanciation.");
        }
    }

    @AfterClass
    public static void tearDown() throws Exception {
    	LOGGER.log(Level.INFO, "Shuting Hibernate JPA layer.");
        if (em != null) {
            em.close();
        }
        if (emFactory != null) {
            emFactory.close();
        }
        LOGGER.log(Level.INFO, "Stopping memory database.");
        try {
            DriverManager.getConnection("jdbc:derby:memory:unit-testing-jpa;shutdown=true").close();
        } catch (SQLNonTransientConnectionException ex) {
            if (ex.getErrorCode() != 45000) {
                throw ex;
            }
        }
    }

    @Test
    public void testFileItem() {
        try {
            em.getTransaction().begin();

            FileItem file = new FileItem();
            file.setId("myid");
            file.setName("Tagada");
            file.setLength(10);
            file.setMessage("this is a message");
            file.setOwner("miage");
            file.setType("text/plain");
            file.setReceivers(new ArrayList<String> ());

            em.persist(file);
            assertTrue(em.contains(file));

            FileItem file2 = em.find(FileItem.class, "myid");
            assertNotNull(file2);
            assertEquals(file, file2);

            assertEquals("Tagada", file2.getName());
            file2.setName("A new Name");
            List<String> receivers = new ArrayList<String>();
            receivers.add("user1@test.com");
            receivers.add("user2@test.com");
            file2.setReceivers(receivers);
            em.merge(file2);
            FileItem file3 = em.find(FileItem.class, "myid");
            assertEquals("A new Name", file3.getName());

            List<FileItem> items = em.createNamedQuery("listAllFiles", FileItem.class).getResultList();
            assertEquals(1, items.size());

            FileItem file4 = new FileItem();
            file4.setId("myid2");
            file4.setName("Tagada2");
            file4.setLength(20);
            file4.setMessage("this is another message");
            file4.setOwner("miage");
            file4.setType("text/plain");
            List<String> receivers4 = new ArrayList<String>();
            receivers4.add("user2@test.com");
            receivers4.add("user3@test.com");
            file4.setReceivers(receivers4);
            em.persist(file4);

            items = em.createNamedQuery("listAllFiles", FileItem.class).getResultList();
            assertEquals(2, items.size());

            FileItem file5 = em.find(FileItem.class, "myid2");
            assertEquals(2, file5.getReceivers().size());
            for ( String receiver : file5.getReceivers() ) {
            	LOGGER.log(Level.INFO, "receiver: " + receiver);
            }

            em.getTransaction().commit();

        } catch (Exception e) {
            em.getTransaction().rollback();
            LOGGER.log(Level.SEVERE, "error during testing file item", e);
            fail("Exception during testPersistence");
        }
    }
}
```

### Voir le code SQL qui est généré

Trouvez le moyen d'afficher le code SQL que hibernate génère pour créer le schéma de la base de donnée et qu'il utilise pour charger les entités dans la base.

[[http://docs.jboss.org/hibernate/orm/5.0/userGuide/en-US/html_single/]]

### Création de requêtes spécifiques

Afin de pouvoir lister tous les fichiers, ajoutez une requête JPQL (NamedQuery) dans l'entité.

```java

@Entity
@NamedQueries({
	@NamedQuery(name = "listAllFiles", query = "SELECT fi FROM FileItem fi")
})
public class FileItem implements Serializable {
  (...)
}
```

### Gestion d'un cache d'entités

Hibernate permet de gérer un cache d'objet et de requête, où pensez vous qu'il soit nécessaire d'agir pour activer ce cache ?
