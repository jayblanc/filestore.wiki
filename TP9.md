# TP9. Web Services (partie 1, serveur)- HTTP et SOAP

Dans ce TP, l'objectif est de manipuler le protocole HTTP et surtout les aspects sécurité dans HTTP pour ensuite développer une interface SOAP sur notre FileService.

#### Le Serveur HTTP d'Apache

Installer Apache à l'aide la commande sudo apt-get install apache2
La configuration d'apache sur ubuntu se fait dans /etc/apache2
Une bonne documentation en ligne pour ubuntu : http://doc.ubuntu-fr.org/apache2
La documentation d'apache : http://httpd.apache.org/docs/
Vérifier son installation en visitant la page local : http://localhost/

* Sur quel port tourne votre serveur apache ?
* Est-il possible de changer ça ?

Modifier la page d'accueil par défaut pour inclure la date et l'heure de manière statique.

#### Utilisation de curl et de siege

```
sudo apt-get install curl siege
```

Utiliser curl et siege pour effectuer une requête http sur votre serveur local apache ainsi que sur votre serveur d'application wildfly.

* Quelle différences pouvez vous observer ?

Utiliser curl pour forcer une requête utilisant le protocole HTTP version 1.0. (Un manuel des commandes linux est disponible en appelant man curl, man siege, etc...)

#### Utilisation de tcpdump/wireshark.

```
sudo apt-get install wireshark
```

Utiliser wireshark pour effectuer une capture des échanges lors d'une navigation sur votre page locale.

* Sur quelle interface faut-il écouter le trafic ?
* Quelles sont les options à utiliser pour voir le contenu des paquet en hexa et en ASCII ?
* Quel est le type de réponse que le serveur renvoie à firefox ? Pourquoi ?
* Comment faire pour avoir un code de retour standard (200) ?

#### Ecriture d'un script CGI

Configurer apache pour l'exécution de script CGI. Par défaut il n'y a rien à configurer, il faut simplement trouver où placer son script CGI pour qu'il soit exécuté par le serveur.
Placer le script CGI du cours dans un fichier script1.cgi et consulter la page http://localhost/cgi-bin/script1.cgi

```
#!bash

#!/bin/bash
echo "Content-type: text/html"
echo ""
echo "<html>
   <head>
      	<title>Bash CGI test</title>
   </head>
   <body>
          Hello World!
   </body>
</html>"
```

Modifiez le code du script cgi pour afficher l'heure système.

#### Configurer Apache pour utiliser l'authentification HTTP

Créer un dossier /private dans votre répertoire www
Créer un fichier .htaccess

```
AuthType Basic
AuthName " Accès Restreint
AuthUserFile /var/www/private/users
Require valid-user
```

Créer le fichier contenant les users

```
sudo htpasswd -c users <username>
```

Modifier la configuration du site par défaut pour autoriser la modification de la configuration dans des fichiers .htaccess

```
AllowOverride None → AllowOverride All
```

Recharger Apache

```
sudo apache2ctl restart
```

Avec firefox accéder à l'URL http://localhost/private et capturer les requêtes avec wireshark ou firebug.

* Quel est le nom de l'entête qui contient votre login/password  ? Est-il en clair ou non ?

Essayer de décoder le contenu de cet entête en utilisant le décodeur du site http://www.motobit.com/util/base64-decoder-encoder.asp

#### Configurer Apache pour utiliser SSL (HTTPS)

La documentation à consulter : http://doc.ubuntu-fr.org/tutoriel/securiser_apache2_avec_ssl
Accéder à l'url https://localhost et avec wireshark et firebug capturez les trames d'un accès à https://localhost/private

* Est-il possible de voir les données d'authentification ? Quelle est la différence entre firebug et wireshark ?

#### Ecriture d'une page JSP dans notre application FileStore

Dans le module web de notre projet, ajoutez un fichier index.jsp dans le dossier src/main/webapp puis insérer le contenu suivant dans ce fichier :

<% out.print(new java.util.Date()) ; %>

Déployez votre application.

* Sur quelle URL devez vous consulter la page que vous venez d'écrire ? Expliquer les différents éléments qui constitue l'URL et à quoi ils correspondent dans votre cas.
