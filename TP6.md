# TP6. Traitements asynchrones, MOM - JavaMail, Concurrent, JMS

(Branche à récupérer dans les sources : 9ui7yt)

Ce TP à pour objectif de vous montrer comme faire des traitements asynchrones, c'est à dire des traitements qui se feront dans un autre processus (Thread) que celui ayant servi à faire l'appel à l'EJB. Pour cela, plusieurs possibilités existent :

* Créer un processus à la main, demander un Thread au serveur pour exxecuter ce processus,
* Poster un message dans une queue de messages qui est écoutée par un (ou plusieurs) autre processus. C'est cet autre processus qui effectuera le traitement,
* Rendre la méthode de l'EJB asynchrone en renvoyant un objet Futur.

Dans tous les cas un des objectifs est le même : redonner la main au processus appelant avant que le traitement ne soit terminé.

Documentation de Wildfly : https://docs.jboss.org/author/display/WFLY9/Admin+Guide#AdminGuide-DetailedConfiguration

### Gérer l'envoi des emails de notification

En premier lieu nous allons coder l'envoi des messages de notification (email) au propriétaire et aux destinataires de l'opération de manière synchrone, donc dans la méthode putFile() du FileService directement. Le serveur d'application dispose déjà d'une source d'envoie de mail (smtp) configurée par défaut qui utilise le localhost pour envoyer les messages sortant.

Vous pouvez également configurer gmail comme serveur sortant :

```
#!xml

<mail-session name="java:jboss/mail/gmail" debug="true" jndi-name="java:jboss/mail/gmail">
    <smtp-server outbound-socket-binding-ref="mail-smtp" ssl="true" username="user@gmail.com" password="pass"/>
</mail-session>
(...)
<outbound-socket-binding name="mail-smtp">
    <remote-destination host="smtp.gmail.com" port="465"/>
</outbound-socket-binding>
```


Trouvez le nom JNDI sur lequel est attachée cette source et injectez là dans votre FileServiceBean :

```
#!java

@Resource(name = " change me !! ")  
private Session session;
```

Il faut ensuite ajouter le code qui permet d'envoyer un mail au propriétaire pour l'informer que son fichier est bien déposé et aux destinataires pour leur dire que quelqu'un à déposé un fichier pour eux.

```
#!java

private void notifyOwner(String owner, String id) throws MessagingException, UnsupportedEncodingException {
    javax.mail.Message msg = new MimeMessage(session);  
		msg.setSubject("Your file has been received");  
		msg.setRecipient(RecipientType.TO,new InternetAddress(owner));  
		msg.setFrom(new InternetAddress("admin@filexchange.org","FileXChange"));  
		msg.setContent("Hi, this mail confirm the upload of your file. The file will be accessible at url : "
				+ FileStoreConfig.getDownloadBaseUrl() + id, "text/html");
		Transport.send(msg);  
}

private void notifyReceiver(String receiver, String id, String message) throws MessagingException, UnsupportedEncodingException {
		javax.mail.Message msg = new MimeMessage(session);  
		msg.setSubject("Notification");
		msg.setRecipient(RecipientType.TO,new InternetAddress(receiver));
		msg.setFrom(new InternetAddress("admin@filexchange.org","FileXChange"));  
		msg.setContent("Hi, a file has been uploaded for you and is accessible at url : <br/><br/>"
				+ FileStoreConfig.getDownloadBaseUrl() + id + "<br/><br/>"
				+ "The sender lets you a message :<br/><br/>" + message, "text/html");
		Transport.send(msg);  
}
```

Dans l'idéal il faudrait utiliser un system de template (veolcity par exemple) pour le formatage du mail. Ceci aurait de multiples avantages :

* externaliser le texte du mail hors du code source,
* autoriser plusieurs langues (internationalisation),
* autoriser plusieurs format (texte brut, html)

Modifiez donc la méthode postFile() pour inclure l'appel à ces deux méthodes. L'envoi d'un mail peut être long (si le serveur SMTP ne répond pas bien par exemple)...

* Comment pourriez vous simuler un traitement long ?
* Depuis votre test pouvez vous vous rendre compte de ce délai ?

### Déléguer l'envoi du mail en utilisant une méthode asynchrone

Afin d'éviter que le délai induit par l'envoi des emails ne pénalise l'execution de la méthode postFile() nous souhaitons rendre asynchrone l'execution de cette méthode, c'est à dire qu'elle ne sera plus bloquante et donc que le serveur va rendre la main directement. Il suffit pour celà de l'annoter avec une annotation : @Asynchronous.

