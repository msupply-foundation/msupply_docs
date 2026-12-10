+++
title = "Indicateurs de programme"
description = "Indicateurs de programme"
date = 2023-05-19T00:00:00+00:00
updated = 2023-05-19T00:00:00+00:00
draft = false
weight = 62
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Collecter des indicateurs dans les dépôts mSupply"
toc = true
top = false
+++

Le terme « indicateurs de programme » désigne un ensemble de questions d'enquête configurables auxquelles on peut répondre dans le cadre d'une réquisition par programme. Les réponses sont enregistrées pour la période de la réquisition par programme et servent à l'établissement de rapports.

## Activer les indicateurs de programme

Les indicateurs de programme sont configurés sur le serveur central mSupply. Voir la documentation [ici](https://docs.msupply.org.nz/items:programs#adding_indicators_to_a_program).

## Commandes internes

1. Créez une [commande interne par programme](/fr/docs/programs/requisitions/#creer-une-commande-interne-par-programme).
2. Cliquez sur l'onglet `Indicateurs`

![Indicators tab](images-fr/internal_order_indicator_tab.png)

<div class='note'>
L'onglet <code>Indicateurs</code> ne s'affiche que sur une commande interne par programme qui n'est pas une commande urgente, dont le fournisseur est un dépôt mSupply et dont le programme comporte des indicateurs.
</div>

3. Cliquez sur l'un des indicateurs de la liste `Indicateurs` à gauche. Le premier indicateur est sélectionné à l'ouverture de l'onglet. Chaque indicateur est affiché avec son code et son nom, par exemple `Regimen Code1 - Patients on first-line regimen`.

![Indicators edit](images-fr/internal_order_indicator_edit.png)

Vous pouvez alors saisir les données, telles que configurées pour chaque indicateur de ce programme. Chaque valeur est enregistrée automatiquement peu après que vous avez fini de taper ; il n'y a pas de bouton d'enregistrement. Une fois la commande interne envoyée, les valeurs ne peuvent plus être modifiées.

Si votre dépôt est un dépôt fournisseur et que les préférences du dépôt `Utiliser la consommation et le stock des clients pour les commandes internes` et `Montrer champs suppl. sur les réquisitions` sont activées

![Use consumption & stock from customers for internal orders](images/consumption_data_pref.png)

vous verrez également un tableau présentant un résumé des données d'indicateurs de vos dépôts clients pour la période. Le tableau comporte une ligne par dépôt client, avec le `Nom` du client, une colonne pour chaque valeur de l'indicateur (par exemple `Value` et `Comment`) et la `Date`.
![Indicator info](images-fr/indicator_info_table.png)

Les boutons `Précédent` et `Suivant` en bas vous permettent de naviguer entre les indicateurs.

## Réquisitions client manuelles

Des réquisitions client manuelles peuvent être faites pour d'autres dépôts, comme solution de repli, si le dépôt Open mSupply n'est pas en mesure de créer lui-même une réquisition (par exemple si la tablette ou l'ordinateur portable utilisé par ce dépôt ne fonctionne plus).

La saisie des indicateurs de programme se déroule comme suit :

1. Créez une réquisition manuelle pour un autre dépôt comme décrit [ici](/fr/docs/distribution/requisitions/#requisition-manuelle)
2. Cliquez sur l'onglet `Indicateurs`

![Indicators tab](images-fr/indicators.png)

<div class='note'>
Comme pour les commandes internes, l'onglet <code>Indicateurs</code> ne s'affiche que sur une réquisition par programme qui n'est pas une réquisition urgente, dont le client est un dépôt mSupply et dont le programme comporte des indicateurs.
</div>

3. Cliquez sur l'un des indicateurs de la liste `Indicateurs` à gauche

![Indicators edit](images-fr/indicators_edit.png)

Vous pouvez alors saisir les données, telles que configurées pour chaque indicateur de ce programme. Comme pour les commandes internes, chaque valeur est enregistrée automatiquement, et vous pouvez utiliser les boutons `Précédent` et `Suivant` pour passer d'un indicateur à l'autre. Les valeurs peuvent être modifiées tant que la réquisition est au statut `Créé`. Il n'y a pas de tableau de données des clients sur une réquisition client.

<div class='note'>
    Les lignes d'indicateurs sans valeur ne sont pas affichées. Si un indicateur a été désactivé après l'enregistrement de valeurs, il reste affiché sur cette réquisition avec le message <code>Indicateur désactivé par l’administrateur</code>, et ses valeurs ne peuvent pas être modifiées.
</div>
