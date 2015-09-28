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


### Déléguer l'envoi du mail en utilisant un thread spécial


### Déléguer l'envoi réel du mail en utilisant une Queue de messages ou un Topic ??

(intérêt : autre traitements possibles (anti virus, conversion, ...))
