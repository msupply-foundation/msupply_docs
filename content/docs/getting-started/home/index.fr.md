+++
title = "Accueil"
description = "Introduction à Open mSupply."
date = 2022-03-17T18:20:00+00:00
updated = 2022-03-17T18:20:00+00:00
draft = false
weight = 30
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "La page d'accueil"
toc = true
top = true
+++

## Qu'est-ce qui est affiché ?

La page `Accueil` est la première page que vous voyez lorsque vous ouvrez un dépôt. Vous pouvez y revenir à tout moment en cliquant sur `Accueil` dans le menu principal, ou en appuyant sur `Alt+D` (`Option+D` sur un Mac).

![La page d'accueil](images-fr/dashboard.png)

Vous pouvez voir quelques statistiques sur les livraisons et le stock. Chaque panneau n'est affiché que si vous avez la permission de consulter les enregistrements qu'il compte, et certaines statistiques ne sont affichées que lorsque la préférence de dépôt correspondante est définie.

- Approvisionnement
  - Livraisons entrantes (livraisons entrantes qui ne sont pas liées à un bon de commande)
    - **Aujourd'hui** : affiche le nombre de livraisons entrantes créées aujourd'hui
    - **Cette semaine** : le nombre créé au cours de la semaine en cours
    - **À réceptionner** : le nombre de livraisons entrantes qui n'ont pas encore été livrées
  - Livraisons entrantes (achat) (livraisons entrantes qui sont liées à un bon de commande)
    - **Aujourd'hui**, **Cette semaine** et **À réceptionner** : les mêmes statistiques que ci-dessus, pour les livraisons entrantes externes
  - Commandes internes
    - **Créé** : affiche le nombre de commandes internes au statut `Créé`
  - Le bouton `Nouvelle livraison entrante` en bas du panneau crée une nouvelle livraison entrante
- Distribution
  - Livraisons sortantes
    - **À expédier** : le nombre de livraisons sortantes qui n'ont pas été passées au statut `Expédié` (ou à un statut ultérieur)
  - Réquisitions
    - **Créé** : le nombre de nouvelles réquisitions
    - **Urgent** : le nombre de nouvelles réquisitions d'urgence. Affiché uniquement lorsque la préférence de dépôt `Open mSupply: Uses program module` est activée, et mis en évidence lorsqu'il y en a
  - Le bouton `Nouvelle livraison sortante` en bas du panneau crée une nouvelle livraison sortante
- Gestion des stocks
  - Suivi des expirations
    - **Lot(s) expiré(s)** : le nombre de lignes de stock du dépôt actuel qui sont périmées
    - **Lots expirant dans les 30 jours** : le nombre de lignes de stock du dépôt actuel qui expireront dans le mois
    - **Lots expirant dans les 30 à 90 prochains jours** :
      - Le nombre de lignes de stock du dépôt actuel dont la date de péremption se situe entre 30 et 90 jours à compter d'aujourd'hui (inclus)
      - **Calcul :** nombre de stocks pour lesquels : `Date de péremption >= aujourd'hui + 30 jours` **et** `Date de péremption <= aujourd'hui + 90 jours`
    - **Lots expirant dans les _premier seuil_ à _deuxième seuil_ prochains jours** :
      - Affiche le nombre de lignes de stock du dépôt actuel qui expireront entre le premier et le deuxième seuil (en jours) à compter d'aujourd'hui
      - Les seuils sont définis comme [préférences de dépôt](/fr/docs/manage/facilities/#preferences-disponibles). Le premier ou le deuxième seuil doit être défini pour que cette statistique s'affiche.
      - **Calcul :** nombre de stocks pour lesquels : `Date de péremption >= aujourd'hui + premier seuil` **et** `Date de péremption <= aujourd'hui + deuxième seuil`

  - État des stocks
    - **Rupture de stock (articles utilisés au cours des _N_ derniers mois)** :
      - Utilise la préférence [Période de consommation pour qualifier une rupture de stock ou article inactif (mois)](/fr/docs/manage/facilities/#preferences-disponibles) pour identifier les produits qui ont été utilisés récemment. Seuls les produits ayant une consommation au cours du nombre de mois indiqué sont pris en compte. La statistique n'est affichée que lorsque cette préférence est définie.
      - **Calcul :** un produit est compté si `Stock disponible = 0` et `Consommation totale > 0` au cours de la période sélectionnée.
    - **Rupture de stock (tous les articles)** : l'article est visible dans ce dépôt, mais aucun stock n'est enregistré
    - **Articles proches de la rupture** :
      - Utilise la préférence [Seuil d'alerte pour les articles à faible niveau de stock (mois)](/fr/docs/manage/facilities/#preferences-disponibles) pour déterminer le seuil de cette statistique. La statistique n'est affichée que lorsque cette préférence est définie. Survolez l'icône d'information à côté pour en voir l'explication.
      - **Calcul :** un produit est compté si `Mois de stock < préférence Seuil d'alerte pour les articles à faible niveau de stock (mois)`.
    - **Articles avec moins de _N_ mois de stock** : basé sur la consommation mensuelle moyenne (CMM) de cet article dans le dépôt actuel. _N_ est le seuil de sous-stock du dépôt
    - **Articles avec plus de _N_ mois de stock** : comme ci-dessus, basé sur la CMM de l'article dans le dépôt actuel. _N_ est le seuil de surstock du dépôt. Si la préférence [Seuil d'alerte pour les articles en surstock (mois)](/fr/docs/manage/facilities/#preferences-disponibles) est définie, une statistique supplémentaire, **Articles en surstock (supérieur à _N_ mois)**, compte les articles ayant plus de mois de stock que cette préférence
    - **Articles** : le nombre total d'articles dans ce dépôt
  - Le bouton `Nouvelle commande` en bas du panneau crée une nouvelle commande interne

- Prescriptions (affiché uniquement dans les dépôts dispensaires, pour les utilisateurs ayant la permission `View/edit prescription`)
  - Ordonnance
    - **Prêt pour délivrance** : le nombre de [prescriptions](/docs/dispensary/prescriptions/) qui ont été envoyées à la pharmacie et sont en attente de délivrance
    - **Délivré cette semaine** : le nombre de prescriptions délivrées depuis le lundi de la semaine en cours
  - Le bouton `Nouvelle prescription` en bas du panneau crée une nouvelle prescription

Cliquer sur les titres (par exemple `Livraisons entrantes`, `Livraisons sortantes`, etc.) vous amènera à la liste de ces éléments.
De plus, cliquer sur le texte à côté d'un élément (par exemple `À expédier`) vous amènera à une liste filtrée qui affiche tous les enregistrements correspondant à la condition indiquée.
