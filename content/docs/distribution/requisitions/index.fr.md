+++
title = "Réquisitions"
description = "Gérer les commandes des clients."
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 22
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Gérer les commandes des clients"
toc = true
top = false
+++

Lorsqu'un client vous commande du stock, il crée dans son dépôt une **Commande interne**. Celle-ci apparaîtra comme une **Réquisition** dans votre dépôt.

## Afficher les réquisitions des clients

Pour savoir si vous avez reçu des réquisitions de vos clients, allez à `Distribution` > `Réquisitions clients`

![Menu Réquisitions](images/req_gotoreq2_fr.png)

Vous devriez voir une liste de toutes les réquisitions envoyées par vos clients.

Depuis cet écran, vous pouvez :

- Voir une liste de réquisitions
- Exporter les réquisitions dans un fichier `.csv`

![Liste des réquisitions](images-fr/req_list.png)

### Liste des réquisitions

La liste des réquisitions comprend les colonnes suivantes :

| Colonne                  | Description                                                     |
| :----------------------- | :-------------------------------------------------------------- |
| **Nom**                  | Nom du client                                                   |
| **Statut**               | Statut actuel de la réquisition                                 |
| **#**                    | Numéro de référence de la réquisition                           |
| **Date de création**     | Date de création de la réquisition                              |
| **Livraisons associées** | Nombre de livraisons créées à partir de la réquisition          |
| **Commentaire**          | Une icône de commentaire, si la réquisition a un commentaire    |

Le nombre total de réquisitions est affiché sous la forme `N lignes` en haut à droite de la liste.

<div class="note">Si les réquisitions de programme sont activées, ce tableau peut comporter des colonnes supplémentaires, notamment Programme, Type de commande et Période. Les commandes urgentes sont signalées par une icône d'urgence dans la colonne Type de commande, ce qui permet de repérer facilement les demandes urgentes de vos clients et de les traiter en priorité.</div>

### Filtrer les réquisitions

Vous pouvez filtrer la liste des réquisitions par nom, statut, numéro de réquisition ou selon que des livraisons ont été créées ou non. Cela peut être utile si vous recherchez une réquisition en particulier !

![Filtre des réquisitions](images-fr/req_filter.png)

Cliquez sur `Ajouter un filtre` et choisissez le ou les filtres souhaités dans la liste :

- **Nom** : commencez à saisir dans le champ pour filtrer par nom de client
- **Numéro de la réquisition** : saisissez un numéro de réquisition pour trouver une correspondance exacte
- **Statut** : sélectionnez un ou plusieurs statuts
- **Livraison créée** : choisissez `Oui` pour n'afficher que les réquisitions pour lesquelles des livraisons ont été créées, ou `Non` pour celles qui n'en ont pas
- **Date de création** : choisissez une période

Pour supprimer tous les filtres, cliquez sur `Réinitialiser`.

Toutes les réquisitions qui correspondent aux filtres apparaîtront dans la liste.

### Exporter des réquisitions

La liste des réquisitions peut être exportée dans un fichier séparé par des virgules (csv). Cliquez simplement sur le bouton `Exporter CSV` (à droite, en haut de la page)

![Bouton Exporter CSV, avec sa flèche pour exporter vers Excel](images-fr/export.png)

et le fichier sera téléchargé. La flèche à côté du bouton vous permet d'exporter plutôt vers Excel. La fonction d'exportation télécharge toutes les réquisitions, pas seulement la page affichée.

### Supprimer une réquisition

Vous pouvez supprimer une réquisition depuis la liste des réquisitions.

1. Sélectionnez la réquisition à supprimer en cochant la case à gauche de la liste. Vous pouvez sélectionner plusieurs réquisitions à supprimer. Vous pouvez même toutes les sélectionner à l'aide de la case à cocher principale de l'en-tête.
2. Un pied de page s'affiche en bas de l'écran lorsqu'une réquisition est sélectionnée. Il indique le nombre de réquisitions sélectionnées, un bouton `Supprimer` et `Désélectionner`. Cliquez sur `Supprimer`.
3. Une fenêtre de confirmation apparaît et vous demande de confirmer le nombre de réquisitions à supprimer.
4. Cliquez sur `OK` pour supprimer les réquisitions sélectionnées.

