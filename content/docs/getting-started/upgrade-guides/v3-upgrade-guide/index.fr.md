+++
title = "Guide de mise à niveau vers la v3"
description = "Changements pour les utilisateurs et le support introduits par Open mSupply v3 et la sync v7"
date = 2026-06-29
updated = 2026-06-29
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Changements introduits par Open mSupply v3 et la sync v7."
toc = true
top = false
+++

Ce guide présente ce qui change lorsque vous installez Open mSupply v3 ou passez à cette version, qui introduit une nouvelle méthode de synchronisation appelée sync v7. Avec la sync v7, les sites distants se synchronisent uniquement avec le serveur central Open mSupply, qui se synchronise à son tour avec le serveur central mSupply legacy pour leur compte.

## Initialisation du serveur central

La mise en place d'un nouveau serveur central Open mSupply se fait à peu près comme dans les versions précédentes. Le seul ajout est que vous devez définir `override_is_central_server` à `true` sous `server` dans le fichier de paramètres yaml. Au démarrage du serveur, vous verrez deux onglets, comme le montre la capture d'écran ci-dessous. Choisissez `Synchronisation legacy`, saisissez les informations comme d'habitude et cliquez sur `Initialiser`. Cela récupère tous les enregistrements du site que vous initialisez.

![onglets de l'initialisation du serveur central](images/central-init-form.png)

Une fois que vous avez cliqué sur `Initialiser`, les enregistrements commencent à se synchroniser. Vous pouvez suivre la progression grâce aux étapes affichées ci-dessous.

![initialisation du serveur central en cours](images/central-init-tabs.png)

Une fois l'initialisation terminée, vous pouvez vous connecter et commencer à utiliser l'application. Cependant, avant de pouvoir mettre en place de nouveaux sites distants en v3, tous les dépôts de chacun de ces sites (tels que définis dans mSupply legacy) doivent avoir été synchronisés vers le serveur central Open mSupply. Suivez la documentation de mSupply legacy pour cela. Vous pouvez accélérer les choses en définissant un intervalle de synchronisation court sur le serveur central Open mSupply : allez dans `Paramètres` > `Synchronisation`, saisissez un petit nombre dans `Intervalle de synchronisation (secondes)` et cliquez sur `Sauvegarder`.

![intervalle de synchronisation du serveur central](images-fr/central-sync-interval.png)

Vous pouvez ensuite suivre dans mSupply legacy la progression de la synchronisation des dépôts vers le serveur central Open mSupply (voir le guide de l'utilisateur de mSupply legacy). Une fois les dépôts d'un site transférés, mSupply legacy ne vous permet plus de gérer ni de modifier ce site. Consultez la section [Gestion des sites](#gestion-des-sites) pour savoir comment le faire désormais.

## Initialisation d'un site distant

Les sites distants se mettent en place presque exactement comme dans les anciennes versions d'Open mSupply. La seule différence est qu'au lieu de saisir l'URL du serveur mSupply legacy, vous saisissez désormais l'URL du serveur central Open mSupply. Une fois que tous les dépôts du site ont été synchronisés vers le serveur central Open mSupply, démarrez votre serveur distant et saisissez les informations de synchronisation comme indiqué ci-dessous :

![paramètres de synchronisation de l'initialisation d'un site distant](images/remote-init-form.png)

Une fois que vous avez cliqué sur `Initialiser`, les enregistrements commencent à se synchroniser depuis le serveur central Open mSupply. Vous pouvez suivre la progression grâce aux étapes affichées ci-dessous.

![initialisation d'un site distant en cours](images/remote-init-sync-settings.png)

Une fois l'initialisation terminée, vous pouvez commencer à utiliser l'application.

## Mise à niveau du serveur central

La mise à niveau d'un serveur central Open mSupply existant vers la v3 se fait à peu près comme n'importe quelle autre mise à niveau. Le seul point à noter est qu'avant la mise à niveau, vous devez définir `override_is_central_server` à `true` sous `server` dans le fichier de paramètres yaml. À partir de la v3, toute configuration de serveur central nécessite ce paramètre. Lancez ensuite la mise à niveau comme d'habitude, et vous pourrez vous connecter normalement.

Comme pour une nouvelle initialisation du serveur central (décrite ci-dessus), suivez la documentation de mSupply legacy pour synchroniser tous les dépôts vers le serveur central Open mSupply. Tous les dépôts d'un site distant doivent avoir été synchronisés avant que vous puissiez initialiser ce site en sync v7 ou le mettre à niveau vers la sync v7.

## Mise à niveau d'un site distant

C'est l'étape la plus simple. Mettez à niveau le site distant vers la v3 comme pour n'importe quelle autre version ; vous n'avez aucun paramètre yaml à modifier. Une fois la mise à niveau (et la migration des données) terminée, vous pouvez vous connecter et utiliser le site normalement.

Si le serveur central Open mSupply a déjà reçu de mSupply legacy tous les dépôts de ce site distant, le site distant passe à la sync v7 lors de sa prochaine synchronisation. Cela se fait automatiquement et vous ne le remarquerez probablement pas, sauf si vous lancez une synchronisation manuellement. Si le serveur central n'est pas encore prêt, le passage à la sync v7 échoue. Ce n'est pas grave : le site distant réessaie à chaque synchronisation jusqu'à ce que le serveur central dispose des dépôts dont il a besoin.

Une fois le passage à la sync v7 terminé, vous verrez que la fenêtre de synchronisation (ouverte depuis l'état de la synchronisation dans le pied de page) et les paramètres de synchronisation (`Paramètres` > `Synchronisation`) ont changé, comme indiqué ci-dessous. À partir de ce moment, le site distant ne communique plus directement avec mSupply legacy. Il communique uniquement avec le serveur central Open mSupply.

![fenêtre de synchronisation après la mise à niveau d'un site distant](images-fr/remote-upgrade-sync-modal.png)

![paramètres de synchronisation après la mise à niveau d'un site distant](images-fr/remote-upgrade-sync-settings.png)

## Gestion des sites

Lorsque vous initialisez un site distant en local à partir des données d'un client, vous effacez habituellement l'ID matériel du site dans mSupply legacy. Une fois que les dépôts d'un site ont commencé à se synchroniser vers le serveur central Open mSupply (comme décrit ci-dessus), mSupply legacy ne vous permet plus d'effacer l'ID matériel. Désormais, c'est le serveur central Open mSupply qui est responsable des vérifications de l'ID matériel.

Pour réinitialiser un ID matériel, ouvrez `Gérer` > `Sites` sur le serveur central Open mSupply, comme indiqué ci-dessous, et cliquez sur le site dont vous souhaitez réinitialiser l'ID matériel.

![liste des sites dans la gestion des sites](images-fr/site-management-sites-list.png)

Cela ouvre la fenêtre `Modifier le site`. Cliquez sur le bouton `Effacer l'ID du matériel`, comme indiqué ci-dessous, puis cliquez sur `OK` pour confirmer. L'ID matériel est effacé immédiatement, et cliquer ensuite sur `Annuler` ne l'annule pas.

![fenêtre d'effacement de l'ID matériel](images-fr/clear-hardware-id-modal.png)

Vous remarquerez également un bouton `Effacer le jeton de synchronisation`, qui demande lui aussi une confirmation et s'applique immédiatement. Les jetons de synchronisation sont une nouveauté de la sync v7 : chaque site distant qui se synchronise avec le serveur central Open mSupply en sync v7 a besoin d'un jeton. Le serveur central délivre le jeton automatiquement lorsque le site est initialisé ou passe pour la première fois à la sync v7. Vous n'avez besoin de l'effacer que lors de la réinitialisation d'un site.

Les testeurs et les développeurs qui ont besoin de contourner les vérifications de l'ID matériel et du jeton peuvent utiliser le paramètre décrit dans la section [Sync](#sync).

Pour l'instant, ce sont les seules fonctionnalités de gestion des sites contrôlées par le serveur central Open mSupply. Tout le reste est toujours géré dans mSupply legacy.

## Synchronisation

Cette section donne un aperçu du fonctionnement de la synchronisation avec la sync v7. Pour plus de détails, consultez la [section sur la synchronisation de la documentation développeur](https://dev-docs.msupply.foundation/docs/sync/).

La sync v7 est l'API et le mécanisme qu'un site Open mSupply distant utilise pour se synchroniser avec le serveur central Open mSupply. Le serveur central prend toujours en charge les sync v5 et v6, et communique toujours avec mSupply legacy en sync v5. Les sites distants qui ne sont pas encore passés à la sync v7 peuvent toujours se synchroniser à la fois avec le serveur central Open mSupply et avec mSupply legacy en sync v6 et v5. Un site distant en sync v7 ne communique plus directement avec mSupply legacy.

Par exemple, supposons que vous ayez deux sites distants en sync v7, A et B. Vous créez une commande interne dans un dépôt du site A, adressée à un dépôt du site B. Pour que le site B voie la commande, vous devez lancer une synchronisation sur le site A (ou attendre qu'il se synchronise en arrière-plan), puis lancer une synchronisation sur le site B. Voici ce qui se passe :

Site A :

1. Envoie ses nouveaux enregistrements, y compris la commande, au serveur central Open mSupply
2. Attend que le serveur central ait fini d'intégrer les enregistrements envoyés
3. Récupère les enregistrements que le serveur central a pour lui
4. Intègre les enregistrements récupérés

Site B :

1. Envoie les nouveaux enregistrements qu'il a
2. Attend que le serveur central ait fini de les intégrer
3. Récupère ses enregistrements depuis le serveur central, y compris la commande du site A
4. Intègre les enregistrements récupérés

Vous verrez alors la commande sous forme de réquisition sur le site B. Pour voir à la fois la commande interne et la réquisition dans mSupply legacy, lancez une autre synchronisation sur le site B. Cela envoie au serveur central Open mSupply les lignes de réquisition créées lors de l'intégration précédente. Une fois que le serveur central dispose de toutes les informations nécessaires, lancez une synchronisation sur le serveur central. Cela envoie les données à mSupply legacy, où vous pouvez alors consulter la commande pour les deux dépôts.

En résumé, en sync v7, les synchronisations sont lancées par les sites distants. Le serveur central Open mSupply se contente d'authentifier les sites et de s'assurer que les bons enregistrements sont envoyés à chaque site distant.

## Rétrocompatibilité

Comme expliqué dans la section [Synchronisation](#synchronisation), le serveur central Open mSupply prend toujours en charge les sync v5 et v6 après la mise à niveau vers la v3. Un site distant qui fonctionne encore avec une version v2.x peut continuer à se synchroniser avec mSupply legacy et le serveur central Open mSupply comme il le fait actuellement. Lorsque vous êtes prêt à mettre le site à niveau, suivez les étapes de la section [Mise à niveau d'un site distant](#mise-a-niveau-d-un-site-distant).

Toutes les anciennes versions d'Open mSupply encore maintenues sont prises en charge. Si vous rencontrez un problème de compatibilité, veuillez [signaler un problème sur GitHub](https://github.com/msupply-foundation/open-msupply/issues/new).

## Serveur central autonome

Bien que vous voyiez une option permettant d'initialiser un serveur central autonome, cette fonctionnalité est encore en cours de développement. Vous pouvez l'essayer, mais elle ne doit pas encore être considérée comme fonctionnelle. La sync v7 pose les bases du fonctionnement autonome, mais des travaux supplémentaires sont nécessaires avant que les serveurs centraux autonomes soient pris en charge.

## Modifications des paramètres

Cette section décrit les modifications apportées au fichier de paramètres yaml.

```yaml
server:
  # Setting all three values below on a new database initialises a standalone Open mSupply
  # central server. Comment out the sync settings when using these.
  # Also requires `override_is_central_server: true`.
  standalone_store_name: 'Central Config'
  standalone_admin_username: 'admin'
  standalone_admin_password: 'pass'

sync:
  # url/username/password_sha256/interval_seconds are all-or-nothing: set them all, or omit them
  # all to carry only flags (e.g. on a central server). A partial set is a startup error.

  # Central server only. Relax the v7 hardware ID and "token already allocated" checks so a site
  # can re-pair from a new machine without an admin reset (name and password still required).
  # For recovery/migration only – leave false in normal operation.
  relax_hardware_id_token_checks: false

changelog_partition: # Postgres only; controls partitioning of the changelog table
  partition_size: 5000000 # cursor values per partition
  lookahead: 30000000 # headroom of insertable changelog records; also the minimum – lower yaml values are raised to this
  interval: # how often the background task checks headroom and adds partitions
    hours: 0
    mins: 1
    secs: 0

changelog_dedup: # central server and Postgres only; periodically deletes superseded (duplicate) changelog rows
  interval: # how often the task wakes up to consider a dedup run
    hours: 24
    mins: 0
    secs: 0
  time_window: # optional; if set, dedup only runs between these local times and stops at 'to'
    from: '02:00'
    to: '05:00'
  batch_size: 50000 # changelog rows deleted per committed batch
```

### Server

Les paramètres avec le préfixe `standalone_` ne s'appliquent qu'au fonctionnement autonome. Il y en a actuellement trois : le nom du dépôt, ainsi que le nom d'utilisateur et le mot de passe de l'administrateur. Ils sont tous facultatifs. Comme indiqué ci-dessus, le fonctionnement autonome est encore en cours de développement.

### Sync

`relax_hardware_id_token_checks` est un paramètre facultatif destiné à la mise en place de tests automatisés ou au développement. **Ne l'utilisez pas en production.** Lorsqu'il est défini à `true`, le serveur central Open mSupply délivre un nouveau jeton chaque fois qu'un site distant en demande un, même s'il a déjà attribué un jeton à ce site. Les vérifications de l'ID matériel sont également complètement désactivées.

### Changelog partition

Avec la sync v7, le serveur central Open mSupply contient les données de tous les sites Open mSupply, de sorte que sa table changelog peut dépasser 100 millions de lignes chez certains clients. Pour que le serveur continue de fonctionner correctement avec un tel volume, la table changelog est désormais partitionnée. Ces paramètres vous permettent d'ajuster la façon dont le partitionnement est effectué.

Toute cette section est facultative. Si elle est omise, le serveur utilise des valeurs par défaut, qui devraient convenir dans la plupart des cas.

- `partition_size` : le nombre d'enregistrements qu'une partition peut contenir
- `lookahead` : le nombre d'enregistrements de marge à garder disponible. Avec `partition_size`, il détermine combien de partitions vides sont créées à l'avance pour les nouveaux enregistrements
- `interval` : la fréquence à laquelle le serveur vérifie la marge disponible et crée de nouvelles partitions si nécessaire

### Changelog dedup

Comme les paramètres [changelog partition](#changelog-partition), ces paramètres contrôlent la fréquence à laquelle les enregistrements en double sont supprimés de la table changelog (déduplication). Auparavant, la déduplication se faisait à l'aide d'une vue de base de données. Comme le changelog peut désormais être très volumineux sur les serveurs centraux, il est plus efficace de dédupliquer périodiquement en supprimant les anciens enregistrements en double. Auparavant, la déduplication considérait les enregistrements `UPSERT` et `DELETE` comme des doublons les uns des autres. Avec Open mSupply v3 et la sync v7, ils sont traités comme des enregistrements distincts.

- `interval` : la fréquence d'exécution de la déduplication, comme pour le paramètre [changelog partition](#changelog-partition)
- `time_window` : si défini, la déduplication ne démarre que dans cette plage horaire (facultatif)
- `batch_size` : le nombre d'enregistrements supprimés dans chaque lot lors de la déduplication (facultatif)
