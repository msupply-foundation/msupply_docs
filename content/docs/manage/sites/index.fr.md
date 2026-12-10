+++
title = "Sites"
description = "Gérer les sites qui se synchronisent avec le serveur central"
date = 2026-07-13T09:30:00+00:00
updated = 2026-12-08T09:30:00+00:00
draft = false
weight = 6
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La liste des sites est disponible uniquement sur le [Serveur Central Open mSupply](/docs/getting-started/central-server). C'est ici que vous pouvez consulter tous les sites qui se synchronisent avec votre serveur central et gérer leurs paramètres.

Un **site** est une installation unique d'Open mSupply qui se synchronise avec le serveur central. Chaque site fonctionne normalement sur un seul appareil et peut contenir un ou plusieurs dépôts.

Les sites sont encore créés sur le serveur [mSupply hérité](https://docs.msupply.org.nz/synchronisation:sync_sites), puis se synchronisent avec le serveur central. Certains paramètres des sites peuvent désormais être gérés sur le serveur central.

<div class="note">
Sur un <a href="/docs/getting-started/central-server/">serveur central Open mSupply autonome</a> (sans serveur central mSupply hérité derrière lui), les sites sont entièrement gérés dans Open mSupply : vous pouvez créer un site avec le bouton <code>Ajouter un nouveau site</code>, modifier son code, son nom, son mot de passe et ses dépôts, et supprimer des sites de la liste.
</div>

## Consulter les sites

Choisissez `Gérer` > `Sites` dans le panneau de navigation.

Une liste des sites qui se synchronisent avec votre serveur central vous sera présentée.

![Vue de la liste des sites](images-fr/site_list.png)

La liste est divisée en colonnes :

| Colonne                      | Description                                             |
| :--------------------------- | :------------------------------------------------------ |
| **Code**                     | Le code du site                                         |
| **Nom**                      | Le nom du site                                          |
| **ID du matériel**           | Identifie l'appareil actuellement lié au site           |
| **Version synchronisée**     | La version de synchronisation utilisée par le site      |
| **Version**                  | La version d'Open mSupply exécutée sur le site          |
| **Dernière connexion**       | La dernière connexion du site au serveur central        |
| **Dernière synchronisation** | La dernière synchronisation des données du site         |

1. Le nombre de sites de la liste est affiché en haut à droite de la liste (par exemple `3 lignes`).
2. Si vous avez plus de sites que ne peut en contenir une page, un sélecteur de pages apparaît en bas de la liste. Naviguez vers les autres pages en cliquant sur le numéro de page ou en utilisant les flèches gauche ou droite.
3. Vous pouvez sélectionner un nombre différent de lignes à afficher par page avec l'option `Lignes par page` du menu des paramètres du tableau (l'icône en forme de roue dentée en haut à droite de la liste).

### Rechercher des sites

Vous pouvez filtrer la liste des sites par nom. Cela peut être utile si vous recherchez un site en particulier !

Dans la case `Rechercher par nom` en haut à gauche de la liste, saisissez tout ou partie d'un nom de site. La liste affichera alors tous les sites correspondants.

![Filtrer la liste des sites par nom](images-fr/site_search.png)

## Paramètres du site

Pour consulter un site, cliquez dessus dans la liste. La fenêtre `Modifier le site` s'ouvre.

![La fenêtre Modifier le site](images-fr/edit_site.png)

La fenêtre affiche le `Code`, le `Nom`, la `Version synchronisée` et l'`ID du matériel` du site. Depuis cette fenêtre, vous pouvez effacer l'ID du matériel ou le jeton de synchronisation du site, et voir les dépôts assignés au site. Cliquez sur `Annuler` pour fermer la fenêtre.

### Effacer l'ID du matériel

Chaque site est lié à un seul appareil par son ID du matériel. Si un site doit passer à un autre appareil (par exemple parce que l'appareil d'origine a été perdu ou remplacé), vous pouvez effacer l'ID du matériel pour qu'un nouvel appareil puisse se connecter.

Cliquez sur `Effacer l'ID du matériel`, puis confirmez lorsque cela vous est demandé. Le prochain appareil à se synchroniser deviendra l'appareil du site.

### Effacer le jeton de synchronisation

Si un site a des difficultés à se synchroniser, effacer son jeton de synchronisation l'oblige à rétablir sa connexion avec le serveur central lors de la synchronisation suivante.

