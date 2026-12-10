+++
title = "Inventaires"
description = "Compter et ajuster le stock."
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 63
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Compter et ajuster le stock"
toc = true
top = false
+++

Open mSupply suit automatiquement vos niveaux de stock au fur et à mesure que vous le recevez et le distribuez. Mais parfois, des données sont saisies incorrectement ou du stock sort sans qu'aucune entrée ne soit faite dans le système.

Bien sûr, nous essayons d'éviter cela, mais si cela arrive, nous pouvons effectuer des corrections. La façon la plus simple de maintenir des enregistrements de stock précis dans le système est d'effectuer régulièrement un **Inventaire**.

Dans Open mSupply, vous pouvez facilement effectuer un inventaire pour :

- Un inventaire complet
- Une liste limitée d'articles
- Un seul article

## Consulter les inventaires

Pour consulter vos inventaires, allez dans `Gestion des stocks` puis `Inventaires` dans le panneau de navigation :

![Inventaire : navigation](images-fr/stocktake_gotost.png)

Une liste de tous vos inventaires apparaît :

![Inventaire : liste](images-fr/stocktake_stocktakelist.png)

Pour chaque inventaire, vous pouvez voir :

| Colonne              | Description                                                                                                                                                                                                                 |
| :------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **#**                | Le numéro de l'inventaire                                                                                                                                                                                                   |
| **Statut**           | Le statut de l'inventaire. _Créé_ : un inventaire actuellement actif. _Nouveau (bloquée)_ : un inventaire actif qui a été mis en attente et ne peut pas être modifié. _Finalisé_ : l'inventaire est terminé et ne peut plus être modifié |
| **Description**      | La description de l'inventaire (ex. Inventaire de mars)                                                                                                                                                                     |
| **Date de création** | La date de création de l'inventaire                                                                                                                                                                                         |
| **Commentaire**      | Une icône s'affiche lorsque l'inventaire a un commentaire. Survolez-la pour lire le commentaire                                                                                                                             |

Utilisez `Ajouter un filtre` au-dessus de la liste pour l'affiner, par exemple par statut. Le bouton `Exporter CSV` exporte la liste ; sa flèche propose également un export Excel.

<div class="warning">
Il est peu utile de conserver d'anciens inventaires avec le statut <code>Créé</code>, et cela peut même être dangereux, surtout si vous êtes sur le point de créer un nouvel inventaire contenant les mêmes articles. Si du temps s'est écoulé depuis la création de l'inventaire, les quantités instantanées et réelles sont presque certainement incorrectes. Pour des raisons de bonne gestion, il est recommandé de supprimer les anciens inventaires <code>Créé</code>.
</div>

## Inventaire initial

Le premier inventaire enregistré dans un dépôt doit être un inventaire initial. Il est conçu pour faciliter la saisie du stock dans votre dépôt dans Open mSupply pour la première fois.

Lorsque votre dépôt n'a encore aucun inventaire, la liste des inventaires affiche un message avec un lien `Inventaire initial`. Cliquez sur le lien, puis confirmez dans la fenêtre `Créer un inventaire initial`.

![Inventaire : initial](images-fr/stocktake_initial_stocktake.png)

<div class="tip">
Vous ne pouvez créer un inventaire initial que si aucun inventaire n'a été créé précédemment pour votre dépôt.
</div>

