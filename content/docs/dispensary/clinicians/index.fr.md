+++
title = "Cliniciens"
description = "Voir et gérer les cliniciens."
date = 2022-03-19
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 2
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La liste de tous les cliniciens disponibles peut être consultée sur cette page.

## Afficher les cliniciens

Pour utiliser les cliniciens, assurez-vous que votre magasin est en mode `Dispensaire` (voir la documentation sur les [magasins virtuels](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) pour savoir comment faire).

### Ouvrir le menu Cliniciens

Cliquez sur `Dispensaire` > `Cliniciens` dans le panneau de navigation.

![Menu de navigation Dispensaire affichant l'option Cliniciens](/docs/dispensary/images/clinicians_dispensary_menu.png)

Une liste des cliniciens visibles pour votre magasin s'affichera.

### Liste des cliniciens

![Liste des cliniciens affichant les colonnes Code, Prénom, Nom, Initiales, Mobile et Genre](/docs/dispensary/images/clinicians-list-view.png)

1. La liste des cliniciens est divisée en 8 colonnes :

| Colonne        | Description                         |
| :------------- | :---------------------------------- |
| **Code**       | Le code du clinicien                |
| **Prénom**     | Prénom                              |
| **Nom**        | Nom de famille                      |
| **Initiales**  | Les initiales du clinicien          |
| **Mobile**     | Le numéro de mobile du clinicien    |
| **Genre**      | Genre                               |

2. La liste peut afficher un nombre fixe de cliniciens par page. Le nombre total de cliniciens est affiché sous la forme `N lignes` en haut à droite de la liste.

![Nombre de lignes indiquant le nombre total de cliniciens dans la liste](../../images/list_showing-fr.png)

3. Si vous avez plus de cliniciens que la limite actuelle, vous pouvez naviguer vers les autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche (coin inférieur droit). Les numéros de page n'apparaissent que s'il y a plus d'une page.

![Commandes de navigation entre les pages avec les numéros de page et les flèches](../../images/list_pagenumbers-fr.png)

4. Vous pouvez également sélectionner un nombre différent de lignes à afficher par page à partir des paramètres du tableau (l'icône en forme d'engrenage en haut à droite de la liste).

![Paramètres du tableau ouverts depuis l'icône en forme d'engrenage, affichant le sélecteur de lignes par page](../../images/rows-per-page-select-fr.png)

## Créer des cliniciens

Vous aurez besoin de la permission [Can Add Clinicians](/docs/settings/permissions/) pour pouvoir ajouter un nouveau clinicien.

Actuellement, les cliniciens ne peuvent être créés qu'à partir d'une prescription, soit lors de la création d'un <a href="/fr/docs/dispensary/dispensing/#creer-un-enregistrement-de-delivrance">nouvel enregistrement de délivrance</a>, soit lors de la modification d'un <a href="/fr/docs/dispensary/dispensing/#changer-le-clinicien">enregistrement existant.</a> Ils peuvent aussi être créés à partir d'une <a href="/docs/dispensary/prescriptions/#creating-a-prescription">prescription</a>.

<div class="note">

La possibilité d'ajouter et de modifier des cliniciens en dehors du module des prescriptions sera disponible dans de futures versions d'Open mSupply

</div>
