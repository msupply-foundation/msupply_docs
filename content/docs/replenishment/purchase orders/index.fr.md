+++
title = "Commandes d'Achat"
description = "Commander du stock auprès de fournisseurs externes."
date = 2025-09-26
updated = 2025-09-26
draft = false
weight = 10
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les Commandes d'Achat peuvent être utilisés pour commander du stock auprès de fournisseurs externes.

## Préférences

### Utiliser les Commandes d'Achat

Le menu `Commandes d'achat` est accessible à tout utilisateur disposant de la [permission utilisateur](/docs/settings/permissions/) `Afficher les bons de commande` dans le dépôt. Pour créer et modifier des Commandes d'Achat, l'utilisateur doit aussi avoir la permission `Modifier les bons de commande`.

Les paramètres des Commandes d'Achat d'un dépôt se trouvent dans le groupe `Achat` des [préférences du dépôt](/fr/docs/manage/facilities/#preferences-du-depot) :

![Préférence du dépôt](images/po_store_pref.png)

- `Exiger l’autorisation des commandes d’achat` : voir [Autoriser les Commandes d'Achat](#autoriser-les-commandes-d-achat) ci-dessous
- `Activer l'autorisation par ligne des livraisons entrantes issues des commandes d'achat` : voir [Autorisation des lignes](/fr/docs/replenishment/inbound-shipments/external-inbound-shipments/#autorisation-des-lignes)

### Autoriser les Commandes d'Achat

L'autorisation est requise si la préférence `Exiger l’autorisation des commandes d’achat` est activée. Elle se règle comme [préférence globale](/docs/manage/global-preferences/), et peut être modifiée pour un seul dépôt dans les préférences `Achat` du dépôt : `Global` suit la préférence globale (le bouton affiche sa valeur actuelle, par exemple `Global : Désactivé`), tandis que `Activé` et `Désactivé` la remplacent pour ce dépôt.

Lorsque l'autorisation est requise, le prochain statut d'une Commande d'Achat après `Créé` est `Prêt pour validation`. Seul un utilisateur disposant de la permission `Autoriser les bons de commande` peut confirmer le statut suivant, `Approuvé(e)`.

## Permissions

### Autoriser les Commandes d'Achat

Les utilisateurs devant être en mesure d'autoriser les Commandes d'Achat doivent avoir la [permission utilisateur](/docs/settings/permissions/) `Autoriser les bons de commande` activée.

Cette permission permet à l'utilisateur de faire passer le statut d'une Commande d'Achat de `Prêt pour validation` à `Approuvé(e)` si l'autorisation est requise. Un utilisateur qui n'a pas cette permission et clique sur `Confirmer Approuvé(e)` voit le message `Nous n'avez pas la permission d'authoriser les commandes d'achat`.

## Consulter les Commandes d'Achat

### Accéder au menu Commandes d'Achat

Avec la permission `Afficher les bons de commande`, vous pourrez accéder au menu **Commandes d'Achat** :

![Accéder aux Commandes d'Achat](images-fr/po_navigation.png)

1. Allez dans le menu `Réapprovisionnement` dans le panneau de navigation
2. Cliquez sur `Commandes d'Achat`

### Liste des Commandes d'Achat

La première chose que vous voyez est une liste des Commandes d'Achat existantes.

La liste des Commandes d'Achat est divisée en les colonnes suivantes :

| Colonne                        | Description                                                                 |
| :----------------------------- | :-------------------------------------------------------------------------- |
| **Fournisseur**                | Nom du fournisseur                                                          |
| **Numéro**                     | Numéro de la Commande d'Achat                                               |
| **Date de création**           | Date de création                                                            |
| **Date de confirmation**       | Date à laquelle la Commande d'Achat a été approuvée                         |
| **Envoyé**                     | Date d'envoi                                                                |
| **Date de livraison demandée** | Date de livraison demandée                                                  |
| **Statut**                     | Statut actuel                                                               |
| **Couverture (mois)**          | Mois d'approvisionnement cibles                                             |
| **Coût total**                 | Coût total de la Commande d'Achat, dans sa devise                           |
| **Devise**                     | Devise de la Commande d'Achat                                               |
| **Lignes**                     | Nombre de lignes sur la Commande d'Achat                                    |
| Icône de commentaire           | Affichée si la Commande d'Achat a un commentaire ; survolez-la pour le lire |

### Filtrer les Commandes d'Achat

Vous pouvez filtrer la liste des Commandes d'Achat par fournisseur, numéro, statut, date de confirmation, date de livraison demandée et date d'envoi. C'est pratique si vous cherchez une commande en particulier !

Le filtre `Fournisseur` est toujours affiché dans la barre de filtres. Pour ajouter un autre filtre, cliquez sur `Ajouter un filtre` et choisissez-le dans la liste.

![Filtre des Commandes d'Achat](images-fr/po_filter.png)

Par exemple, pour filtrer par nom de fournisseur, commencez à saisir tout ou partie du nom d'un fournisseur dans le champ `Fournisseur`. Toutes les Commandes d'Achat de ce fournisseur apparaîtront dans la liste. Pour supprimer tous les filtres, cliquez sur `Réinitialiser`.

![Résultats filtrés](images-fr/po_filtered.png)

### Exporter les Commandes d'Achat

La liste des Commandes d'Achat peut être exportée en fichier CSV (valeurs séparées par des virgules). Cliquez simplement sur le bouton `Exporter CSV` (à droite, en haut de la page) et le fichier sera téléchargé. La flèche à côté du bouton vous permet d'exporter vers Excel à la place.

![Bouton d'export](images-fr/po_export.png)

La fonction d'export téléchargera toutes les Commandes d'Achat correspondant à vos filtres actuels, pas seulement la page actuelle.

### Supprimer une Commande d'Achat

Vous pouvez supprimer une commande depuis la liste des Commandes d'Achat.

1. Sélectionnez la Commande d'Achat à supprimer en cochant la case à gauche de la liste. Vous pouvez en sélectionner plusieurs. Vous pouvez même tous les sélectionner en utilisant la case principale dans les en-têtes de liste.

2. Un pied de page s'affichera en bas de l'écran lorsqu'une Commande d'Achat est sélectionnée. Il indique le nombre de Commandes d'Achat sélectionnées (`N Sélectionné`) et les actions possibles. Cliquez sur `Supprimer`. `Désélectionner` désélectionne toutes les Commandes d'Achat.

3. Une fenêtre de confirmation vous demande de confirmer le nombre de Commandes d'Achat à supprimer. Cliquez sur `OK` pour les supprimer.

Vous pouvez aussi supprimer une seule Commande d'Achat depuis la section `Actions` de son [panneau d'informations](#consulter-ou-modifier-le-panneau-d-informations-de-la-commande-d-achat).

<div class="note">
Vous ne pouvez supprimer que les Commandes d'Achat avec le statut <code>Créé</code> ou <code>Prêt pour validation</code>.
</div>

## Lignes de Commandes d'Achat en attente

Pour voir les lignes actuellement en attente sur les Commandes d'Achat, appuyez sur le bouton `Lignes en attente` en haut de la liste des Commandes d'Achat.

Cela vous amènera à une liste des lignes actuellement en attente : des lignes qui ont été envoyées au fournisseur mais n'ont pas encore été reçues ou sont partiellement reçues.

<div class="tip">
Appuyer sur une ligne vous amènera à la Commande d'Achat, où vous pourrez voir les lignes et fermer des lignes à la réception.
</div>

La liste des lignes en attente peut être exportée avec le bouton `Exporter CSV`.

### Colonnes des lignes en attente

| Colonne                                          | Description                                              |
| :----------------------------------------------- | :------------------------------------------------------- |
| **Numéro de commande d'achat**                   | Numéro de la Commande d'Achat                            |
| **Référence de commande d'achat**                | Référence fournisseur                                    |
| **Créé(e) par**                                  | Utilisateur ayant créé la Commande d'Achat               |
| **Code fournisseur**                             | Code du fournisseur                                      |
| **Nom du fournisseur**                           | Nom du fournisseur                                       |
| **Nom de l'article**                             | Nom de l'article en attente                              |
| **Date de confirmation de la commande d'achat**  | Date à laquelle la Commande d'Achat a été approuvée      |
| **Date de livraison estimée**                    | Date de livraison prévue de la ligne                     |
| **Unités demandées**                             | Quantité d'unités commandées dans cette Commande d'Achat |
| **Total reçu**                                   | Quantité d'unités reçues pour cette Commande d'Achat     |
| **Unités en attente**                            | Nombre d'unités encore en attente                        |

## Créer une nouvelle Commande d'Achat

1. Allez dans `Réapprovisionnement` > `Commandes d'Achat`
2. Appuyez sur le bouton `Nouvelle commande d'achat`, dans le coin supérieur droit
3. Une nouvelle fenêtre `Fournisseurs` s'ouvre, vous invitant à sélectionner un fournisseur
4. Lorsqu'un fournisseur est sélectionné, la Commande d'Achat est créée et ouverte

### Sélectionner un fournisseur

1. Dans la fenêtre `Fournisseurs`, commencez à saisir le nom d'un fournisseur dans le champ `Nom du fournisseur`. Les fournisseurs correspondants s'affichent en dessous, et vous pouvez sélectionner votre fournisseur dans la liste.

<div class="tip">
Les Commandes d'Achat ne peuvent être créées que pour des fournisseurs externes – c'est-à-dire un fournisseur qui n'est <em>pas</em> un dépôt dans votre système mSupply.
</div>

<div class="imagetitle">
Dans l'exemple ci-dessous, nous commandons du stock auprès de <b>Banner Pharmacaps Ltd</b>.
</div>

![](images-fr/po_supplier.png)

2. Une fois que vous avez sélectionné un fournisseur, votre Commande d'Achat est créée.

<div class="imagetitle">
Si tout s'est bien passé, vous devriez voir le nom de votre fournisseur dans le champ <code>Nom du fournisseur</code> (en haut à gauche) et le statut actuel devrait être <code>Créé</code> (en bas à gauche). La commande n'a pas encore de lignes.
</div>

![Nouvelle Commande d'Achat](images-fr/po_new_order.png)

### Modifier le nom du fournisseur

Si vous avez sélectionné le mauvais fournisseur, vous pouvez le changer en sélectionnant un autre fournisseur dans la liste déroulante `Nom du fournisseur` :

![](images-fr/po_change_supplier.png)

### Saisir une référence fournisseur

Une fois votre Commande d'Achat créé, vous pouvez saisir une référence fournisseur dans le champ `Référence fournisseur`, s'ils en ont une (ex. BC#1234567)

### Saisir une date de livraison demandée

Saisissez la date de livraison demandée pour la Commande d'Achat dans le champ `Date de livraison demandée`. Si certains articles nécessitent une date différente, elle peut être ajoutée lors de la création ou de la modification de l'article.

### Saisir une date de livraison prévue

Saisissez la date de livraison prévue pour la Commande d'Achat, fournie par le fournisseur, dans le champ `Date de livraison estimée`. Si certains articles nécessitent une date différente, elle peut être ajoutée lors de la création ou de la modification de l'article.

Le champ affiche la date de livraison prévue la plus tardive parmi les lignes de la Commande d'Achat : il n'est donc disponible qu'une fois que la commande a des lignes. Contrairement aux autres champs en haut de la Commande d'Achat, il peut encore être modifié après l'envoi de la commande, jusqu'à ce qu'elle soit `Finalisé`.

<div class="note">
Si les lignes de la Commande d'Achat ont des dates de livraison demandées (ou prévues) différentes, modifier la date en haut de la Commande d'Achat n'a aucun effet. Modifiez plutôt directement les lignes.
</div>

### Devises étrangères

Vous pouvez sélectionner une devise étrangère pour la Commande d'Achat. Il s'agit généralement de la devise de votre fournisseur. Cliquez sur le menu déroulant `Devise` et sélectionnez la devise souhaitée. Le `Taux de change` de la devise est affiché à côté et ne peut pas être modifié.

La devise ne peut plus être changée une fois que la Commande d'Achat a été approuvée.

<div class="tip">Voir la <a href="/docs/introduction/faq/#is-there-support-for-my-currency">question sur la prise en charge des devises</a> pour la liste des codes pris en charge</div>

### Consulter ou modifier le panneau d'informations de la Commande d'Achat

Le panneau d'informations vous permet de voir ou de modifier les informations relatives à la Commande d'Achat. Il est divisé en plusieurs sections :

- Tarification
- Autre
- Dates
- Actions

#### Comment ouvrir et fermer le panneau d'informations ?

Pour ouvrir le panneau d'informations, appuyez sur le bouton `Plus`, situé dans le coin supérieur droit de la vue de la Commande d'Achat. Le panneau s'intitule `Détails`.

Vous pouvez le fermer en appuyant sur le bouton `X`, dans le coin supérieur droit du panneau d'informations.

![Panneau d'informations](images-fr/po_information_panel.png)

#### Tarification

Dans la section **Tarification**, vous pouvez voir le `Coût final` de la Commande d'Achat : ce que coûte la commande, toutes remises comprises.

Le même montant est affiché comme `Total de la commande` en bas de l'écran de la Commande d'Achat, juste au-dessus de la séquence de statuts, après le `Sous-total` des lignes. Si la commande comporte des lignes de service, leur coût est affiché comme `Frais` entre les deux.

#### Autre

Dans la section **Autre**, vous pouvez :

- Sélectionner un donateur
- Sélectionner un mode d'expédition (si vous l'avez <a href="https://docs.msupply.org.nz/issuing_goods:issuing_goods_customer_invoice?s%5B%5D=shipping&s%5B%5D=method#shipping_method">configuré dans mSupply</a>)
- Rédiger ou modifier un commentaire

<div class="note">
La configuration des donateurs est effectuée sur le serveur central mSupply. Cette <a href="https://docs.msupply.org.nz/receiving_goods:donors?s[]=donor#adding_or_editing_donors">page de documentation</a> vous explique comment procéder.
</div>

#### Dates

Dans cette section, vous verrez les dates clés de la Commande d'Achat :

- Date de confirmation : la date à laquelle la Commande d'Achat a été approuvée (lecture seule)
- Commande envoyée : peut être saisie manuellement jusqu'à ce que la Commande d'Achat soit `Envoyé`. La confirmation du statut `Envoyé` enregistre la date réelle
- Contrat signé
- Acompte

`Contrat signé` et `Acompte` peuvent encore être modifiés une fois la Commande d'Achat `Envoyé`, jusqu'à ce qu'elle soit `Finalisé`.

#### Actions

- `Supprimer` : supprime la Commande d'Achat. Disponible uniquement tant que la Commande d'Achat est au statut `Créé` ou `Prêt pour validation`
- `Annuler la commande d'achat` : affiché uniquement une fois la Commande d'Achat `Envoyé`. L'annulation est irréversible : les lignes sont clôturées et plus rien ne peut être reçu sur la Commande d'Achat. Son statut devient `Annulé`

### Séquence de statuts de la Commande d'Achat

La séquence de statuts est située dans le coin inférieur gauche de l'écran de la Commande d'Achat.

Le statut actuel est mis en surbrillance en orange, les statuts passés apparaissent en noir et les statuts suivants en gris.

<figure>
    <img src="images-fr/po_statussequence1.png" alt="Séquence de statuts de la Commande d'Achat (Envoyé)" style="width:100%">
    <figcaption align="center">Séquence de statuts : le statut actuel est <code>Envoyé</code>.</figcaption>
</figure>

Il y a 5 statuts pour les Commandes d'Achat (vous pourriez en voir moins si l'autorisation n'est pas requise) :

| Statut                   | Description                                                                                                                                                        | mSupply | Lignes modifiables |
| :----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-----: | :----------------: |
| **Créé**                 | Premier statut lors de la création d'une nouvelle Commande d'Achat                                                                                                 |   nw    |         ✓          |
| **Prêt pour validation** | La commande est prête à être approuvée par quelqu'un disposant d'une autorisation (uniquement si la préférence Exiger l’autorisation des commandes d’achat est activée) |   sg    |         ✓          |
| **Approuvé(e)**          | La Commande d'Achat est prête à être envoyée au fournisseur                                                                                                        |   cn    |     En partie      |
| **Envoyé**               | La Commande d'Achat a été envoyée au fournisseur. Les lignes seront mises à jour au statut `Envoyé`                                                                |   cn    |     En partie      |
| **Finalisé**             | Lorsque vous confirmez que la commande a été reçue. Les lignes seront mises à jour au statut `Terminé`                                                             |   fn    |                    |

Voir [Modifier une ligne d'une Commande d'Achat](#modifier-une-ligne-d-une-commande-d-achat) pour les champs modifiables à chaque statut.

Une Commande d'Achat `Envoyé` peut aussi être annulée depuis le [panneau d'informations](#actions). Son statut devient alors `Annulé`, qui s'affiche à la place de `Finalisé` dans la séquence de statuts.

Le statut Prêt pour validation ne s'applique que si la préférence Exiger l’autorisation des commandes d’achat est activée. Si elle est désactivée, les Commandes d'Achat passent directement du statut Créé au statut Approuvé(e).

Vous verrez que la barre de statuts ne comporte que les statuts qui s'appliquent selon les préférences d'autorisation.

<figure align="center">
    <img src="images-fr/po_statussequence2.png" alt="Séquence de statuts de la Commande d'Achat (Approuvé(e))" style="width:60%">
    <figcaption align="center">Séquence de statuts : le statut actuel est <code>Approuvé(e)</code>.</figcaption>
</figure>

Si vous survolez la séquence de statuts, une fenêtre `Historique des statuts` apparaît. Vous pouvez y voir la date à laquelle la Commande d'Achat est passée d'un statut à un autre.

<div class="imagetitle">
L'historique des statuts d'une Commande d'Achat qui a été créée, approuvée et envoyée
</div>

![Dates de statut de la Commande d'Achat](images-fr/po_status_dates.png)

### Bouton Confirmer

Le bouton `Confirmer`, en bas à droite de l'écran de la Commande d'Achat, permet de mettre à jour le statut d'une Commande d'Achat. Il porte le nom du statut suivant, par exemple `Confirmer Approuvé(e)`. Le statut que vous pouvez confirmer dépend du statut actuel de la Commande d'Achat et suit la séquence indiquée ci-dessous.

Lorsque vous gérez une Commande d'Achat, vous ne pouvez confirmer que le statut suivant, affiché sur le bouton. Les statuts ne peuvent pas être sautés.

| Statut actuel            | Statut suivant (autorisation activée) | Statut suivant (autorisation désactivée) |
| :----------------------- | :------------------------------------ | ---------------------------------------- |
| **Créé**                 | Prêt pour validation                  | Approuvé(e)                              |
| **Prêt pour validation** | Approuvé(e)                           | N/A                                      |
| **Approuvé(e)**          | Envoyé                                | Envoyé                                   |
| **Envoyé**               | Finalisé                              | Finalisé                                 |
| **Finalisé**             |                                       |                                          |

Les Commandes d'Achat doivent passer par les statuts exactement dans cet ordre. Le système affiche toujours sur le bouton le prochain statut disponible. Il n'y a plus de bouton une fois la Commande d'Achat `Finalisé` ou `Annulé`.

<div class="note">
Vous ne pouvez pas changer le statut d'une Commande d'Achat tant qu'elle n'a pas au moins une ligne et que chaque ligne n'a pas de quantité demandée.
</div>

Cliquer sur le bouton de confirmation affiche un message de confirmation, qui peut contenir des informations supplémentaires. Cliquez sur `OK` pour confirmer le nouveau statut, ou sur `Annuler`. Lorsque vous finalisez une Commande d'Achat, le message vous avertit que plus aucun article ne pourra être reçu sur cette commande (et que les lignes avec des quantités en attente seront fermées à la réception) ; cliquez sur `Finaliser malgré tout` pour continuer.

![](images-fr/po_confirm.png)

## Ajouter des lignes à une Commande d'Achat

Pour ajouter une ligne, appuyez sur le bouton `Ajouter un article` dans le coin supérieur droit de votre écran.

Une nouvelle fenêtre `Ajouter un article` s'ouvre.

<div class="note">
Les lignes ne peuvent être ajoutées que lorsque la Commande d'Achat est au statut <code>Créé</code> ou <code>Prêt pour validation</code>.
</div>

![Commande d'Achat : bouton ajouter un article](images-fr/po_add_item.png)

### Sélectionner un article

Dans la fenêtre `Ajouter un article`, cliquez sur le champ `Article`. Vous pouvez rechercher un article :

- en parcourant la liste des articles disponibles
- ou en saisissant tout ou partie d'un nom d'article
- ou en saisissant tout ou partie d'un code article

Une fois votre article mis en surbrillance, appuyez sur son nom ou sur `Entrée`.

![Liste Ajouter un article](images-fr/po_add_item_list.png)
![Ajouter un article par nom](images-fr/po_add_item_name.png)
![Ajouter un article par code](images-fr/po_add_item_code.png)

### Détails de l'article

Une fois un article sélectionné, plusieurs champs contenant des informations sur l'article s'affichent, regroupés en sections. La plupart des champs sont modifiables lorsque la Commande d'Achat est au statut Créé ou Prêt pour validation. Certains champs sont modifiables à des statuts ultérieurs, ou servent uniquement à consulter des informations supplémentaires.

| Section                        | Champ                                | Description                                                                                                        |
| :----------------------------- | :----------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
|                                | **Statut de la ligne**               | Le statut de cette ligne (lecture seule).                                                                          |
| **Sélectionner la quantité**   | **Qté commandée (Cond.)**            | Le nombre de conditionnements que vous commandez.                                                                  |
|                                | **Unités / Cond.**                   | Le nombre d'unités par conditionnement (par défaut, 1).                                                            |
|                                | **Qté commandée (_unité_)**          | Champ en lecture seule avec le nombre d'unités commandées, nommé d'après l'unité de l'article, par exemple `Qté commandée (Comprimé)`. |
| **Dates de livraison**         | **Commande finale**                  | Date de livraison demandée pour cet article. Peut différer de celle de la Commande d'Achat.                        |
|                                | **Prévue**                           | Date de livraison prévue pour cet article.                                                                         |
| **Tarification**               | **Par cond., avant remise**          | Le prix de base par conditionnement dans la devise sélectionnée.                                                   |
|                                | **Remise**                           | Le pourcentage de remise applicable à cet article.                                                                 |
|                                | **Par cond., après remise**          | Le prix par conditionnement remisé dans la devise sélectionnée.                                                    |
|                                | **Par unité, après remise**          | Champ en lecture seule avec le prix unitaire remisé.                                                               |
|                                | **Coût d'achat total**               | Champ en lecture seule avec le coût calculé de tous les conditionnements pour cet article, après remise.           |
| **Article**                    | **Code article du fournisseur**      | Le code article utilisé par le fournisseur. Laisser vide si non applicable.                                        |
|                                | **Fabricant**                        | Sélectionnez un fabricant dans la liste déroulante.                                                                |
| **Notes**                      | **Commentaire (pour le fournisseur)** | Champ de texte libre pour un commentaire sur cet article.                                                         |
|                                | **Note (interne)**                   | Champ de texte libre pour des notes internes sur cet article.                                                      |

À côté du champ `Article`, vous pouvez voir combien d'unités de l'article sont en stock dans votre dépôt et combien sont en commande ailleurs. Lorsque vous modifiez une ligne existante, ces valeurs sont affichées comme `Stock total` et `En commande ailleurs` dans la section `Article`.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous commandons 50 conditionnements de 100 pour l'article <i>030063 - Acide Acétylsalicylique 100mg comprimés</i> au prix de 35$ par conditionnement avec une remise article de 5%.
</div>

![Ajouter des quantités d'article](images-fr/po_additem_quantities.png)

<div class="note">Le chiffre « en commande ailleurs » correspond au nombre d'unités du même article figurant dans d'autres Commandes d'Achat au statut `Envoyé`</div>

### Confirmer l'article et les quantités

Une fois terminé, vous pouvez ajouter la nouvelle ligne en appuyant sur `Sauvegarder`. Pour ajouter une autre ligne, appuyez de nouveau sur le bouton `Ajouter un article`.

Vous pouvez également appuyer sur `Annuler` pour annuler sans enregistrer.

## Ajouter des lignes via une liste maîtresse

Cliquez sur la flèche à côté du bouton `Ajouter un article` et sélectionnez `Utiliser une liste maîtresse`.

<div class="note">
L'option sera désactivée si le statut de la Commande d'Achat est autre que <strong>Créé</strong> ou <strong>Prêt pour validation</strong>.
</div>

![Bouton Ajouter un article](images-fr/po_add_button_masterlist.png)

Une nouvelle fenêtre `Listes maîtresses` s'ouvre. Elle vous permet de sélectionner la liste maîtresse souhaitée. Cliquez simplement sur l'une des listes disponibles.

![Bouton Ajouter un article](../../images/add-item-master-lists-fr.png)

Cliquez sur `OK` sur le message de confirmation (`Êtes-vous sûr(e) de vouloir ajouter tous les articles de la liste maîtresse ?`) :
![Bouton Ajouter un article](../../images/add-item-master-list-prompt-fr.png)

Des lignes de remplacement seront alors ajoutées à votre Commande d'Achat, qui ressemblera à ceci :

![Bouton Ajouter un article](images-fr/po_placeholder_lines.png)

Les lignes importées ont un nombre de conditionnements à zéro : elles sont donc mises en évidence par un fond teinté et une barre de couleur à gauche, avec des quantités et une tarification à zéro. Vous pouvez ensuite les modifier en suivant les étapes décrites ci-dessus. Vous ne pourrez pas changer le statut de la Commande d'Achat tant que chaque ligne n'aura pas de quantité demandée.

## Ajouter des lignes via une importation

Cliquez sur la flèche à côté du bouton `Ajouter un article` et sélectionnez `Importer des lignes`.

<div class="note">
L'option sera désactivée si le statut de la Commande d'Achat est autre que <strong>Créé</strong> ou <strong>Prêt pour validation</strong>.
</div>

![Bouton Ajouter un article](images-fr/po_add_button_import.png)

La fenêtre `Importer des lignes dans la commande d'achat` s'ouvrira. Elle comporte trois étapes : `Téléversement`, `Vérification` et `Import`. Cliquez sur `Téléchargez un modèle.` pour télécharger un modèle CSV que vous pouvez utiliser pour importer des lignes de Commande d'Achat.

Les données doivent être converties au format du modèle CSV fourni pour qu'Open mSupply puisse les traiter et les charger.

Lorsque vous êtes prêt, glissez-déposez le fichier CSV dans la fenêtre ou cliquez sur `Rechercher les fichiers` pour le sélectionner depuis votre ordinateur.

![](images-fr/po_download_template.png)

##### Erreurs d'import

Après le chargement de votre fichier CSV, vos données seront validées et affichées à l'étape `Vérification`. Si les données ne sont pas valides, un message d'erreur s'affichera et vous ne pourrez pas continuer : le bouton `Importer` reste désactivé.

![](images/po_upload_file.png)

Si vous chargez un fichier qui n'est pas au format CSV, le message `Fichier invalider` s'affiche immédiatement. D'autres erreurs courantes sont une valeur de prix ou un calcul qui donne un nombre invalide. Ces erreurs s'affichent dans la colonne `Message d'erreur`.

Vous pouvez utiliser le bouton `Exporter` en bas de la fenêtre pour télécharger un CSV incluant les messages d'erreur, afin de comprendre ce qui n'a pas fonctionné.

Une fois les erreurs corrigées, fermez la fenêtre avec `Annuler` et importez à nouveau le fichier corrigé.

Lorsqu'il n'y a pas d'erreurs, cliquez sur `Importer` pour ajouter les lignes à la Commande d'Achat.

![](images/po_upload_lines.png)

## Modifier une ligne d'une Commande d'Achat

Pour modifier une ligne, appuyez simplement dessus. Une fenêtre `Modifier article` s'affiche, avec les mêmes champs que la fenêtre `Ajouter un article`.

<div class="note">
La plupart des champs sont modifiables lorsque la Commande d'Achat est aux statuts <code>Créé</code> ou <code>Prêt pour validation</code>. À des statuts ultérieurs, différents champs sont disponibles.
</div>

| Champ                                          | Créé ou Prêt pour validation | Approuvé(e) | Envoyé |
| :--------------------------------------------- | :--------------------------: | :---------: | :----: |
| **Qté commandée (Cond.)**                      |              ✓               |             |        |
| **Unités / Cond.**                             |              ✓               |             |        |
| **Prix par conditionnement et remise article** |              ✓               |             |        |
| **Code article du fournisseur**                |              ✓               |             |        |
| **Fabricant**                                  |              ✓               |             |        |
| **Date de livraison demandée**                 |              ✓               |      ✓      |        |
| **Date de livraison prévue**                   |              ✓               |      ✓      |   ✓    |
| **Commentaire et note**                        |              ✓               |      ✓      |   ✓    |

Rien ne peut être modifié sur une ligne clôturée, ni une fois la Commande d'Achat <code>Finalisé</code>. Le statut de la ligne ne peut pas être modifié dans cette fenêtre : utilisez plutôt l'action <a href="#autres-actions-sur-les-lignes"><code>Fermé(e) à la réception</code></a>.

Lors de la modification d'une ligne, cliquez sur `Sauvegarder` pour enregistrer vos modifications, ou sur `Sauvegarder & Suivant` pour les enregistrer et ouvrir la ligne suivante.

<div class="note">
Lors de la modification d'une ligne de Commande d'Achat, vous ne pouvez pas changer l'article. Il faut supprimer la ligne et en créer une nouvelle.
</div>

### Supprimer une ligne de Commande d'Achat

1. Ouvrez la Commande d'Achat à modifier
2. Assurez-vous que le statut est `Créé` ou `Prêt pour validation`
3. Sélectionnez la ou les lignes à supprimer en cochant les cases à gauche
4. Cliquez sur le bouton `Supprimer` en bas de la page
5. Une fenêtre de confirmation vous demande de confirmer le nombre de lignes à supprimer. Cliquez sur `Supprimer` pour les supprimer.

![Supprimer une ligne de bon de commande](images-fr/po_delete_lines.png)

<div class="tip">
Vous pouvez supprimer plusieurs lignes à la fois. Vérifiez bien la sélection avant de lancer la suppression.
</div>

### Autres actions sur les lignes

Si vous avez sélectionné des lignes en cochant la case à gauche de la liste, plusieurs actions sont possibles. Elles ne concernent que les lignes sélectionnées.

| Action                    | Effet                                                                                                                                                                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supprimer                 | Comme décrit ci-dessus, supprime les lignes sélectionnées. Disponible uniquement lorsque la Commande d'Achat est au statut `Créé` ou `Prêt pour validation`                                                                                          |
| Fermé(e) à la réception   | Définit le `Statut de la ligne` à `Terminé` pour toutes les lignes sélectionnées, après confirmation. Plus aucun stock ne peut être reçu sur les lignes clôturées. Disponible uniquement lorsque la Commande d'Achat est au statut `Envoyé` |
| Désélectionner            | Efface les cases de sélection                                                                                                                                                                                                 |

## Onglets de la Commande d'Achat

Une Commande d'Achat comporte les onglets `Général` (ses lignes), `Livraison entrante`, `Détails`, `Documents`, `Champs personnalisés` et `Journal`.

### Livraison entrante

Cet onglet affiche les [Livraisons Entrantes Externes](/fr/docs/replenishment/inbound-shipments/external-inbound-shipments/) liées à cette Commande d'Achat, avec leur `Numéro`, `Fournisseur`, `Statut`, `Référence fournisseur` et leurs dates `Date de création` et `Reçu`. Vous pouvez appuyer sur une livraison pour l'ouvrir.

![Onglet marchandises reçues](images-fr/po_goods_received_tab.png)

### Détails

Des informations supplémentaires sur la Commande d'Achat peuvent être saisies ici. Les champs suivants sont modifiables :

- Officier d'autorisation 1
- Officier d'autorisation 2
- Instructions supplémentaires
- Agent du fournisseur
- Message d'en-tête
- Conditions de transport

![Onglet détails](images-fr/po_details_tab.png)

### Documents

L'onglet `Documents` affiche les documents téléchargés pour la Commande d'Achat, dans la liste `Documents téléversés` (`Nom de fichier`, `Téléversé par`, `Téléversé`, `Version` et `Taille`). Cliquez sur un nom de fichier pour l'ouvrir.

Pour ajouter un document, glissez-déposez-le dans la zone `Importer des documents` en haut de l'onglet, ou cliquez sur `Rechercher les fichiers` pour le sélectionner depuis votre ordinateur.

Les documents peuvent être ajoutés et supprimés jusqu'à ce que la Commande d'Achat soit `Envoyé`.

![Onglet documents](images-fr/po_documents_tab.png)
![Modal documents](images-fr/po_documents_modal.png)

### Journal

L'onglet `Journal` affiche le journal d'activité de cette Commande d'Achat.

Il enregistre toutes les actions des utilisateurs effectuées pour la Commande d'Achat via Open mSupply, avec leur `Date`, `Heure`, `Utilisateur`, `Evénement` et `Détails`.

![Onglet journal](images-fr/po_log_tab.png)