Un inventaire initial aura des lignes de remplacement pour tous les articles visibles dans votre dépôt. Comme tous les articles comptés sont ajoutés pour la première fois, la [saisie des raisons](#saisir-les-raisons) n'est pas requise pour cet inventaire.

## Créer un nouvel inventaire

Commençons un nouvel inventaire. Pour ce faire, cliquez sur le bouton `Nouvel inventaire` en haut à droite de la liste des inventaires.

![Inventaire : nouveau](images-fr/stocktake_newstocktake.png)

Une fenêtre `Nouvel inventaire` apparaît, proposant trois types d'inventaire :

- **`Créer un inventaire complet`** : compter tous les articles de votre dépôt. L'option `Inclure` permet de choisir entre `Articles en stock uniquement` (par défaut) et `Tous les articles`, qui ajoute aussi les articles sans stock enregistré dans le système.

![Inventaire : nouvelle fenêtre](images-fr/stocktake_newmodal.png)

- **`Créer un inventaire partiel`** : limiter les articles inclus par `Liste maîtresse`, `Emplacement` ou `Articles expirant avant le`. L'option `Inclure` fonctionne comme pour un inventaire complet.

![Inventaire : nouveau filtré](images-fr/stocktake_new_filtered_stocktake.png)

- **`Créer un inventaire vide`** : créer un inventaire sans lignes. Vous pourrez ajouter des articles manuellement une fois l'inventaire créé.

![Inventaire : nouveau vide](images-fr/stocktake_new_blank_stocktake.png)

<div class="note">
Si la préférence de dépôt <a href="/fr/docs/manage/facilities/#preferences-du-depot">Gérer le statut VVM pour le stock</a> est activée, un filtre de statut VVM sera également disponible.
</div>

La fenêtre indique approximativement le nombre de lignes que comptera l'inventaire. Cliquez sur `Créer un inventaire` lorsque vous êtes prêt.

L'inventaire sera alors créé et les lignes de stock seront utilisées pour remplir les valeurs de lot, d'expiration, de taille de conditionnement et `Stock théorique (cond.)`. Les lignes qui n'ont pas encore été comptées sont teintées et marquées `Non compté`, jusqu'à ce qu'une valeur soit saisie pour `Cond. comptés`.

![Inventaire avec remplissages](images-fr/stocktake-placeholders.png)

<div class="tip">
Ne vous inquiétez pas si un article manque dans votre inventaire nouvellement créé. Vous aurez la possibilité d'ajouter d'autres articles à votre inventaire par la suite.
</div>

### Inventaires aveugles

Par défaut, un inventaire affiche le nombre de conditionnements attendu (théorique) à côté de chaque ligne pendant le comptage. Un **inventaire aveugle** masque ces chiffres attendus pendant le comptage, de sorte que le personnel n'enregistre que ce qu'il compte physiquement, sans être influencé par ce que le système attend. Cela aide à réduire les biais de comptage et donne une mesure plus juste de la précision de vos enregistrements de stock.

Pendant le comptage d'un inventaire aveugle, les valeurs théoriques et les écarts sont masqués. Les quantités attendues et l'écart calculé restent enregistrés en arrière-plan, et redeviennent visibles une fois l'inventaire finalisé : vous pouvez ainsi examiner l'écart, qui est toujours repris dans le [rapport d'écarts d'inventaire](/docs/getting-started/reports/).

Pour activer la fonction d'inventaire aveugle, activez la [préférence](/fr/docs/manage/facilities/#preferences-disponibles) de dépôt `Activer l'inventaire aveugle`. La fenêtre `Nouvel inventaire` affiche alors un message indiquant que l'inventaire aveugle est activé.

#### Vaccins

Si la préférence de dépôt [Gérer les vaccins en doses](/fr/docs/manage/facilities/#preferences-du-depot) est activée, vous verrez une colonne `Doses comptées`. Une colonne `Doses / Unité`, indiquant le nombre de doses par unité (ex. `Flacon`) pour les articles vaccins, est également disponible : elle est masquée par défaut, et vous pouvez l'afficher depuis les paramètres de colonnes du tableau.

![Ligne vaccin](images-fr/stocktake-vaccine-table.png)

### Saisir les paquets comptés

Pour commencer à saisir des données d'inventaire pour un article, cliquez sur la ligne d'inventaire que vous souhaitez modifier. Une fenêtre apparaît avec une ligne pour chaque lot de l'article, où vous pouvez saisir `Cond. comptés`. Les lignes contiennent aussi les autres données de chaque lot, comme la date d'expiration, la tarification, l'emplacement ou le fabricant, dans un seul tableau large : faites-le défiler horizontalement pour y accéder.

Les lots de l'article qui ont du stock dans votre dépôt mais ne font pas encore partie de l'inventaire sont affichés comme des lignes non cochées. Cochez `Ligne` pour en inclure un.

Cliquez sur `Sauvegarder` pour enregistrer vos modifications, ou sur `Sauvegarder & Suivant` pour enregistrer et passer à l'article suivant.

Si des [Variantes d'Articles](/fr/docs/catalogue/items/#variantes-d-articles) sont configurées, vous pouvez sélectionner une variante via le panneau de sélection de Variante d'Article, qui affiche les variantes sous forme de cartes cliquables indiquant le nom de la variante, le fabricant et le type VVM (pour les vaccins). La sélection d'une variante définira automatiquement le fabricant. Vous pouvez également choisir `Saisie manuelle` pour saisir un fabricant manuellement.

![Fenêtre de modification de l'inventaire](images-fr/stocktake_edit.png)

Vous pouvez utiliser le bouton `Ajouter un lot` pour ajouter d'autres lots d'un article particulier lors de votre inventaire. Cela ajoutera une nouvelle ligne vide, où vous pouvez saisir les informations du lot et le nombre de conditionnements comptés.

![Inventaire ajouter un lot](images-fr/stocktake_add_batch.png)

<div class="note">Vous ne pouvez pas modifier la taille de paquet des lignes d'inventaire liées à une ligne de stock existante. Si vous souhaitez reconditionner, suivez les instructions dans <a href="/fr/docs/inventory/stock-view/#reconditionner-le-stock">Reconditionnement</a>.</div>

### Saisir les raisons

Si vous avez configuré des [options d'ajustement d'inventaire](https://docs.msupply.org.nz/preferences:options?s[]=reasons) sur votre serveur central mSupply, vous devez saisir une raison lorsque les `conditionnements comptés` spécifiés ne correspondent pas au nombre de conditionnements théorique.

Par exemple, si vous saisissez `74` pour `Cond. comptés` sur un lot dont le stock théorique est de 79 conditionnements, la ligne passe en orange, affiche `5 en moins` sous la quantité comptée et vous demande de choisir une raison pour les 5 conditionnements manquants. Sélectionnez l'une des raisons d'ajustement négatif d'inventaire :

![Raisons d'inventaire](images-fr/stocktake_reasons.png)

Tant que toutes les lignes qui en nécessitent une n'ont pas de raison, le bas de la fenêtre indique combien de lignes ont encore besoin d'une raison :

![Erreur de raison d'inventaire](images-fr/stocktake_reasons_error.png)

Les lignes qui nécessitent une raison restent mises en surbrillance :

![Mise en surbrillance de l'erreur de raison d'inventaire](images-fr/stocktake_reasons_error_highlight.png)

### Types de raisons

Il existe plusieurs [types de raisons](https://docs.msupply.org.nz/preferences:options?s[]=reasons) configurables dans mSupply. Vous aurez différentes options disponibles selon le type d'ajustement que vous effectuez et le type d'article.

| Ajustement                    | Article              | Type de dépôt        | Types de raisons                               |
| :---------------------------- | :------------------- | :------------------- | :--------------------------------------------- |
| **Ajout d'inventaire**        | Vaccin ou non-vaccin | Dépôt ou Dispensaire | Ajustement positif d'inventaire                |
| **Réduction d'inventaire**    | Non-vaccin           | Dépôt ou Dispensaire | Ajustement négatif d'inventaire                |
|                               | Vaccin               | Dépôt                | Gaspillage de flacon fermé                     |
|                               |                      | Dispensaire          | Gaspillage de flacon fermé et flacon ouvert    |

### Statut VVM

Vous pouvez mettre à jour de nombreuses informations sur la ligne de stock lors de votre inventaire, comme le numéro de lot, la date d'expiration et l'emplacement. Si vous utilisez la préférence de dépôt <a href="/fr/docs/manage/facilities/#preferences-du-depot">Gérer le statut VVM pour le stock</a>, vous pourrez également mettre à jour le statut VVM des articles vaccins.

![Statut VVM de l'inventaire](images-fr/stocktake_change_vvm.png)

Les modifications du statut VVM seront appliquées lors de la finalisation de l'inventaire. Vous pouvez voir le changement de statut dans l'historique du statut VVM de la ligne de stock.

### Ajouter des articles

Si un article n'était pas inclus dans les lignes d'inventaire générées lors de la création de votre inventaire, vous pouvez l'ajouter manuellement en cliquant sur le bouton `Ajouter un article` en haut à droite de votre écran.

![Inventaire ajouter un article](images-fr/stocktake_add_item.png)

Une fenêtre apparaîtra, où vous pouvez sélectionner l'article que vous souhaitez ajouter à votre inventaire.

![Fenêtre d'ajout d'article à l'inventaire](images-fr/stocktake_add_item_modal.png)

Une fois que vous sélectionnez un article, des lignes d'inventaire seront générées pour tous les lots de cet article ayant du stock, et vous pouvez procéder à la saisie des données d'inventaire comme ci-dessus.

![Inventaire ajouter un article avec des lots](images-fr/stocktake_newitem_with_batches.png)

S'il n'y a pas de lots avec du stock pour cet article, votre liste de lots sera vide. Le bouton `Ajouter un lot` ajoutera une nouvelle ligne vide, où vous pouvez saisir les informations du lot et le nombre de conditionnements compté.

![Inventaire ajouter un article sans lots](images-fr/stocktake_newitem_no_batches.png)

<div class="tip">Lors de l'ajout d'un lot, les champs <code>Unités / Cond.</code> et <code>Prix / Cond.</code> auront par défaut la valeur spécifiée par la <a href="https://docs.msupply.org.nz/items:item_basics:tab_storage?s%5B%5D=preferred&s%5B%5D=pack&s%5B%5D=size#preferred_pack_size">Taille de conditionnement préférée</a> et le <a href="https://docs.msupply.org.nz/items:item_basics:tab_general#default_sell_price_of_preferred_pack_size">Prix de vente par défaut de la taille de conditionnement préférée</a> si ceux-ci ont été spécifiés pour l'article actuel.</div>

## Imprimer la feuille d'inventaire

Lors de la consultation d'un inventaire spécifique, cliquez sur le bouton `Exporter ou imprimer` en haut à droite de la page.

![Bouton imprimer](../../images/print_button-fr.png)

Une fenêtre `Sélectionner un formulaire` apparaît. Choisissez le rapport souhaité (par exemple une feuille d'inventaire, avec ou sans les quantités théoriques, ou un rapport d'écarts d'inventaire), puis cliquez sur `Imprimer` pour l'imprimer, ou sur `Télechargement PDF` pour l'enregistrer en fichier PDF.

![Menu d'impression](images-fr/stocktake_print_menu.png)

## Documents justificatifs

Vous pouvez joindre des documents justificatifs à un inventaire, par exemple une feuille de validation signée, une photo d'un comptage ou une feuille de pointage numérisée. Les preuves d'un comptage restent ainsi réunies avec l'enregistrement de l'inventaire.

Pour ajouter un document, ouvrez l'onglet `Documents` de l'inventaire, utilisez l'option de téléversement et sélectionnez le fichier à joindre. Les documents téléversés sont listés avec leur **date de téléversement** et leur **taille de fichier**, pour que vous puissiez les distinguer d'un coup d'œil.

## Filtrer les lignes

La liste des lignes d'inventaire peut devenir très longue pour un grand inventaire. Pour faciliter la gestion, vous pouvez filtrer la liste par nom ou code d'article.

Dans le filtre `Code ou nom` au-dessus des lignes, saisissez tout ou partie d'un code article :

![Filtrer par code](images-fr/stocktake_filter_code.png)

Ou saisissez tout ou partie du nom d'un article :

![Filtrer par nom](images-fr/stocktake_filter_name.png)

Vous pouvez également filtrer les lignes par `Emplacement` ou `Date d'expiration`.

Si vous utilisez les [campagnes](/docs/manage/campaigns/), un filtre `Campagne` est disponible dans la vue de l'inventaire, pour savoir quel stock appartient à quelle campagne.

## Actions groupées

Parfois, vous pouvez vouloir apporter des modifications à plusieurs lignes ou à toutes les lignes de votre inventaire. Des actions groupées sont disponibles pour certaines de ces modifications.

### Changer l'emplacement

Utilisez la colonne des cases à cocher pour sélectionner les lignes dont vous souhaitez changer l'emplacement. Un pied de page s'affichera en bas de l'écran lorsqu'une ligne d'inventaire est sélectionnée. Il affiche le nombre de lignes sélectionnées, les actions disponibles et un bouton `Désélectionner`. Cliquez sur `Modifier l'emplacement`.

![Actions d'inventaire](images-fr/change-location-stocktake-line.png)

Une fenêtre `Modifier l'emplacement` s'ouvrira où vous pouvez sélectionner l'emplacement vers lequel vous souhaitez déplacer les lignes de stock :

![Changer l'emplacement de l'inventaire](images-fr/stocktake_change_location.png)

Sélectionnez un emplacement et appuyez sur `Appliquer`. Toutes les lignes de stock sélectionnées auront maintenant un emplacement mis à jour.

### Réduire le nombre de conditionnements à 0

Utilisez la colonne des cases à cocher pour sélectionner les lignes que vous souhaitez réduire à 0. Cliquez sur le bouton `Réduire à 0` qui apparaît en bas de la page.

![Action d'inventaire réduire à 0](images-fr/reduce-to-zero-stocktake-line.png)

Une fenêtre de confirmation `Réduire à 0` apparaîtra :

![Inventaire réduire à 0](images-fr/stocktake_reduce_0.png)

Si des [raisons d'ajustement d'inventaire](https://docs.msupply.org.nz/preferences:options?s[]=reasons) sont configurées depuis le serveur central, vous devrez également fournir la raison de la réduction du niveau de stock :

![Inventaire réduire à 0 sélectionner une raison](images-fr/stocktake_reduce_0_reason.png)

Sélectionnez une raison et appuyez sur `Appliquer`. Toutes les lignes de stock sélectionnées auront maintenant une valeur `Cond. comptés` de 0.

### Supprimer des lignes d'inventaire

Utilisez la colonne des cases à cocher pour sélectionner les lignes que vous souhaitez supprimer. Un pied de page s'affichera en bas de l'écran lorsqu'une ligne d'inventaire est sélectionnée, indiquant le nombre de lignes sélectionnées et les actions disponibles. Cliquez sur `Supprimer`.

Une fenêtre de confirmation apparaîtra :

![Inventaire supprimer les lignes sélectionnées](images-fr/stocktake_delete_selected_lines.png)

Une fois que vous appuyez sur `Supprimer`, les lignes sélectionnées seront supprimées de l'inventaire.

## Mettre un inventaire en attente

Tant qu'un inventaire est `Créé`, vous pouvez utiliser l'interrupteur `Bloqué` en bas de l'inventaire pour empêcher toute nouvelle modification, par exemple pendant la vérification du comptage. Un inventaire en attente s'affiche comme `Nouveau (bloquée)` dans la liste, et ne peut pas être modifié tant que vous n'avez pas désactivé l'interrupteur.

## Finaliser un inventaire

Une fois le comptage terminé, cliquez sur le bouton `Finalisé` en bas à droite de l'inventaire, puis sur `Confirmer Finalisé`. La finalisation applique les quantités comptées (et les éventuels changements de statut VVM) à votre stock. Un inventaire finalisé ne peut plus être modifié.

Le panneau de détails de l'inventaire indique qui l'a saisi, compté et vérifié, ainsi que son commentaire. Sa section `Actions` vous permet de supprimer l'inventaire tant qu'il est encore `Créé` et non bloqué.
