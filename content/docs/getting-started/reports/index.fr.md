+++
title = "Rapports"
description = "Rapports Open mSupply."
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 50
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
+++

La page des rapports vous donne un aperçu des rapports disponibles dans Open mSupply. Vous pouvez accéder à la page des rapports en cliquant sur l'élément de menu `Rapports`.

![accéder aux rapports](images-fr/goto_report.png)

Les rapports que vous pouvez générer vous sont présentés, regroupés par domaine : `Stocks et articles`, `Distribution` et `Approvisionnement`. Si votre dépôt utilise le module programmes, un groupe `Programmes` contenant les rapports des programmes est également affiché. Chaque rapport est présenté sous la forme d'une carte : cliquez sur une carte pour ouvrir ce rapport. Les rapports listés sont les rapports standard et seront déjà configurés pour vous. Si vous avez besoin d'un rapport personnalisé, veuillez contacter le support mSupply à [support@msupply.foundation](mailto:support@msupply.foundation).

![liste des rapports](images-fr/report_list_view.png)

Si certains rapports ne sont pas affichés pour votre dépôt, le groupe comporte en bas un bouton `Afficher N de plus` (par exemple `Afficher 2 de plus`). Cliquez dessus pour voir les autres rapports de ce groupe, puis cliquez sur `Afficher moins` pour les masquer à nouveau.

