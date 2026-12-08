+++
title = "Emplacements"
description = "Gérer vos emplacements"
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T18:20:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Consulter et gérer vos emplacements de stockage"
toc = true
top = false
+++

Identifier l'endroit où se trouve le stock dans votre dépôt est une partie importante des bonnes pratiques d'entreposage. Vous ne voulez pas avoir à parcourir tout votre dépôt pour trouver du stock, et perdre du temps et de l'énergie alors que mSupply peut vous dire exactement où il se trouve !

Les emplacements dans mSupply sont les espaces où vous rangez le stock.

## Consulter les emplacements de votre dépôt

Pour consulter les emplacements de votre dépôt, allez dans `Gestion des stocks` > `Emplacements` dans le panneau de navigation :

![Emplacement : navigation](images-fr/loc_gotoloc.png)

La liste des emplacements de votre dépôt s'affiche :

![Emplacement : liste](images-fr/loc_loclist.png)

Pour chaque emplacement, la liste affiche son code, son nom, son type d'emplacement, son volume, le volume utilisé par le stock qu'il contient, et s'il est bloqué. Le bouton `Exporter CSV` exporte la liste.

## Rechercher un emplacement spécifique

Cliquez sur `Ajouter un filtre` pour filtrer la liste par nom ou code d'emplacement, ou par statut bloqué.

![Emplacement : filtre](images-fr/location_filter.png)

## Créer un nouvel emplacement

Pour créer un nouvel emplacement, cliquez sur le bouton `Nouvel emplacement` dans le coin supérieur droit de l'écran :

![Emplacement : bouton nouvel emplacement](images-fr/loc_newlocbutton.png)

Une fenêtre `Créer un emplacement` s'ouvre :

![Emplacement : créer un emplacement](images-fr/loc_createloc.png)

1. **Nom** (obligatoire) : saisissez le nom du nouvel emplacement
2. **Code** (obligatoire) : saisissez un code pour le nouvel emplacement
3. **Type d'équipement frigorifique** (facultatif) : sélectionnez le type d'emplacement. Ces [types d'emplacement](https://docs.msupply.org.nz/items:item_locations?s[]=location&s[]=type#location_types) sont configurés sur le serveur central mSupply.
4. **Volume** (facultatif) : volume de stockage de l'emplacement en m³. `Volume utilisé` indique le volume total du stock actuellement présent dans l'emplacement.
5. **Bloqué** (case à cocher) : si vous cochez cette case, les produits de cet emplacement ne peuvent pas être sélectionnés pour être délivrés aux clients. Les produits peuvent entrer dans l'emplacement et en sortir, mais ils ne peuvent pas être délivrés depuis cet emplacement.

<div class="tip">
Bloquer un emplacement peut être utile si :
<br><br>
- Le stock ne doit pas être délivré avant une inspection ou une approbation (par exemple en quarantaine ou sous douane)
<br><br>
- Le stock est une quantité en vrac avec la même date d'expiration qu'une autre ligne de stock située dans un autre emplacement, à partir duquel vous souhaitez délivrer le stock. Vous pouvez utiliser cette fonctionnalité pour forcer mSupply à toujours suggérer de délivrer le stock de cet article depuis l'emplacement « de délivrance » plutôt que depuis cet emplacement « vrac ». Lorsque vous avez fini de délivrer le stock de l'emplacement « de délivrance » et que vous souhaitez délivrer le stock qui se trouve dans l'emplacement « vrac », vous devrez soit débloquer l'emplacement « vrac », soit déplacer tout ou partie (fractionner) du stock de l'emplacement « vrac » vers un autre emplacement.
</div>

Cliquez sur `Sauvegarder` pour créer l'emplacement, ou sur `Sauvegarder & Suivant` pour le créer et en commencer un autre.

## Modifier un emplacement

Pour modifier un emplacement, cliquez simplement sur une ligne de la liste des emplacements. La même fenêtre s'ouvre, intitulée `Éditer un emplacement`.

## Supprimer un emplacement

Pour supprimer un emplacement :

1. Sélectionnez l'emplacement à supprimer à l'aide de la case à cocher à gauche de la liste
2. Un pied de page s'affiche en bas de l'écran lorsqu'un emplacement est sélectionné. Il indique le nombre d'emplacements sélectionnés, et propose un bouton `Supprimer` et un bouton `Désélectionner`. Cliquez sur `Supprimer`
3. Confirmez la suppression avec `OK`

![Supprimer un emplacement](images-fr/delete-location.png)

Un emplacement en cours d'utilisation (il contient du stock, ou est utilisé dans une transaction) ne peut pas être supprimé. Si vous en sélectionnez un, un message indique quel emplacement est en cours d'utilisation.

## Attribuer des emplacements au stock

Le stock peut être attribué à un emplacement lors de la réception ou de l'ajustement du stock (c'est-à-dire lors d'une Livraison Entrante ou d'un Inventaire).

Vous pouvez alors filtrer les emplacements selon le volume disponible, pour trouver facilement un emplacement ayant assez de place pour votre stock :

![Sélecteur d'emplacement](images-fr/location_picker.png)

Chaque emplacement de la liste indique la part de son volume déjà utilisée. Vous pouvez filtrer la liste des emplacements affichés en saisissant du texte dans le champ `Emplacement` : les emplacements sont alors filtrés par nom et/ou par code.
Les trois onglets en haut de la liste permettent de filtrer facilement par volume :

| Onglet       | Action                                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------------------------- |
| `Tout`       | Affiche tous les emplacements                                                                                       |
| `Vide`       | N'affiche que les emplacements qui ne contiennent aucun stock                                                       |
| `Disponible` | Affiche les emplacements qui ont une capacité suffisante pour stocker la ligne de stock, et qui ne sont pas bloqués |

Pour retirer l'emplacement du stock, cliquez sur le `x` dans le champ `Emplacement`.

<div class="note">Le calcul de l'espace disponible nécessite que le volume correct de l'emplacement soit indiqué et que tout le stock de cet emplacement ait un <a href="/fr/docs/inventory/stock-view/#volume-par-conditionnement">volume enregistré</a></div>

Notez aussi que des articles peuvent avoir un [type d'emplacement restreint](https://docs.msupply.org.nz/items:item_basics:tab_storage?s[]=restricted&s[]=location&s[]=type#restricted_to) configuré. Lors de la sélection d'un emplacement pour ces articles, seuls les emplacements du même type sont affichés dans le sélecteur.
