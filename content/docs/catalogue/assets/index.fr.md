+++
title = "Équipements"
description = "Consulter les équipements."
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 52
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Gérer votre catalogue d'équipements"
toc = true
top = false
+++

Les équipements dans Open mSupply constituent un registre numérique pour gérer la création et la maintenance des équipements.

Le catalogue d'équipements fournit une liste d'articles d'équipement de base, et est pré-rempli depuis le [Catalogue PQS de l'OMS](https://apps.who.int/immunization_standards/vaccine_quality/pqs_catalogue/) (sections E003 & E004). Vous pouvez ensuite créer un équipement basé sur les articles de ce catalogue en utilisant la section [Équipements](/docs/coldchain/equipment/). Cela vous fournira des informations de base, telles que le fabricant et le modèle d'un équipement, sans avoir à les saisir manuellement.

Depuis le menu **Équipements**, vous pouvez voir tous les articles du catalogue d'équipements.

### Visualiser la liste des équipements

Dans le panneau de navigation, appuyez sur `Catalogue` > `Équipements` pour afficher la liste des équipements.

![Navigation équipements](images-fr/assets.png)

Vous pouvez voir ici tous les articles du catalogue d'équipements.

La liste des équipements est divisée en 7 colonnes :

| Colonne            | Description                                                                                                                   |
| :----------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Sous-catalogue** | Le catalogue auquel cet équipement appartient                                                                                 |
| **Code**           | Le code de l'article du catalogue auquel cet équipement appartient                                                            |
| **Type**           | Le type d'équipement                                                                                                          |
| **Fabricant**      | Le fabricant de votre équipement                                                                                              |
| **Modèle**         | Le numéro de modèle de l'équipement                                                                                           |
| **Classe**         | La classe de l'équipement. ex : `Équipement de chaîne du froid`                                                               |
| **Catégorie**      | La sous-catégorie de l'équipement, ex. section E003 dans le catalogue PQS qui correspond aux `Réfrigérateurs et congélateurs` |

![Page équipements](images-fr/assets_page.png)

La liste peut afficher un nombre fixe d'équipements par page. Le nombre total d'équipements est affiché sous la forme `N lignes` en haut à droite de la liste.

Si vous avez plus d'équipements que la limite actuelle, vous pouvez naviguer vers d'autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche (coin inférieur droit). Les numéros de page n'apparaissent que s'il y a plus d'une page.

![Page](../../images/list_pagenumbers-fr.png)

Vous pouvez également sélectionner un nombre différent de lignes à afficher par page à partir des paramètres du tableau (l'icône en forme d'engrenage en haut à droite de la liste).

![Lignes par page](../../images/rows-per-page-select-fr.png)

#### Filtrer les équipements

Pour ajouter un filtre, cliquez sur `Ajouter un filtre` et choisissez Catégorie, Type, Code, Fabricant, Modèle ou Sous-catalogue. Plusieurs filtres peuvent être combinés.

![Filtre équipements](images-fr/assets_filter.png)

### Importer et exporter

L'importation et la suppression d'articles du catalogue d'équipements ne peuvent être effectuées que depuis le [Serveur Central Open mSupply](/docs/getting-started/central-server).

#### Importer

Les équipements peuvent être importés depuis un fichier CSV (valeurs séparées par des virgules) en utilisant le bouton `Importer`.

![Importer équipements](images-fr/assets_import.png)

Cela ouvrira une fenêtre d'importation. Son pied de page comporte les boutons `Annuler`, `Exporter` et `Importer`.

![Fenêtre d'importation équipements](images-fr/assets_import_modal.png)

Un exemple de modèle (au format CSV) est disponible au téléchargement ici :

![Télécharger le modèle](images-fr/asset_import_template.png)

Les données devront être converties dans le format du modèle CSV fourni afin qu'Open mSupply puisse traiter et charger ces données.

Un fichier CSV peut être importé une fois qu'il a été créé dans le format exemple.

#### Exporter

Une liste d'équipements peut être exportée en tant que fichier CSV en utilisant le bouton `Exporter CSV`.

![Navigation équipements](images-fr/asset_export_button.png)

#### Supprimer

Sur le Serveur Central Open mSupply, il est possible de sélectionner et supprimer des articles du catalogue d'équipements. Lorsque vous sélectionnez des lignes d'équipement, un pied de page affiche le nombre de lignes sélectionnées, un bouton `Supprimer` et `Désélectionner` :

![Supprimer équipements](images-fr/delete-assets.png)

### Gérer les raisons du journal de statut

<div class="note">Les raisons du journal de statut sont gérées depuis le <a href="/docs/getting-started/central-server">serveur central Open mSupply</a>.</div>

Lorsque les utilisateurs ajoutent un nouveau journal de statut pour un équipement particulier, des détails supplémentaires peuvent être fournis avec une raison associée au nouveau statut. Par exemple, un équipement qui a été étiqueté `En panne` pourrait se voir attribuer la raison `alimentation électrique défectueuse`. Ces raisons sont personnalisables et associées à un statut particulier.

Les raisons peuvent être gérées sur une nouvelle page accessible depuis le bouton `Modifier les raisons des statuts`.

![Navigation équipements](images-fr/manage_reasons_button.png)

#### Gestion des raisons du journal

![Page des raisons du journal](images-fr/manage_log_reasons.png)

La page liste chaque raison avec son statut et indique si un commentaire est requis. Sur cette page, vous pouvez :

- Créer de nouvelles raisons du journal via le bouton `Ajouter une raison`
  ![Bouton nouvelle raison](images-fr/reasons_create_button.png)

  Cela ouvre une fenêtre où vous saisissez la **Raison**, choisissez le **Statut** auquel elle s'applique (`Fonctionnel` par défaut) et cochez **Commentaire requis** si les utilisateurs doivent ajouter un commentaire lorsqu'ils utilisent cette raison. Cliquez sur `Sauvegarder` pour la créer.
  ![Fenêtre nouvelle raison](images-fr/reasons_create_modal.png)

- Sélectionner des raisons pour les supprimer. Lorsque vous sélectionnez une raison, un pied de page affiche le nombre de raisons sélectionnées, un bouton `Supprimer` et `Désélectionner`
  ![Bouton supprimer raison](images-fr/delete-asset-log-reasons.png)

- Filtrer les raisons existantes par statut : cliquez sur `Ajouter un filtre` > `Statut` et choisissez un statut
  ![Filtrer les raisons](images-fr/reasons_filter.png)
