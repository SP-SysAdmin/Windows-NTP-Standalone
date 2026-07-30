# Windows NTP Standalone

But de la commande
------------------

Ce dépôt contient des scripts (PowerShell et batch) pour configurer le service Windows Time (`w32time`) en mode manuel et forcer la synchronisation avec des serveurs NTP/contrôleurs de domaine. L'objectif principal est de définir une liste de pairs NTP, forcer la mise à jour de la configuration et vérifier l'état de la synchronisation.

Usage
-----

Exemple de commande utilisée par `ntp.ps1` :

```
w32tm /config /manualpeerlist:"domaincontroller1.domain.tld,0x8 domaincontroller2.domain.tld,0x8" /syncfromflags:manual /update
```

Remarques
--------

- Exécuter les commandes en tant qu'administrateur.
- Après modification de la configuration, redémarrer le service `w32time` puis relancer une synchronisation.

Bloc de validation
------------------

Exécuter ces commandes pour valider le bon fonctionnement (dans l'ordre) :

```
net stop w32time
net start w32time

w32tm /resync

w32tm /query /configuration

w32tm /query /source

w32tm /query /status

w32tm /query /peers
```

Fichiers utiles
---------------

- `ntp.ps1` : script PowerShell pour appliquer la configuration.

Support
-------

Ouvrez une issue si vous souhaitez ajouter d'autres serveurs NTP ou améliorer les validations.