Cliquez sur `Effacer le jeton de synchronisation`, puis confirmez lorsque cela vous est demandé.

<div class="note">
Les options <code>Effacer l'ID du matériel</code> et <code>Effacer le jeton de synchronisation</code> ne sont affichées que pour les sites distants, et uniquement lorsque le site utilise la synchronisation V7.
</div>

### Dépôts d'un site

Un site contient un ou plusieurs dépôts. En bas de la fenêtre `Modifier le site`, vous voyez les **Dépots** assignés au site.

Lorsque votre serveur central a un serveur central mSupply hérité derrière lui, les affectations de dépôts sont en lecture seule dans Open mSupply : elles sont affichées ici à titre indicatif. Les dépôts sont assignés aux sites dans mSupply hérité. Sur un serveur central autonome, vous pouvez ajouter et retirer ici les dépôts du site.

Vous ne pouvez pas déplacer vers un autre site votre dernier dépôt sur le serveur central, car vous ne pourriez plus vous connecter.

## Sites multi-appareils

Normalement, chaque site Open mSupply est utilisé par un seul appareil. Un **site multi-appareils** permet à plusieurs appareils de se synchroniser avec le même site en même temps.

C'est utile lorsque plusieurs appareils doivent travailler avec les données d'un même établissement, le plus souvent pour la **surveillance de la chaîne du froid**, où un établissement peut disposer de plusieurs appareils qui enregistrent des températures et gèrent des équipements de vaccination.

<div class="note">
Un site multi-appareils contient les données nécessaires à la surveillance de la chaîne du froid : capteurs, relevés de température, équipements et emplacements. Les données de stock et de logistique (niveaux de stock, livraisons, réquisitions, inventaires, commandes d'achat et dispensation) ne lui sont pas synchronisées.
</div>

### Activer le mode multi-appareils pour un site

Le mode multi-appareils s'active site par site, depuis le serveur central.

1. Sélectionnez le site dans la liste.
2. Activez l'interrupteur `Multi-appareil`.
3. Confirmez lorsque cela vous est demandé : _« Autorisez plusieurs appareils à se synchroniser avec ce site. »_

![Confirmer le mode multi-appareils pour un site](images/multi_device_toggle.png)
_Confirmez le message pour autoriser plusieurs appareils à se synchroniser avec le site._

<div class="note">
L'interrupteur <code>Multi-appareil</code> est désactivé tant que la synchronisation multi-appareils n'est pas activée dans la configuration du serveur central (<code>features: enable_multi_device_site</code>). Survolez l'icône d'information à côté de l'interrupteur pour plus de détails.

L'activation du mode multi-appareils est irréversible. Une fois qu'un site est configuré en multi-appareils, il le reste : n'activez donc ce mode que si vous êtes sûr que le site en a besoin. Vous ne pouvez pas activer le mode multi-appareils pour le site du serveur central lui-même.
</div>

### Configurer les appareils

Une fois qu'un site est configuré en multi-appareils, vous pouvez y configurer plusieurs appareils. Chaque appareil se configure de la même manière que n'importe quel autre appareil Open mSupply, avec l'URL de synchronisation du serveur central, le nom du site et le mot de passe du site. **Utilisez le même nom de site et le même mot de passe sur chaque appareil**, car tous les appareils du site partagent un même identifiant de connexion. Une fois configuré, chaque appareil télécharge les données du site et est prêt à être utilisé.

### Utiliser un site multi-appareils

Pour tous les utilisateurs du site :

- Les données saisies sur un appareil apparaissent sur les autres après leur synchronisation : par exemple, un équipement ajouté sur une tablette apparaît sur les autres.
- Chaque appareil se synchronise selon son propre calendrier : les modifications apparaissent donc après la synchronisation suivante.
- Seules les données synchronisées par un site multi-appareils sont partagées entre les appareils.

## Permissions et restrictions

Les sites ne sont visibles que sur le [Serveur Central Open mSupply](/docs/getting-started/central-server).

Pour modifier les paramètres d'un site (par exemple effacer l'ID du matériel, effacer le jeton de synchronisation ou activer le mode multi-appareils), vous avez besoin de la permission `Peut modifier les données centrales`, activée dans l'[onglet Permissions omSupply](https://docs.msupply.org.nz/admin:managing_users?s[]=permission#open_msupply_permissions_tab) de votre dépôt central.

![Permission Peut modifier les données centrales](images/can_modify_central.png)
