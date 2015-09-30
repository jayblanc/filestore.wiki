# TP7. Scheduler et Sécurité - Batch, JAAS


### Nettoyer les FileItem périmés

Nous voudrions supprimer les fichiers qui n'ont pas été téléchargés depuis un certain temps afin de ne pas saturer l'espace du serveur inutilement. Pour cela, nous allons écrire une
méthode qui s'execute périodiquement (une sorte de cron) afin de trouver et de supprimer les fichiers périmés.


### Ecrire une interface d'administration du service

Il s'agit maintenant de disposer d'une interface spéciale  dédiée aux administrateurs et permettant de voir tous les fichiers déposés mais également d'en supprimer arbitrairement. Cette
interface ne devrait pas pouvoir être appelé par un utilisateur qui ne serait pas administrateur.
