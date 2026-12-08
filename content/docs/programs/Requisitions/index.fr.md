+++
title = "Réquisitions"
description = "Réquisitions par programme"
date = 2023-05-19
updated = 2023-05-19
draft = false
weight = 61
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Réquisitions par programme"
toc = true
top = false
+++

Vous pouvez gérer les commandes internes par programme dans Open mSupply. Cela implique l'utilisation de certains paramètres spéciaux pour les listes maîtresses. Dans cette méthode, un programme est une extension d'une liste maîtresse. Un programme comprend une liste standard d'articles ainsi que :

- **Types de commande** : des catégories définies fixant le nombre maximal de commandes et la quantité de stock à commander par période
- **Calendriers de périodes** : des intervalles de temps définis pendant lesquels les commandes peuvent être passées ; les calendriers et les périodes doivent être configurés avant la création des programmes
- **Données de régime** : une liste définie de renseignements supplémentaires qu'un client peut devoir fournir lorsqu'il fait une réquisition par programme

Parmi les articles couramment gérés par programme figurent les médicaments et fournitures médicales contre le paludisme, le VIH et la tuberculose.

Les modifications de configuration nécessaires lors de la mise en place d'un programme sont effectuées sur le serveur central. Voir la documentation ci-dessous pour une explication :

- [Créer un programme](https://docs.msupply.org.nz/items:programs#creating_a_program)

## Créer une commande interne par programme

Créons une commande interne par programme.

1. Cliquez sur le bouton `Nouvelle commande` (en haut à droite) :

![Internal Order: new order](images-fr/intord_newreqbutton.png)

2. La fenêtre `Nouvelle commande` s'ouvre. Si vous avez des programmes configurés, elle comporte aussi les champs `Programme`, `Type de commande` et `Période` :

![Internal Order: new program order](images-fr/new_internal_order.png)

Vous pouvez sélectionner ici :

- Le nom du fournisseur
- Le programme
- Le type de commande
- La période

Les programmes sont listés avec l'étiquette du dépôt qui les relie à votre dépôt, par exemple `District Store (district)`. Si vous ne sélectionnez pas de programme, la commande est une commande générale, et vous pouvez à la place choisir une `Liste maîtresse` à partir de laquelle la remplir.

Les programmes et les périodes de commande que vous voyez dépendent des étiquettes du dépôt et de la préférence de programme. [Cliquez ici pour savoir comment connecter un programme à un dépôt](https://docs.msupply.org.nz/items:programs#connecting_a_program_to_a_store). Seules les cinq premières périodes passées et futures peuvent être sélectionnées.

3. Pour une commande par programme, vous ne pouvez cliquer sur `Créer` et continuer qu'une fois que vous avez sélectionné tous les éléments ci-dessus.

<div class="note">Le fournisseur que vous sélectionnez détermine les programmes disponibles, et le programme que vous sélectionnez détermine les types de commande et les périodes disponibles. Changer le programme ou le type de commande efface les sélections situées en dessous.</div>

### Commandes urgentes

Les commandes urgentes sont conçues pour des besoins de stock urgents et imprévus, par exemple lorsqu'un établissement tombe à court d'un médicament essentiel de manière inattendue et ne peut pas attendre la prochaine période de commande prévue. Elles permettent aux établissements de demander rapidement un petit nombre d'articles essentiels en dehors du cycle de commande normal.

Lorsque vous sélectionnez un `Type de commande` dans la fenêtre `Nouvelle commande`, les types de commande urgente sont affichés avec une icône d'urgence spéciale à côté de leur nom, ce qui permet de les distinguer facilement des types de commande normaux.

Contrairement aux commandes normales, les commandes urgentes ont un **nombre maximal d'articles**. Cette limite est configurée par programme et restreint le nombre d'articles différents que vous pouvez inclure dans une seule commande urgente.

<div class="warning">
Si vous essayez d'ajouter plus d'articles que le maximum autorisé pour une commande urgente, le système affiche un message d'erreur et vous empêche d'ajouter d'autres articles. Cette limite garantit que les commandes urgentes restent centrées sur les besoins les plus critiques. Si vous devez commander de nombreux articles, une commande par programme normale est plus appropriée.
</div>

<div class="note">
Tous les programmes ne prennent pas en charge les commandes urgentes. La disponibilité d'un type de commande urgente dépend de la configuration du programme sur le serveur central. Voir la <a href="https://docs.msupply.org.nz/items:programs#creating_a_program">documentation sur la configuration des programmes</a> pour plus de détails sur la configuration des types de commande, y compris les commandes urgentes et leur nombre maximal d'articles.
</div>

## Différences dans l'utilisation des réquisitions par programme

### Commandes internes

Il y a plusieurs zones où vous verrez des informations supplémentaires lorsque vous utilisez une commande interne par programme.

![Internal Order: program order](images-fr/internal_order_detail.png)

1. Le bouton `Ajouter un article`, ainsi que l'option `Utiliser une liste maîtresse` de son menu déroulant, sont désactivés. Les articles d'une commande interne par programme sont configurés par le programme.
2. Un message expliquant que vous ne pouvez pas non plus modifier le fournisseur, ni les valeurs `Seuil de réappro (mois)` et `Couverture souhaitée (mois)`, sur une commande interne par programme. Ces valeurs sont configurées par le programme.
3. La section `info programme`, qui vous indique le type de commande, le programme et la période de cette commande interne. Ce panneau latéral peut être ouvert en cliquant sur le bouton `Plus` en haut à droite de la page.

#### Champs supplémentaires des réquisitions

Dans les commandes internes par programme, il est possible d'afficher des colonnes de données supplémentaires à des fins de rapport et de prévision. Ces colonnes sont calculées et ne sont pas modifiables. Pour activer ces colonnes, votre dépôt a besoin de la préférence du dépôt `Utiliser la consommation et le stock des clients pour les commandes internes`, comme décrit dans la [documentation de mSupply Desktop](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab).

![Use consumption & stock from customers for internal orders](images/consumption_data_pref.png)

L'activation de la préférence affiche les colonnes supplémentaires dans la liste des articles d'une commande interne par programme :

<!-- TODO: Calculations (currently aren't calculated)  -->

| Colonne                | Description                                                                                                       |
| :--------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Stock initial**      | Le stock disponible du client au début de la période du programme                                                 |
| **Entrant(e)**         | Le stock entrant du client, en unités, pour cet article                                                           |
| **Sortant(e)**         | Le stock sortant du client, en unités, pour cet article                                                           |
| **Pertes**             | Ajustement d'inventaire                                                                                           |
| **Ajouts**             | Ajustement d'inventaire                                                                                           |
| **Expiration proche**  | Somme du stock disponible de l'article dont la date d'expiration est postérieure à la date de fin du programme    |
| **Jour(s) en rupture** | Le nombre de jours de la période pendant lesquels le dépôt n'avait pas de stock de cet article                    |
| **Raison**             | Une raison est fournie s'il y a une différence entre la quantité suggérée et la quantité demandée                 |

Lorsque la préférence est activée, la colonne `CMM` s'intitule `CMM Zone` à la place.

Lorsque vous cliquez sur une ligne, la fenêtre de modification de la ligne affiche également les champs supplémentaires : `En transit`, `Sortant(e)`, `Pertes`, `Ajouts`, `Jour(s) en rupture`, `Expiration proche` et `CMM Zone`. Voir [Ajouter un article individuel](/fr/docs/replenishment/internal-orders/#ajouter-un-article-individuel) pour une description de chaque champ.

![Program Requisition Line Edit](images-fr/internal_order_extra_fields_edit.png)

### Réquisitions

La vue de liste des réquisitions comporte quelques colonnes supplémentaires, qui affichent les données liées au programme :

![Requisition: list](images-fr/requisition-list.png)

- **Programme** : le nom du programme pour lequel cette commande interne a été créée
- **Type de commande** : le nom du type de commande (par ex. normale ou urgente)
- **Période** : le nom de la période sélectionnée

Si votre dépôt utilise le module programmes, vous pouvez filtrer la liste des réquisitions pour n'afficher que les réquisitions urgentes : cliquez sur `Ajouter un filtre`, choisissez `Urgent` et sélectionnez `Oui`. Cela permet au personnel de l'entrepôt de trouver rapidement et de traiter en priorité les commandes urgentes des clients.

#### Réquisitions par programme manuelles

Les réquisitions par programme peuvent aussi être créées manuellement. Ce serait généralement le cas pour des clients qui n'utilisent pas mSupply, ou, dans des circonstances exceptionnelles, pour d'autres dépôts mSupply. Il est **fortement** déconseillé de le faire pour des clients qui sont des dépôts mSupply, sauf si leur appareil est détruit ou si mSupply est inutilisable pour une autre raison. Le risque est de créer des réquisitions et des données d'indicateurs en double pour des périodes et des calendriers si les utilisateurs du dépôt client saisissent aussi les mêmes données dans mSupply.

Consultez les étapes de configuration ci-dessus, ainsi que la documentation sur les [étiquettes des clients](https://docs.msupply.org.nz/names:adding_and_editing#tags_tab) pour savoir comment configurer les programmes et ajouter des étiquettes aux clients.

Sur la page des réquisitions, cliquez sur le bouton `Nouvelle réquisition` (en haut à droite).

![New Requisition](images-fr/add_requisition_button.png)

Si vous avez des programmes configurés, la fenêtre `Nouvelle réquisition` comporte deux onglets, `Programme` et `Général` :

![New Program Requisition](images-fr/add_program_requisition.png)

Depuis l'onglet `Programme`, vous pouvez créer une réquisition par programme en sélectionnant :

- Le nom du client
- Le programme
- Le type de commande
- La période

Si le client est un dépôt mSupply, un avertissement vous indique que la saisie d'une réquisition pour ce dépôt peut entraîner des doublons si ce dépôt soumet aussi une commande interne.

Vous ne pouvez cliquer sur `Créer` qu'une fois que vous avez sélectionné tous les éléments ci-dessus.

Vous êtes alors redirigé vers la page de détail de la réquisition. Les lignes sont pré-remplies avec les articles du programme ; vous ne pouvez donc pas ajouter d'articles manuellement à la réquisition.

#### Champs supplémentaires des réquisitions

Dans les réquisitions par programme, il est possible de collecter de nombreuses colonnes de données supplémentaires à des fins de rapport et de prévision. Vous aurez besoin de la préférence du dépôt `Montrer champs suppl. sur les réquisitions`, comme décrit dans la [documentation de mSupply Desktop](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab).

![Show extra fields on requisitions preference](images/show_extra_fields_on_requisitions.png)

L'activation de la préférence affiche les colonnes supplémentaires dans la liste des articles d'une réquisition par programme :

| Colonne                         | Description                                                                                                       |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------- |
| **Stock initial**               | Le stock disponible du client au début de la période du programme                                                 |
| **Entrant(e)**                  | Le stock entrant du client, en unités, pour cet article                                                           |
| **Sortant(e)**                  | Le stock sortant du client, en unités, pour cet article                                                           |
| **Pertes**                      | Ajustement d'inventaire                                                                                           |
| **Ajouts**                      | Ajustement d'inventaire                                                                                           |
| **Disponible**                  | Stock initial + stock entrant +/- ajustement d'inventaire - stock sortant                                         |
| **Expiration proche**           | Somme du stock disponible de l'article dont la date d'expiration est postérieure à la date de fin du programme    |
| **Jour(s) en rupture**          | Le nombre de jours de la période pendant lesquels le client n'avait pas de stock de cet article                   |
| **CMM**                         | La consommation mensuelle moyenne du client pour cet article                                                      |
| **Couverture actuelle (mois)**  | Les mois de stock de l'article                                                                                    |
| **Raison**                      | Une raison est fournie s'il y a une différence entre la quantité suggérée et la quantité demandée                 |

Lorsque vous cliquez sur une ligne, la fenêtre de modification de la ligne contient également les champs supplémentaires, que vous pouvez modifier tant que la réquisition est au statut `Créé`. Ici, `Entrant(e)` est le stock entrant du client, `Stock total client` est le stock disponible du client et `CMM/DMM client` est la consommation ou la distribution mensuelle moyenne du client. Les onglets `Mon dépôt` et `Client` en bas permettent de basculer entre les graphiques du stock de votre dépôt et ceux du client.

Cliquez sur `Sauvegarder` pour enregistrer la ligne, ou sur `Sauvegarder & Suivant` pour l'enregistrer et passer à la ligne suivante.

![Program Requisition Line Edit](images-fr/program_requisition_line_edit.png)

Une section `info programme` supplémentaire est visible dans le panneau latéral (cliquez sur `Plus` pour l'ouvrir) ; elle affiche les informations du programme : le type de commande, le programme et la période.

![Requisition: detail](images-fr/requisition-detail.png)
