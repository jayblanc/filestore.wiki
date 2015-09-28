# TP6. Traitements asynchrones, MOM - JavaMail, Concurrent, JMS

Ce TP à pour objectif de vous montrer comme faire des traitements asynchrones, c'est à dire des traitements qui se feront dans un autre processus (Thread) que celui ayant servi à faire l'appel à l'EJB. Pour cela, plusieurs possibilités existent :

* Créer un processus à la main, demander un Thread au serveur pour exxecuter ce processus,
* Poster un message dans une queue de messages qui est écoutée par un (ou plusieurs) autre processus. C'est cet autre processus qui effectuera le traitement,
* Rendre la méthode de l'EJB asynchrone en renvoyant un objet Futur.

Dans tous les cas un des objectifs est le même : redonner la main au processus appelant avant que le traitement ne soit terminé.

### Gérer l'envoi des emails de notification

En premier lieu nous allons coder l'envoi des messages de notification (email) au propriétaire et aux destinataires de l'opération de manière synchrone, donc dans la méthode putFile() du FileService directement. Le serveur d'application dispose déjà d'une source d'envoie de mail (smtp) configurée par défaut.

Trouvez le nom JNDI sur lequel est attaché cette source et injectez là dans votre FileServiceBean :

```
#! java

@Resource(name = " change me !! ")  
private Session session;
```

Il faut ensuite ajouter le code qui permet d'envoyer un mail au propriétaire pour l'informer que son fichier est bien déposé et aux destinataires pour leur dire que quelqu'un à déposé un fichier pour eux.

```
#! java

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

### Déléguer l'envoi du mail en utilisant un thread spécial

L'API Concurrent (partie JEE) permet de demander au conteneur une référence à un service d'execution dont le pool de thread est géré par le conteneur.

Ajoutez à votre FileServiceBean une référence permettant d'injecter ce ManagedExecutorService

```
#! java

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
#! java

executor.submit(new OwnerNotifier(owner, id));
for ( String receiver : receivers ) {
   executor.submit(new ReceiverNotifier(receiver, id, message));
}
```

### Déléguer l'envoi réel du mail en utilisant une Queue de messages ou un Topic ??

Il s'agit maintenant de ne plus gérer la logique liée à la notification dans le Bean du FileService. En effet, le FileService va se contenter de notifier qu'un fichier a été déposé en postant un message dans une queue de message spécifique. Cette technique offre de nombreux avantages :

* Elle permet à une multitude d'écouteurs de réaliser un traitement particulier lorsqu'un message est reçu (anti virus, conversion, etc...),
* Le service de gestion des fichiers n'est plus couplé à la logique d'envoie de mail,
* Les écouteurs peuvent être écrit dans d'autres languages.

Le message doit donc contenir toutes les informations nécessaires aux traitements éventuels. Il s'agit d'un <payload>.

Les Queues de messages (ou les Topics) sont des ressources qui sont également fournies par le conteneur.

Trouvez le moyen de créer un nouveau Topic dans le conteneur (standalone-full.xml). Ce topic portera le nom de filestoreTopic. Une fois créé, injectez ce Topic dans votre FileServiceBean afin de permettre de poster des messages dans celui ci.

```
#! xml


```

```
#! java


```
