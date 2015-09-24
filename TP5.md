# TP5. Logique métier (partie 2) - CDI, Intercepteurs

### Récupérez le code source

```
git merge jayblanc/bh6cde
```

Attention, ne mergez pas les groupeid de vos artefacts...


### Ne plus exposer le BinaryStore

Nous allons éviter à l'utlisateur de devoir orchestrer lui même le BinaryStore et le FileService en appelant le BinaryStore directement depuis le FileService. L'interface du FileService devra donc être
modifiée pour permettre de prendre un InputStream (ou un Path ou un File) directement en paramètre. C'est le FileServiceBean qui devra appeler le BinaryStore directement.

Modifiez le code du FileService pour qu'il implémente cette interface :

```
#java


```

* Quelle incidence a cette modification sur les tests ?
* Quelle modification proposez vous pour que ceux-ci fonctionnent à nouveau ?


### Générer des statistiques d'utilisation du service

Nous allons définir une interface permettant de définir les différentes statistiques que nous souhaitons publier dans notre service, il faudra également un moyen de collecter ses statistiques et
un endroit ou les stocker.

L'interface de gestion de statistiques pourrait reseembler à ça :

```
#! java


```