<div class="note">
Vous ne pouvez pas supprimer les réquisitions créées à partir d'une Commande interne, ni celles à partir desquelles une livraison a été créée.
</div>

![Pied de page des actions de suppression de réquisition](images-fr/delete_response_requisition.png)

### Afficher une réquisition

Pour afficher le détail d'une réquisition, cliquez simplement dessus dans la liste.
Vous verrez alors la vue détaillée de la réquisition :

![Détail de la réquisition](images-fr/requisition-detail.png)

<div class="tip">
Lorsqu'un client soumet une commande urgente, elle apparaît automatiquement dans votre liste de réquisitions, signalée comme urgente. Vous pouvez filtrer la liste par type de commande pour traiter ces demandes urgentes en priorité. Les commandes urgentes contiennent généralement un petit nombre d'articles essentiels qui doivent être fournis rapidement. Consultez <a href="/docs/programs/requisitions/">Réquisitions de programme</a> pour plus de détails.
</div>

#### Saisir une référence client

La référence client est générée automatiquement lorsque le client crée une Commande interne, mais vous pouvez aussi saisir une référence client manuellement.

#### Afficher ou modifier le panneau d'informations de la réquisition

Le panneau d'informations, intitulé `Détails`, vous permet de consulter ou de modifier les informations de la réquisition. Ouvrez-le avec le bouton `Plus` en haut de la page. Il est divisé en trois sections :

- Informations supplémentaires
- Documents annexes
- Actions

##### Informations supplémentaires

Dans la section **Informations supplémentaires**, vous pouvez :

- Voir qui a saisi la réquisition (`Entré par`)
- Voir quand la réquisition a été créée
- Afficher et modifier la couleur de la réquisition. Pour modifier la couleur, appuyez sur le cercle coloré et sélectionnez une couleur dans la fenêtre contextuelle
- Écrire ou modifier un commentaire

##### Documents annexes

Dans la section **Documents annexes**, vous pouvez voir les autres transactions liées à la réquisition.

Si vous avez créé des livraisons pour la réquisition, elles apparaissent dans cette section sous la forme `Livraisons associées` suivi du numéro de livraison, avec un lien pour afficher la livraison.

##### Actions

**Copier dans le presse-papier** : vous pouvez appuyer sur le bouton `Copier dans le presse-papier` pour copier les détails de la réquisition dans le presse-papier.

#### Détail de la réquisition

![Détail de la réquisition](images-fr/requisition-detail.png)

| Colonne                     | Description                                                                                                                                                                         |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code**                    | Code de l'article                                                                                                                                                                   |
| **Nom**                     | Nom de l'article                                                                                                                                                                    |
| **Unité**                   | L'unité de mesure de l'article                                                                                                                                                      |
| **Notre stock utilisable**  | La quantité de stock disponible dans ce dépôt                                                                                                                                       |
| **Stock total client**      | La quantité de stock disponible dans le dépôt du client                                                                                                                             |
| **Demandé**                 | La quantité demandée par le client. Si elle dépasse la quantité suggérée, la cellule l'indique                                                                                      |
| **Suggestion système**      | La quantité suggérée à partir du stock et de la consommation du client                                                                                                              |
| **À livrer au client**      | La quantité qui sera fournie par ce dépôt (elle peut différer de la quantité demandée)                                                                                              |
| **Déjà livré**              | La quantité déjà livrée dans des `Livraisons sortantes`                                                                                                                             |
| **Reste à livrer**          | La quantité qui reste à fournir au client. Le calcul est « À livrer – Déjà livré ». Cette quantité est recalculée après la création d'une `Livraison sortante`.                      |

Selon l'article, le tableau peut aussi afficher les colonnes `Doses / Unité` et `Campagne`. Vous pouvez rechercher des lignes avec le filtre `Code ou nom` au-dessus du tableau.

Les onglets en haut de la page sont `Détails`, `Documents` et `Journal`.

#### Fournir les quantités demandées

Pour fournir rapidement toutes les quantités demandées par le client, cliquez simplement sur le bouton `Fournir quantités demandées` en haut de la page. La quantité à livrer de chaque article sera automatiquement alignée sur la quantité demandée.

![Bouton Fournir quantités demandées](images-fr/requisition_supply_requested_button.png)

