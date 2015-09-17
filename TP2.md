# TP2. JUnit, Jenkins, Nexus & Sonar

### Récupérez les sources initiales du tp2

```
$ wget https://bitbucket.org/jayblanc/filestore/get/tp2.start.tar.gz
```

* Importez ce projet dans eclipse comme un projet maven existant
* Que remarquez vous au niveau du pom ?
* Lancez un test Junit dans eclipe

### Ecrivez le code qui permet aux tests de passer

* Le but n'est pas d'écrire le meilleur code de la terre mais uniquement de faire passer le test
* On améliore le code après.

### Utilisez Jenkins pour compiler et tester votre projet automatiquement

* Sur la plateforme OpenShift, il est possible de créer un serveur jenkins qui sera accessbile en ligne.
* Après vous être créé un compte, instanciez un serveur jenkins et connectez vous dessus.
* configurez un nouveau projet pour qu'il se connecte à votre dépôt git et puisse executer des tâches maven en cas de nouveau commit.

### Déployez un dépôt d'artefact maven Nexus et SonarQube sur Openshift également

* Un très bon guide [[https://github.com/shekhargulati/nexus]] vous permettra de déployer également un serveur Nexus
* Suivez également ce guide pour déployer [[https://github.com/worldline/openshift-sonarqube]] SonarQube	
