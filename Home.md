# Miage Master 2 2015-2016

Le cours est articulé en 4 grandes parties :

## Partie 1 (2 x 3h) : Mis en oeuvre des outils du génie logiciel permettant un gestion de la configuration efficace dans les projets java.

A travers les différents aspects théoriques de la gestion de configuration tels qu'ils sont définis en génie logiciel, il s'agit de montrer aux étudiants des outils concrets permettant de mettre en oeuvre de bout en bout les bonnes pratiques nécessaires à la production d'un logiciel. Les différents points abordés sont donc :

*  les logiciels de gestion de version (VCS) avec la mise en pratique de GIT
*  la centralisation des dépôts GIT pour assurer une bonne collaboration au sein d'une équipe de développement avec la mise en pratique de gitolite et l'utilisation d'une plateforme en ligne comme bitbucket ou github
*  la gestion du cycle de vie du projet logiciel avec un aperçu du développement piloté par les tests (TDD), l'intégration de la documentation, la gestion des dépendances, la gestion des releases et la publication des résultats avec l'étude de de Maven et l'utilisation de JUnit
*  l'automatisation des tâches de compilation et de construction du projet (Intégration Continue) afin de détecter au plus tôt les problèmes introduit dans le cycle de production logiciel avec la mise en oeuvre et l'utilisation de Jenkins
*  la publication des résultats de production (artefact) dans un dépôt maven avec la mise en oeuvre d'un repository Nexus et d'un site web dédié
*  le contrôle de la qualité du code produit et des métriques d'évolution avec l'utilisation d'un outil d'audit de code : SonarQube

Support : [[https://bitbucket.org/jayblanc/filestore/wiki/SCM.pdf]]


## Partie 2 (5 x 3h) : Programmation orientée composants, la plateforme JEE

Après une présentation générale des middleware et de la plateforme Java Enterprise Edition le cours propose de rentrer dans les détails de ce qu'elle englobe notamment en terme de concepts et de librairies standard java. Le cours propose ensuite une définition générique de la notion de composant logiciel et des outils qui servent à l'écriture, le déploiement et l'hébergement de ce type d'élément logiciel. Les différentes thématiques abordées sont :

*  les concepts liés à la persistance des données dans les environnements JEE avec notamment le mapping objet relationnel (ORM) et l'étude des APIs Java associées comme JPA, JDBC, et JTA,
*  la définition d'un composant logiciel (notion de contrat), la gestion de la logique métier associée et les différentes méthodes de test (unitaire et fonctionnels) au travers de l'étude des APIs Java EJB et CDI,
*  les principes de l'exécution asynchrone de tâches dans les middleware et en particulier les middlewares orientés messages (MOM) avec l'étude de l'API Java JMS,
*  les possibilités offertes en termes de présentation et notamment le rôle des Servlets, de JSF et de JavaFX


## Partie 3 (5 x 3h) : Interopérabilité entre composants, les Web Services

Après une étude historique de l'évolution des techniques d'interopérabilité entre composants logiciels, le cours propose de détailler les différentes manières de rendre un composant accessible par d'autres systèmes et notamment à travers l'étude des Web Services mais en particulier :

*  l'étude des architectures SOA, la notion de sérialisation et de payload,
*  les principes des interfaces SOAP, la notion d'IDL et leur mise en oeuvre avec l'API Java JAX-WS
*  le paradigme REST, les bonnes pratiques de modélisation de ce type d'interface et l'utilisation de l'API Java JAX-RS
*  la prise de conscience des problèmes liés aux appels de procédures à distance notamment en terme de transfert d'information volumineuses et de sécurité


## Partie 4 (4 x 3h) : Passage à l'échelle et Disponibilité, une introduction au Cloud Computing

Il s'agit dans cette partie d'aborder les différentes problématiques du Cloud Computing. Après l'étude des caractéristiques d'un cloud et une présentation des différentes offres de service dans le cloud (XaaS) le cours propose :

*  une première approche en tant qu'utilisateur de Iaas et PaaS afin de se familiariser avec l'utilisation de services existants,
*  l'étude des IaaS et des outils permettant de proposer une offre de service similaire à travers l'utilisation d'un hyperviseur et de vagrant,
*  l'étude des PaaS et des outils permettant de proposer une offre de service similaire à travers l'utilisation de Docker et Composer,
*  l'intégration du packaging dans la chaîne de production d'un logiciel Java/JEE.


## TPS

[[TP1]] GIT, Gitolite, Maven

[[TP2]] JUnit, Jenkins, Nexus & Sonar

[[TP3]] Persistence - JPA

[[TP4]] Logique métier (partie 1) - EJB, JTA

[[TP5]] Logique métier (partie 2) - CDI, Intercepteurs

[[TP6]] Traitements asynchrones, MOM - JMS, JavaMail, Concurrent

[[TP7]] Scheduler & Sécurité - EJB, Batch, JAAS

[[TP8]] Interfaces d'accès (partie 1) - RMI, JNDI, Client Container

[[TP9]] Web Services (partie 1, serveur)- HTTP et SOAP

[[TP10]] Web Services (partie 2, client) - SOAP et WSDL

[[TP11]] Web Services (partie 3, concepts avancés) - MTOM, Bonita

[[TP12]] Web Services REST - JAX-RS

[[TP13]] XaaS Hyperviseur - Vagrant

[[TP14]] XaaS Conteneur - Docker

[[TP15]] XaaS - Composer