Lorsque vous cliquez sur le bouton, une confirmation vous est demandée avant l'ajustement :

![Confirmation Fournir quantités demandées](images-fr/requisition-supply-to-requested.png)

#### Ajouter des articles

Pour ajouter à la réquisition des articles que le client n'a pas demandés, vous pouvez appuyer sur le bouton `Ajouter un article` pour rechercher et ajouter un article. Sa flèche propose aussi `Utiliser une liste maîtresse`. Il n'est pas possible d'ajouter des articles à une réquisition envoyée depuis le dépôt d'un client.

#### Modifier des articles

Cliquer sur une ligne d'article du tableau ouvre le détail de la ligne, où vous verrez des informations sur l'article, comme votre stock disponible et la quantité demandée.

![Détail de la ligne de réquisition](images-fr/requisition-line-edit.png)

Ici, vous pouvez indiquer la quantité que vous souhaitez fournir au client. La liste déroulante à côté de la quantité à livrer vous permet de choisir d'afficher les quantités en unités (par exemple « Comprimés » dans ce cas) ou en conditionnements, selon la taille de conditionnement par défaut de l'article.

- CMM/DMM client : la « Consommation Mensuelle Moyenne » du client, également appelée « Distribution Mensuelle Moyenne ».
- MDS Client : les « Mois de stock » dont dispose le client. Il s'agit du « Stock total client » divisé par la « CMM/DMM client ».
- Stock cible du client : le stock que le client vise à détenir.
- Commentaire : vous pouvez laisser un commentaire sur la ligne, par exemple pour expliquer pourquoi vous fournissez plus ou moins que ce que le client a demandé.

CMM/DMM client, MDS Client et Stock cible du client sont affichés pour les réquisitions envoyées depuis le dépôt d'un client.

Cliquez sur `Sauvegarder` pour enregistrer la ligne, ou sur `Sauvegarder & Suivant` pour l'enregistrer et passer à la ligne suivante.

##### Onglet Mon dépôt

Cet onglet affiche les niveaux de stock et les commandes en cours de votre dépôt, à côté des quantités demandées par vos clients.

![Statistiques du dépôt pour la réquisition](images-fr/response_store_stats.png)

_La première barre :_

- Stock total : votre stock disponible pour cet article
- En transit : tout stock entrant pour cet article qui a été `Expédié`, mais pas encore `Livré`
- En cours de commande : la quantité demandée pour cet article dans des `Commandes internes`

_La deuxième barre :_

- Demande : la quantité demandée pour cet article dans cette réquisition
- Autres : la quantité demandée dans les autres réquisitions en attente de tous les clients de votre dépôt.

<div class="note">
Ce message s'affiche si votre dépôt n'a actuellement aucun stock disponible.
<br>
<br>

![Aucun stock disponible](images-fr/req-no-available-stock-message.png)

</div>

##### Onglet Client

![Statistiques du client pour la réquisition](images-fr/customer_store_stats.png)

- La _quantité cible_ du client pour cet article, dans l'unité de l'article. Elle est calculée ainsi : MDS cible x CMM
- Le stock disponible du client pour cet article

Si la CMM ou le stock disponible du client est manquant, la quantité cible ne peut pas être calculée et un message indique la valeur manquante.

Pour les réquisitions envoyées depuis le dépôt d'un client, une section `Prévision` affiche aussi la méthode de prévision, la demande mensuelle et le stock cible.
- Le volume de stockage disponible du client et les informations sur le type d'emplacement. Si la quantité à livrer dépasse la capacité de stockage disponible du client, un avertissement s'affiche pour aider à éviter un approvisionnement excessif.

Si la préférence globale [`Afficher les prévisions basées sur la population`](/docs/manage/global-preferences/) est activée et que le client a utilisé la méthode basée sur la population pour la ligne, le calcul de la prévision basée sur la population est affiché dans la section `Prévision`.

![Prévision basée sur la population](images/population_based_forecasting_display.png)

#### Créer une livraison sortante à partir d'une réquisition

Une fois les quantités à livrer satisfaisantes, vous pouvez créer une `Livraison sortante` qui fournira les articles demandés, en revenant à la page de détail de la réquisition.

Cliquez sur le bouton `Créer une livraison` en bas à droite de la page. Cela crée une livraison, y ajoute tous les articles qui ne sont pas entièrement fournis, puis ouvre cette livraison. Auparavant, une confirmation vous est demandée :