Modifiez le code de postFile pour utiliser cette annotation.

```
#!java

@Override
@Asynchronous
@TransactionAttribute(TransactionAttributeType.REQUIRED)
public String postFile(String owner, List<String> receivers, String message, String name, InputStream stream) throws FileServiceException {
    (...)
}
```

* Que constatez vous au niveau du déploiement ? Que faut-il faire pour remédier à ça ?


### Déléguer l'envoi du mail en utilisant un thread spécial

Pour éviter de rendre asynchrone toute la méthode du bean, nous voudrions juste rendre asynchrone l'envoie des emails.
L'API Concurrent (partie JEE) permet de demander au conteneur une référence à un service d'execution dont le pool de thread est géré par le conteneur.

Ajoutez à votre FileServiceBean une référence permettant d'injecter ce ManagedExecutorService

```
#!java

@Resource(name = "DefaultManagedExecutorService")
private ManagedExecutorService executor;
```

Modifiez ensuite vos méthodes de notification pour en faire des Objets Runnable

```
#!java

class OwnerNotifier implements Runnable {

		private String owner;
		private String id;

		public OwnerNotifier(String owner, String id) {
			this.owner = owner;
			this.id = id;
		}

		@Override
		public void run() {
			try {
				Message msg = new MimeMessage(session);  
				msg.setSubject("Your file has been received");  
				msg.setRecipient(RecipientType.TO,new InternetAddress(owner));  
				msg.setFrom(new InternetAddress("admin@filexchange.org","FileXChange"));  
				msg.setContent("Hi, this mail confirm the upload of your file. The file will be accessible at url : "
						+ FileStoreConfig.getDownloadBaseUrl() + id, "text/html");
				Transport.send(msg);
			} catch ( Exception e ) {
				LOGGER.log(Level.SEVERE, "unable to notify owner", e);
			}
		}
}
```

Enfin, modifiez le code de la méthode qui poste un fichier pour soumettre des tâches au service d'execution :

```
#!java

executor.submit(new OwnerNotifier(owner, id));
for ( String receiver : receivers ) {
   executor.submit(new ReceiverNotifier(receiver, id, message));
}
```

Testez votre code en utilisant Arquillian et en ajoutant dans le code de l'envoi du mail une temporisation de 5 secondes afin de constater que l'envoi des emails est bien exécuté dans un autre thread.

* Quelle précaution faut-il prendre pour que votre email soit bien envoyé ?

### Déléguer l'envoi réel du mail en utilisant une Queue de messages ou un Topic ??

Il s'agit maintenant de ne plus gérer la logique liée à l'envoie de mail dans le Bean du FileService. En effet, le FileService va se contenter de notifier qu'un fichier a été déposé en postant un message dans une queue de message spécifique. Cette technique offre de nombreux avantages :

* Elle permet à une multitude d'écouteurs de réaliser un traitement particulier lorsqu'un message est reçu (anti virus, conversion, etc...),
* Le service de gestion des fichiers n'est plus couplé à la logique d'envoie de mail,
* Les écouteurs peuvent être écrit dans d'autres languages.

Le message doit donc contenir toutes les informations nécessaires aux traitements éventuels. On appel ça le <payload>.

Les Queues de messages (ou les Topics) sont des ressources qui sont également fournies par le conteneur.

Trouvez le moyen de créer un nouveau Topic dans le conteneur (standalone-full.xml). Ce topic portera le nom de Notification.

```
#!xml

<jms-destinations>
   (...)
   <jms-topic name="Notification">
      <entry name="jms/topic/Notification"/>
      <entry name="java:jboss/exported/jms/topic/Notification"/>
   </jms-topic>
</jms-destinations>
```

Une fois créé, injectez ce Topic dans votre FileServiceBean afin de permettre de poster des messages dans celui ci.

```
#!java

@Resource(mappedName = "java:jboss/exported/jms/topic/Notification")
private Topic notificationTopic;
@Inject
private JMSContext jmsctx;
```

Il s'agit maintenant d'écrire le code qui permettra de poster un message générique dans ce topic

