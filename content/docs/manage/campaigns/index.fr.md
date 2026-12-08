+++
title = "Campagnes"
description = "Gestion des activités et des campagnes"
date = 2025-06-11T16:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 6
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La section `Campagnes` est l'endroit où vous pouvez consulter et gérer les activités. Cela vous permet d'associer des lignes de stock à une activité particulière et de les distinguer du stock ordinaire. Par exemple, dans une chaîne d'approvisionnement en vaccins, les vaccins peuvent être alloués au stock régulier ou faire partie d'une campagne de vaccination.

Chaque activité a un type :

- **Campagne** : une activité limitée dans le temps, comme une campagne de vaccination
- **Routine** : une activité régulière et continue

## Consulter les activités

Choisissez `Gérer` > `Campagnes` dans le panneau de navigation.

Une liste des activités vous sera présentée :

![liste des activités](images-fr/campaign_list.png)

Les colonnes suivantes sont affichées :

| Colonne  | Description                                       |
| :------- | :------------------------------------------------ |
| **Nom**  | Le nom de l'activité                              |
| **Code** | Le code de l'activité                             |
| **Type** | Le type d'activité : `Campagne` ou `Routine`      |

Cliquez sur une activité pour la modifier. Pour supprimer des activités, cochez leurs cases et cliquez sur `Supprimer`.

## Ajouter une nouvelle activité

Pour ajouter une nouvelle activité, cliquez sur le bouton `Nouvelle campagne` en haut à droite.

Vous pouvez maintenant saisir un nom (obligatoire), un code facultatif et le type d'activité (`Campagne` ou `Routine`).

Depuis cet écran, cliquez sur :

- `Sauvegarder` pour enregistrer, ou
- `Annuler` à tout moment pour annuler vos modifications

![créer une activité](images-fr/create_campaign.png)

L'ajout, la modification et la suppression d'activités nécessitent la permission de modifier les données centrales.

## Assigner une activité

Vous pouvez assigner une activité à une ligne de stock depuis la page [Stock](/fr/docs/inventory/stock-view/#creer-une-nouvelle-ligne-de-stock-ajustement-positif).