![Confirmation de création de livraison](images-fr/requisition-create-shipment.png)

Si la quantité à livrer a été modifiée dans la réquisition ou si les quantités des livraisons sortantes ont été modifiées, il peut rester des quantités à fournir. Toute nouvelle livraison créée avec le bouton `Créer une livraison` inclura automatiquement ces quantités restantes (calculées comme la quantité à livrer moins la quantité déjà incluse dans les livraisons sortantes liées).

![Quantité restante](images-fr/remaining.png)

Après la création de la livraison, vous verrez le numéro de livraison, avec un lien pour l'afficher, dans la section `Documents annexes` du panneau `Détails` à droite de l'écran.

![Documents annexes](images-fr/related-documents.png)

### Réquisition manuelle

En général, les réquisitions vous sont envoyées par vos clients. Toutefois, s'ils n'utilisent pas mSupply, vous pouvez créer une réquisition manuellement.

#### Créer une réquisition manuelle

1. Allez à `Distribution` > `Réquisitions clients`
2. Appuyez sur le bouton `Nouvelle réquisition` en haut à droite de la page

![Nouvelle réquisition](images-fr/click_new_requisition.png)

3. La fenêtre `Nouvelle réquisition` apparaît. Dans l'onglet `Général`, sélectionnez dans le champ `Nom du client` le client pour lequel vous souhaitez créer la réquisition : commencez à saisir son nom pour le rechercher. (Si vos clients ont des programmes, la fenêtre s'ouvre sur l'onglet `Programme`.)

![Sélectionner le client](images-fr/requisition_customer_modal.png)

4. Une fois le client sélectionné, vous êtes redirigé vers la page de détail de la réquisition, où vous pouvez ajouter des articles à la réquisition.

<div class="note">
Vous ne pouvez pas modifier le nom du client une fois la réquisition créée. Si vous vous êtes trompé de client, vous devrez supprimer la réquisition et en créer une nouvelle.
</div>

#### Ajouter des articles

Comme pour les réquisitions normales des clients, vous pouvez ajouter des articles à la réquisition puis les modifier :

![Modification d'une ligne de réquisition manuelle](images-fr/manual-requisition-line-edit.png)

La principale différence lorsque vous saisissez une réquisition manuelle pour le compte d'un client est que vous devez renseigner pour lui les champs « Demandé » et « Stock total client ». En général, les utilisateurs de cette fonctionnalité ont reçu du client un formulaire de réquisition papier qui contient ces informations, établies à partir des registres de stock du client ou d'un inventaire rapide effectué pour fournir une valeur de stock disponible exacte.

### Créer une Commande interne à partir d'une réquisition

1. Si la préférence [Peut créer une Commande Interne depuis une Réquisition](/fr/docs/manage/facilities/#preferences-disponibles) est activée pour votre dépôt, vous pouvez créer une Commande interne directement à partir d'une réquisition en cliquant sur le bouton `Nouvelle commande` en haut à droite de la liste des réquisitions

![Bouton Nouvelle commande](images-fr/create_order_button.png)

2. La fenêtre `Fournisseurs` s'ouvre : choisissez dans le champ `Nom du fournisseur` le fournisseur auquel envoyer la Commande interne
3. Une fois le fournisseur sélectionné, la fenêtre `Nouvelle commande` liste les réquisitions non satisfaites (c'est-à-dire celles où la quantité à livrer n'est pas égale à la quantité demandée), parmi lesquelles vous pouvez choisir

![Sélectionner la réquisition à partir de laquelle créer la commande](images-fr/select-requisition-for-internal-order-gen.png)

4. Lorsque vous cliquez sur une réquisition, la Commande interne est créée et vous êtes redirigé vers la page de la Commande interne. Les lignes de la commande sont préremplies avec les articles de la réquisition, avec des quantités égales à « demandé – à livrer ».
5. Ici, vous pouvez sélectionner le dépôt de destination de la Commande interne si la préférence [Sélectionner le dépôt de destination pour une Commande Interne](/fr/docs/manage/facilities/#preferences-disponibles) est activée pour votre dépôt. Le client de la Livraison sortante du fournisseur sera alors par défaut le dépôt de destination sélectionné.