```
#!java

@TransactionAttribute(TransactionAttributeType.REQUIRED)
private void notify(String owner, List<String> receivers, String id, String message) throws FileServiceException {
	try {
			javax.jms.Message msg = jmsctx.createMessage();
			msg.setStringProperty("owner", owner);
      StringBuilder receiversBuilder =  new StringBuilder();
			for ( String receiver : receivers ) {
				receiversBuilder.append(receiver).append(",");
			}
			receiversBuilder.deleteCharAt(receiversBuilder.lastIndexOf(","));
			msg.setStringProperty("receivers", receiversBuilder.toString());
			msg.setStringProperty("id", id);
			msg.setStringProperty("message", message);
			jmsctx.createProducer().send(notificationTopic, msg);

	} catch (Exception e) {
			LOGGER.log(Level.WARNING, "unable to notify", e);
			throw new FileServiceException("unable to notify", e);
	}
}
```

Maintenant que les messages sont postés, il va falloir écrire un écouteur pour ce topic, il sera chargé d'envoyer les emails lorsqu'il reçoit un message, on utilise pour cela un MessageDrivenBean.

```
#!java

@MessageDriven(name = "FileServiceMailListenerMDB", activationConfig = { @ActivationConfigProperty(propertyName = "destinationType", propertyValue = "javax.jms.Topic"),
		@ActivationConfigProperty(propertyName = "destination", propertyValue = "jms/topic/Notification"),
		@ActivationConfigProperty(propertyName = "acknowledgeMode", propertyValue = "Auto-acknowledge") })
public class FileServiceListenerBean implements MessageListener {

	private static final Logger LOGGER = Logger.getLogger(FileServiceMailListener.class.getName());

	@Resource(name = "java:jboss/mail/Default")  
	private Session session;

	@Override
 	public void onMessage(javax.jms.Message msg) {
     try {
			LOGGER.log(Level.INFO, "Message received, sending mails");
			String owner = msg.getStringProperty("owner");
			String id = msg.getStringProperty("id");
			String message = msg.getStringProperty("message");
			String receivers = msg.getStringProperty("receivers");
			this.notifyOwner(owner, id);
			for ( String receiver : receivers.split(",") ) {
				this.notifyReceiver(receiver, id, message);
			}
		} catch (Exception e) {
			LOGGER.log(Level.WARNING, "unable to send mail", e);
		}
	}

	private void notifyOwner(String owner, String id) {
		try {
			Message msg = new MimeMessage(session);  
			msg.setSubject("Your file has been received");  
			msg.setRecipient(RecipientType.TO,new InternetAddress(owner));  
			msg.setFrom(new InternetAddress("admin@filexchange.org","FileXChange"));  
			msg.setContent("Hi, this mail confirm the upload of your file. The file will be accessible at url : "
					+ FileStoreConfig.getDownloadBaseUrl() + id, "text/html");
			Thread.sleep(5000);
			Transport.send(msg);
		} catch ( Exception e ) {
			LOGGER.log(Level.SEVERE, "unable to notify owner", e);
		}
	}

	private void notifyReceiver(String receiver, String id, String message) {
		try {
			Message msg = new MimeMessage(session);  
			msg.setSubject("Notification");
			msg.setRecipient(RecipientType.TO,new InternetAddress(receiver));
			msg.setFrom(new InternetAddress("admin@filexchange.org","FileXChange"));  
			msg.setContent("Hi, a file has been uploaded for you and is accessible at url : <br/><br/>"
					+ FileStoreConfig.getDownloadBaseUrl() + id + "<br/><br/>"
					+ "The sender lets you a message :<br/><br/>" + message, "text/html");
			Thread.sleep(5000);
			Transport.send(msg);  
		} catch ( Exception e ) {
			LOGGER.log(Level.SEVERE, "unable to notify owner", e);
		}
	}
}
```

N'oubliez pas de déplacer le code d'envoi du mail dans le MessageDrivenBean et testez vos modifications avec JUnit.

* Quel est le problème rencontré avec Arquillian ? Comment contourner ce problème ?

Afin de dire à arquillian quel fichier de configuration utiliser pour Wildfly, créez un fichier arquillian.xml dans src/test/resources :

```
#!xml

<arquillian xmlns="http://jboss.org/schema/arquillian"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://jboss.org/schema/arquillian
        http://jboss.org/schema/arquillian/arquillian_1_0.xsd">
    <defaultProtocol type="Servlet 3.0" />
    <container qualifier="wildfly-managed" default="true">
        <configuration>
            <property name="jbossHome">/opt/wildfly-9.0.1.Final</property>
            <property name="serverConfig">standalone-full.xml</property>
        </configuration>
    </container>
</arquillian>
```
