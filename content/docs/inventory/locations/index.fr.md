+++
title = "Emplacements"
description = "Gérer vos emplacements"
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Consulter et gérer vos emplacements de stockage"
toc = true
top = false
+++

Identifier et nommer l'endroit où se trouve le stock dans votre dépôt est une partie importante des bonnes pratiques d'entrepôsage. Vous ne voulez pas avoir à parcourir tout votre dépôt pour trouver du stock, perdre du temps et de l'énergie alors que mSupply peut vous dire exactement où il se trouve !

Les emplacements dans mSupply sont les espaces aménagés où vous rangez le stock. 

## Consulter les emplacements de votre dépôt

Pour consulter les emplacements de votre dépôt, allez à `Gestion des stocks` > `Emplacements` dans le panneau de navigation à gauche: 

![Location: nav](images-fr/loc_gotoloc.png)

Vous verrez afficher la liste des emplacements de votre dépôt: 

![Location: list](images-fr/loc_loclist.png)

Pour chaque emplacement, la liste affiche son code, son nom, son type d'emplacement, son volume, le volume utilisé par le stock qu'il contient, et s'il est bloqué. Le bouton `Exporter CSV` exporte la liste.

## Ajouter un nouvel emplacement

Pour ajouter un nouvel emplacement, cliquez sur le bouton `Nouvel emplacement` dans le coin supérieur droit de votre écran:

![Location: new location button](images-fr/loc_newlocbutton.png)

Une fenêtre `Créer un emplacement` s'ouvre: 

![Location: create location](images-fr/loc_createloc.png)

1. **Nom** (obligatoire): Entrez le nom de l'emplacement
2. **Code** (obligatoire): Entrez un code pour le nouvel emplacement
3. **Bloqué** (case à cocher): Si vous cochez cette case, les stocks dans cet emplacement ne peuvent être servis aux clients. Le stock peut entrer et sortir de cet emplacement mais ne peut être directement destiné à un client. 

<div class="conseil">
Mettre un emplacement En Attente peut être utile si: 
<br><br>
- Le stock doit être empêché d'être servi jusqu'à une inspection / approbation (par exemple, quarantaine ou sous caution)
<br><br>
- Le stock est une quantité en vrac avec la même date d'expiration qu'une autre ligne de stock dans un autre emplacement à partir duquel vous souhaitez que le stock soit servi. Vous pouvez utiliser cette fonctionnalité pour forcer mSupply à toujours suggérer de sortir le stock de cet article à partir de l'emplacement "d'émission" plutôt que de cet emplacement "en vrac". Lorsque vous avez fini de sortir du stock à partir de l'emplacement « d'émission », et vous souhaitez émettre le stock qui se trouve dans l'emplacement "en vrac", vous devrez soit retirer l'emplacement "en vrac" de l'attente, soit déplacer tout ou partie (diviser) le stock de l'emplacement "en vrac" vers un emplacement « d'émission ».
</div>

Cliquez sur `Sauvegarder` pour créer l'emplacement, ou sur `Sauvegarder & Suivant` pour le créer et en commencer un autre.

## Modifier un emplacement

Pour modifier un emplacement, cliquez simplement sur une ligne de la liste des emplacements. La même fenêtre s'ouvre, intitulée `Éditer un emplacement`. 

## Supprimer un emplacement

Pour supprimer un emplacement:
1. Cochez la case de l'emplacement que vous souhaitez supprimer dans la liste des emplacements
2. Un pied de page s'affiche en bas de l'écran lorsqu'un emplacement est sélectionné. Il indique le nombre d'emplacements sélectionnés, et propose un bouton `Supprimer` et un bouton `Désélectionner`. Cliquez sur `Supprimer`
3. Confirmez la suppression avec `OK`

Un emplacement en cours d'utilisation (il contient du stock, ou est utilisé dans une transaction) ne peut pas être supprimé. Si vous en sélectionnez un, un message indique quel emplacement est en cours d'utilisation.