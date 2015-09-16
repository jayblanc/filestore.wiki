# TP1. GIT, Gitolite, Maven

#### Créez un dossier fileXchange et initialisez un dépôt local git

```
$ git init
```

#### Vérifiez le contenu du dossier .git qui a été créé 

- le dossier objects contiendra tous les objets git du repository, c'est la base de donnée.
- un fichier de config a été créé

```
$ find .git/objects
```

#### Créez un fichier pom.xml basique

```
#!xml

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
 
  <groupId>fr.miage.jayblanc</groupId>
  <artifactId>filestore</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>pom</packaging>
 
</project>
```

#### Ajoutez ce fichier au suivi de version, vérifiez le contenu de la base git et affichez le contenu d'un objet de la base

```
$ git add pom.xml
$ find .git/objects
$ git cat-file -p {sha1}
```

#### Commitez ce premier fichier avec un message de 'first commit', vérifiez de nouveau l'état de la base et des références

```
$ git commit -am "first commit"
$ find .git/objects
$ git cat-file -p {sha1}
```

#### Affichez le logs des commits

```
$ git log
```

#### essayer de voir ce que donne la construction du projet avec maven 

```
$ mvn package
```

## ajoutez des informations sur votre projet dans le pom : 

```
#!xml

<project>
  (...)
  <name>The FileStore Application</name>
  
  <organization>
    <name>Miage Nancy</name>
    <url>http://www.miage-nancy.fr</url>
  </organization>

  <developers>
    <developer>
      <id>jayblanc</id>
      <name>Jerome Blanchard</name>
      <email>jayblanc@gmail.com</email>
      <url>http://wiki.jayblanc.fr</url>
      <organization>ATILF - CNRS</organization>
      <organizationUrl>http://www.atilf.fr</organizationUrl>
      <roles>
        <role>architect</role>
        <role>developer</role>
      </roles>
      <timezone>Europe/Paris</timezone>
    </developer>
  </developers>
</project>
```

#### vérifiez le status git et commitez les modifications

```
$ git status
$ git commit -am "add pom informations"
```

#### créez un dépôt en ligne (sur bitbucket par exemple) et ajoutez ce dépôt comme origin de votre dépôt local

```
$ git remote add origin git@bitbucket.org:jayblanc/filestore
```

#### déposez votre clé ssh publique sur le serveur afin de pouvoir y accéder 

```
$ cat ~/.ssh/id_rsa.pub 
```

#### poussez vos modifications locale dans la branche master sur ce serveur

```
$ git push origin master
```

#### créez une branche pour ajouter la documentation web

```
$ git branch web
$ git checkout web
```

#### créez un site web maven 

```
$ mkdir src/site
```

#### créez le fichier de base du site (site.xml)

```
#!xml

<?xml version="1.0" encoding="ISO-8859-1"?>
<project name="Maven" xmlns="http://maven.apache.org/DECORATION/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/DECORATION/1.0.0 http://maven.apache.org/xsd/decoration-1.0.0.xsd">
  <bannerLeft>
    <name>Miage FileStore project</name>
    <src>http://maven.apache.org/images/apache-maven-project.png</src>
    <href>http://maven.apache.org/</href>
  </bannerLeft>
  <bannerRight>
    <src>http://maven.apache.org/images/maven-small.gif</src>
  </bannerRight>

  <body>
    <links>
      <item name="Apache" href="http://www.apache.org/" />
      <item name="Maven 1.0" href="http://maven.apache.org/"/>
      <item name="Maven 2" href="http://maven.apache.org/maven2/"/>
    </links>

    <menu name="Maven 2.0">
      <item name="APT Format" href="format.html"/>
      <item name="FAQ" href="faq.html"/>
      <item name="Xdoc Example" href="xdoc.html"/>
    </menu>
  </body>
</project>
```


