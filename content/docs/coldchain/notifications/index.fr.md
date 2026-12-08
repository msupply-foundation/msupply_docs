+++
title = "Notifications"
description = "Notifications de dépassement et d'écart de température"
date = 2023-11-08T15:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 20
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Open mSupply peut avertir les utilisateurs en temps réel lorsqu'un dépassement de température se produit.

Une notification s'affiche en haut de chaque page d'Open mSupply pour vous inviter à vérifier le stock potentiellement concerné. Une fois le dépassement confirmé, la notification ne s'affiche plus.

Les notifications peuvent également être envoyées sur le téléphone des utilisateurs via l'application de messagerie instantanée Telegram.

## Dépassements

Les utilisateurs peuvent être avertis lorsqu'un dépassement de température est enregistré par un capteur.

Une barre de notification apparaît sur toutes les pages si toutes les conditions suivantes sont remplies :

- Le module Vaccin est activé pour le dépôt actuel
- L'utilisateur actuellement connecté est autorisé à consulter les enregistrements de température
- Un ou plusieurs capteurs ont enregistré un dépassement de température
- Un ou plusieurs de ces dépassements n'ont pas été confirmés

Voici à quoi ressemble la barre, affichée en haut de la page d'accueil :

![Barre de notification](images-fr/notification_bar.png)

<div class="tip">Si le module Vaccin est activé pour le dépôt mais que l'utilisateur n'est pas autorisé à consulter les enregistrements de température, aucune barre de notification n'est affichée. Si les notifications ne peuvent pas être récupérées pour une autre raison, une barre d'avertissement indiquant `Impossible d'afficher les notifications de la chaîne du froid` s'affiche à la place en haut de chaque page. Elle a pour seul but de vous informer que vous ne serez pas averti en cas de dépassement.
</div>

Le panneau de notification affiche :

1. Depuis combien de temps le dépassement a été enregistré
2. La température relevée
3. Le nom du capteur ayant enregistré le dépassement
4. Le nom de l'emplacement auquel le capteur est attribué, s'il y en a un
5. Le nombre total de dépassements non confirmés, s'il y en a plus d'un
6. Un bouton `Vue détaillée` qui vous amène à la page des dépassements, où vous pouvez consulter tous les détails du dépassement, ainsi que les autres dépassements

Pour faire disparaître la barre de notification, vous devez confirmer le dépassement. Vous pouvez le faire depuis la [liste des dépassements](/fr/docs/coldchain/monitoring/#accepter-les-excursions)

## Écarts de température

Vous pouvez également être averti lorsque la température a temporairement dépassé un seuil configuré. C'est ce que l'on appelle un « écart de température ». Une fois que la température est revenue dans la plage du seuil, la notification ne s'affiche plus.
