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

L'opération va s'executer toutes les 10 minutes. Dans le cas où cette opération ne s'exécuterait que la nuit, il se pourrait qu'elle trouve des milliers de fichiers à supprimer et donc qu'elle prenne beaucoup de temps à s'exécuter introduisant un dépassement du temps maximum d'une transaction. Dans ce cas, il serait intéressant de créer des Jobs de paquets de fichier à supprimer afin d'executer la recherche de fichiers périmés la nuit et de planifier des jobs pour réaliser ces suppressions.

* Exemples de code sur jee7 (https://github.com/javaee-samples/javaee7-samples)


### Ecrire une interface d'administration du service

Il s'agit maintenant de disposer d'une interface spéciale qui sera dédiée uniquement aux administrateurs et qui permettrat de voir tous les fichiers déposés mais également de les supprimer. Cette interface ne devrait pas pouvoir être appelée par un utilisateur qui ne serait pas administrateur et devra donc être protégée.

* Documentation sur la sécurité dans JEE (http://docs.oracle.com/cd/E19226-01/820-7627/gijrp/index.html)
* Documentation sur la sécurisation des EJBs dans wildfly (https://docs.jboss.org/author/display/WFLY9/Securing+EJBs)

En premier lieu nous allons définir l'interface d'administration du FileService :