Les rapports sont générés en fonction des préférences configurées dans le serveur central mSupply. Voir les [préférences des rapports](https://docs.msupply.org.nz/other_stuff:virtual_stores?s[]=threshold&s[]=overstock#notification_preferences) pour plus d'informations sur ces préférences et leur configuration.

Vous pouvez consulter ces préférences en cliquant sur le bouton `Plus`. Cela ouvre le panneau `Préférences`, qui affiche les `Préférences de notification` (les seuils pour l'excès de stock et pour le sous-stock, et le délai d'alerte d'expiration) et les préférences `Personnalisation` (la fréquence des inventaires, la période de référence pour le calcul de la consommation mensuelle et le délai en mois). Les valeurs sont affichées à titre indicatif uniquement : vous ne pouvez pas les modifier ici.

![préférences des rapports](images-fr/report_preferences.png)

<div class="tip">
Certains rapports affichent le logo du dépôt dans leur en-tête. Consultez la <a href="https://docs.msupply.org.nz/other_stuff:virtual_stores#logo_tab">documentation mSupply</a> pour savoir comment ajouter ou mettre à jour un logo de dépôt.
</div>

## Activer et désactiver des rapports

Les administrateurs peuvent contrôler quels rapports sont disponibles pour les utilisateurs en les activant ou en les désactivant depuis `Gérer` > `Rapports` sur le serveur central Open mSupply.

Cliquez sur un rapport dans la liste pour ouvrir la fenêtre `Modifier le rapport`. Désactivez l'interrupteur `Activé` pour désactiver le rapport, ou activez-le pour activer le rapport, puis cliquez sur `Sauvegarder`. Lorsqu'un rapport est désactivé, il n'apparaît plus dans la liste des rapports et ne peut plus être généré ; vous pouvez le réactiver à tout moment pour le rendre de nouveau disponible. Cela vous permet d'adapter la liste aux rapports que vos dépôts utilisent réellement, sans supprimer définitivement aucun rapport.

Dans la même fenêtre, vous pouvez utiliser `Afficher pour les étiquettes de dépôt` pour choisir les dépôts qui voient le rapport en premier. Sans étiquette, tous les dépôts voient le rapport. Sinon, seuls les dépôts ayant l'une des étiquettes le voient, et les autres dépôts le trouvent sous le bouton `Afficher N de plus` de la page des rapports.

<div class="note">
L'activation et la désactivation des rapports sont des tâches d'administrateur. Les utilisateurs pouvant gérer les rapports sont déterminés par leurs <a href="/docs/settings/permissions/">permissions</a>.
</div>

## Générer des rapports

Cliquez sur le rapport que vous souhaitez générer. Pour cet exemple, nous allons générer le rapport `Statut du stock`.

Cliquez sur le rapport `Statut du stock`.

![statut du stock](images-fr/goto_stock_status.png)

Une fenêtre `Filtres du rapport` s'ouvre, dans laquelle vous pouvez modifier les critères de filtrage utilisés par le rapport. Laissez-les inchangés pour afficher tous les articles dans le rapport.

Pour le rapport `Statut du stock`, vous pouvez filtrer le rapport selon les critères suivants :

- `Code article`
- `Nom de l'article`

Si vous saisissez des valeurs pour le code et le nom, les articles affichés devront correspondre aux **deux** critères, c'est-à-dire que saisir un code `01` et un nom `am` n'affichera que les articles dont le code contient `01` et dont le nom contient `am`.

Vous pouvez aussi choisir l'ordre de tri du rapport, avec `Trier par` et `Sens du tri` (`Croissant` ou `Décroissant`).

La fenêtre affiche également les préférences sur lesquelles le rapport est basé (pour le rapport `Statut du stock`, la `Période de CMM personnalisée (mois)`, la `Couverture souhaitée (mois)` et le `Seuil de réappro (mois)`). Elles sont grisées car vous ne pouvez pas les modifier ici.

![](images-fr/report_filter.png)

Cliquez sur `OK` pour générer le rapport. Si vous cliquez plutôt sur `Annuler`, vous revenez à la page des rapports. Si vous souhaitez affiner le rapport pendant sa consultation, vous pouvez cliquer sur le bouton `Filtres` (l'icône en forme de curseurs) dans le coin supérieur droit du rapport, ce qui rouvre la fenêtre `Filtres du rapport`.

![détail du rapport](images-fr/report_detail.png)

Certains rapports comportent un lien `Comment lire ce rapport ?` au-dessus du rapport. Cliquez dessus pour afficher une explication du rapport, puis cliquez à nouveau pour la masquer.

### Imprimer un rapport

Pour imprimer un rapport, cliquez sur le bouton `Imprimer` (l'icône en forme d'imprimante) dans le coin supérieur droit du rapport.

![bouton imprimer](images-fr/print_button.png)

Une fenêtre d'impression s'ouvrira, vous montrant ce qui sera imprimé et vous permettant de sélectionner l'imprimante. Le rapport peut ensuite être imprimé via votre navigateur en cliquant sur imprimer ou en utilisant les touches `Ctrl`+`P` (sous Windows) ou `Cmd`+`P` (sous Mac).

### Exporter un rapport

Pour exporter un rapport vers Excel, cliquez sur le bouton `Exporter` (l'icône de téléchargement) dans le coin supérieur droit du rapport.

![bouton exporter](images-fr/export_button.png)

Le rapport sera téléchargé sous forme de fichier Excel.

### Traductions des rapports standard

Les rapports standard seront traduits dans la langue de l'utilisateur si elle est disponible lors de la génération du rapport.

L'anglais sera utilisé par défaut là où les traductions dans la langue de l'utilisateur ne sont pas disponibles.

## Rapports standard

Certains rapports standard sont inclus par défaut dans toutes les instances d'Open mSupply, avec de nouveaux rapports ajoutés régulièrement.

| Domaine            | Rapport                          | Version | Détails                                                                                          |
| ------------------ | -------------------------------- | ------: | ------------------------------------------------------------------------------------------------ |
| Distribution       | Livraisons sortantes             | 2.10.1+ | Filtrable par date et par client, ce rapport liste toutes les lignes des livraisons sortantes    |
| Programmes         | Consultations planifiées         |  2.6.0+ | Rapport sur les consultations en attente par programme                                           |
| Approvisionnement  | Livraisons entrantes             | 2.17.0+ | Filtrable par date et par fournisseur, ce rapport liste toutes les lignes des livraisons entrantes |
| Stocks et articles | Articles proches de l'expiration |  2.6.0+ | Nombreuses options de filtre pour ce rapport, qui liste le stock arrivant à expiration           |
| Stocks et articles | Liste des articles               | 2.17.1+ | Filtrer par code ou nom d'article, liste principale, catégorie VEN, rupture de stock et inactif  |
| Stocks et articles | Consommation par article         |  2.6.3+ | Filtrer par article et consulter des statistiques d'utilisation détaillées                       |
| Stocks et articles | Situation des stocks             |  2.6.3+ | Filtrer par article et voir les détails du stock actuel                                          |
| Stocks et articles | Statut du stock                  |  2.6.3+ | Filtrer par article et consulter l'état du stock actuel, similaire au rapport de détail          |

### Remarques

Quelques commentaires spécifiques sur les rapports ci-dessus :

- **Liste des articles** Une option de filtre `inactif` est disponible lors de l'exécution de ce rapport. Elle concerne les articles qui ont été supprimés dans mSupply. Lorsque les articles seront modifiables dans le serveur central Open mSupply, il sera possible d'indiquer si un article est actif ou non.

## Modèles d'impression

En plus des rapports, des modèles d'impression sont fournis pour de nombreux éléments. Ceux-ci, comme les rapports, peuvent être personnalisés pour les clients ayant des exigences spécifiques de mise en page ou de données dans leurs pages imprimées.

| Domaine            | Version | Détails                  |
| ------------------ | ------: | ------------------------ |
| Livraison entrante |    2.5+ |                          |
| Commande interne   |  2.6.3+ |                          |
| Livraison sortante |    2.5+ | Paysage                  |
| Livraison sortante |    2.5+ | Portrait                 |
| Prescription       |  2.6.0+ | Reçu de prescription     |
| Reconditionnement  |  2.5.1+ |                          |
| Réquisition        |  2.5.1+ |                          |
| Inventaire         |  2.6.3+ | Vue détaillée            |
| Inventaire         |  2.5.1+ | Variance d'inventaire    |
| Inventaire         |  2.5.1+ | Inventaire avec quantité |
| Inventaire         |  2.5.0+ | Inventaire sans quantité |
