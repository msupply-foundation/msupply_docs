+++
title = "Livraisons Entrantes Externes"
description = "Réception du stock de fournisseurs externes via des Commandes d'Achat."
date = 2026-04-10
updated = 2026-04-10
draft = false
weight = 44
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les Livraisons Entrantes Externes sont utilisées pour recevoir du stock de fournisseurs externes. Elles sont généralement basées sur une [Commande d'Achat](/docs/replenishment/purchase-orders/), mais vous pouvez également créer une _Livraison Entrante_ manuelle pour demander du stock à un fournisseur externe de la même façon que pour un fournisseur interne. Pour les détails sur les livraisons entrantes non liées à une commande d'achat, consultez la page <a href="/docs/replenishment/inbound-shipments">Livraisons Entrantes</a>.

Lorsqu'une Livraison Entrante Externe est liée à une Commande d'Achat, elle offre des fonctionnalités supplémentaires pour le suivi des livraisons, la gestion des devises étrangères et l'autorisation optionnelle des lignes individuelles avant la réception des articles.

## Consulter les Livraisons Entrantes Externes

Les Livraisons Entrantes Externes apparaissent aux côtés des Livraisons Entrantes régulières dans la liste des Livraisons Entrantes.

### Identifier les Livraisons Entrantes Externes

Dans la liste des _Livraisons Entrantes_, vous pouvez distinguer les _Livraisons Entrantes Externes_ des autres types par l'icône affichée à côté du nom du fournisseur :

- Une **icône de camion** indique une Livraison Entrante Externe (depuis une Commande d'Achat ou un fournisseur externe)
- Une **icône de maison** indique une livraison interne (depuis un autre dépôt de votre système mSupply)

## Créer une nouvelle Livraison Entrante Externe

Pour créer une Livraison Entrante Externe, vous avez besoin d'une Commande d'Achat existante au statut `Envoyé`.

1. Allez dans `Réapprovisionnement` > `Livraisons entrantes`
2. Cliquez sur la flèche déroulante à côté du bouton `Nouvelle livraison`
3. Sélectionnez `Nouvelle livraison externe`

![Bouton Nouvelle livraison externe](images-fr/eis_new_external_button.png)

### Sélectionner une Commande d'Achat

Une fenêtre `Associer une commande d'achat envoyée` apparaîtra affichant toutes les Commandes d'Achat au statut `Envoyé`. Vous pouvez affiner la liste avec les filtres `Fournisseur`, `Numéro de commande d'achat` et `Date d'envoi`. La liste affiche :

| Colonne                        | Description                                                                 |
| :----------------------------- | :-------------------------------------------------------------------------- |
| **Fournisseur**                | Nom du fournisseur                                                          |
| **Numéro de commande d'achat** | Numéro de la Commande d'Achat                                               |
| **Envoyé**                     | Date d'envoi de la Commande d'Achat                                         |
| **Référence**                  | Votre référence pour la Commande d'Achat                                    |
| Icône de commentaire           | Affichée si la Commande d'Achat a un commentaire ; survolez-la pour le lire |

Cliquez sur une Commande d'Achat dans la liste pour la sélectionner. Vous avez alors deux options :

- **Ajouter avec toutes les lignes de la commande d'achat** : crée la Livraison Entrante Externe et la remplit automatiquement avec toutes les lignes de la Commande d'Achat. C'est l'option recommandée dans la plupart des cas.
- **Lier sans les lignes** : crée une Livraison Entrante Externe vide liée à la Commande d'Achat. Vous pouvez ensuite ajouter des lignes manuellement.

Le fournisseur de la livraison est repris de la Commande d'Achat.

Une fois créée, la livraison s'ouvrira dans la vue détaillée avec le nom du fournisseur affiché dans le coin supérieur gauche et un statut `Créé`.

<div class="note">
Vous avez besoin de la permission <code>Ajouter/modifier des marchandises reçues</code> pour créer des Livraisons Entrantes Externes.
</div>

## Vue Détaillée de la Livraison Entrante Externe

La vue détaillée d'une Livraison Entrante Externe comporte trois onglets supplémentaires par rapport à une Livraison Entrante manuelle (`Financier`, `Coûts` et `Statut livraison`). Les onglets sont :

- **Détails** : la vue principale des lignes de la livraison
- **Financier** : informations de tarification ligne par ligne
- **Coûts** : taux de change, frais et totaux des coûts
- **Statut livraison** : suivi des livraisons par rapport à la Commande d'Achat
- **Frais de service** : autres frais sur la livraison, comme le transport (également présent sur les Livraisons Entrantes manuelles)
- **Documents** : chargement et gestion des documents liés
- **Champs personnalisés** : les éventuels champs personnalisés configurés pour les livraisons
- **Journal** : historique des modifications

### Onglet Détails

L'onglet Détails affiche les lignes de la livraison. Une colonne **Numéro de ligne de commande** indique à quelle ligne de la Commande d'Achat correspond chaque ligne de la livraison.

Les colonnes affichées incluent :

| Colonne                          | Description                                                       |
| :------------------------------- | :---------------------------------------------------------------- |
| **Code**                         | Code de l'article                                                 |
| **Nom**                          | Nom de l'article                                                  |
| **Numéro de ligne de commande**  | Le numéro de ligne de la Commande d'Achat liée                    |
| **Lot**                          | Numéro de lot                                                     |
| **Date d'expiration**            | Date d'expiration du lot                                          |
| **Emplacement**                  | Emplacement de stockage                                           |
| **Unité**                        | Unité de mesure                                                   |
| **Unités / Cond. reçu**          | Nombre d'unités par conditionnement                               |
| **Cond. Reçus**                  | Nombre de conditionnements reçus                                  |
| **Cond. expédiés**               | Nombre de conditionnements envoyés par le fournisseur             |
| **Ecart**                        | Différence entre les conditionnements expédiés et reçus           |
| **Statut de l'autorisation**     | Statut d'autorisation de la ligne (si l'autorisation est activée) |
| **Coût total**                   | Valeur totale de la ligne                                         |

D'autres colonnes, comme le statut VVM, les doses, le donateur et le fabricant, apparaissent selon les préférences de votre dépôt.

<div class="tip">
Vous pouvez afficher/masquer des colonnes en utilisant les options de colonnes en haut à droite du tableau.
</div>

### Onglet Financier

L'onglet Financier fournit une vue détaillée de la tarification pour chaque ligne. Cet onglet est uniquement disponible pour les Livraisons Entrantes Externes.

Les lignes sont triées par numéro de ligne de commande. Les en-têtes de colonnes indiquent la devise entre parenthèses, par exemple `Prix / cond. dans BC (AUD)`. Les colonnes incluent :

| Colonne                                   | Description                                                                           |
| :---------------------------------------- | :------------------------------------------------------------------------------------ |
| **Nom**                                   | Nom de l'article                                                                      |
| **Numéro de ligne de commande**           | Numéro de ligne de la Commande d'Achat                                                |
| **Cond. Reçus**                           | Nombre de conditionnements                                                            |
| **Unités / Cond. reçu**                   | Unités par conditionnement                                                            |
| **Unité**                                 | Unité de mesure                                                                       |
| **Prix commande d'achat avant remise**    | Prix par conditionnement sur la Commande d'Achat, avant toute remise (devise du BC)   |
| **Remise**                                | Pourcentage de remise sur la ligne de la Commande d'Achat                             |
| **Prix / cond. dans BC**                  | Prix par conditionnement après remise (devise du BC)                                  |
| **Coût / Cond.**                          | Prix de coût en devise locale (affiché si le BC est en devise étrangère)              |
| **Prix / Cond.**                          | Prix de vente par conditionnement en devise locale                                    |
| **Coût d'achat total (devise du BC)**     | Valeur totale de la ligne (affichée si le BC est en devise étrangère)                 |
| **Coût d'achat total (devise locale)**    | Valeur totale de la ligne en devise locale                                            |

Les colonnes de total de ligne affichent un total pour la livraison en bas du tableau.

### Onglet Coûts

L'onglet Coûts vous permet de gérer le taux de change et les frais supplémentaires de la livraison.

| Champ                                       | Description                                                                                                                 |
| :------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------- |
| **Monnaie BC**                              | La devise de la Commande d'Achat liée (lecture seule)                                                                       |
| **Taux de change**                          | Le nombre d'unités de devise locale pour une unité de devise du BC. Par exemple, un taux de 1,6 signifie 1 USD = 1,6 NZD |
| **Charges en monnaie du PO (A)**            | Frais supplémentaires (ex. transport) dans la devise de la Commande d'Achat                                                 |
| **Charges (A) convertis en monnaie locale** | Les frais (A) dans votre devise locale (lecture seule)                                                                      |
| **Charges (B) en monnaie locale**           | Frais supplémentaires dans votre devise locale                                                                              |

La section `Totaux` affiche la valeur totale des marchandises dans la devise du BC et en devise locale, le total des frais (A+B) et le pourcentage d'`Ajustement des coûts` appliqué aux lignes.

<div class="note">
Le taux de change ne peut être modifié que si la devise BC diffère de votre devise locale (sinon il vaut 1), et uniquement tant que la livraison est <code>Créé</code>, <code>Livré</code> ou <code>Reçu</code>. Les modifications sont enregistrées lorsque vous quittez le champ.
</div>

### Onglet Statut livraison

L'onglet Statut livraison fournit un aperçu de la quantité livrée de chaque article de la Commande d'Achat, par cette livraison et les livraisons précédentes. Cela permet de suivre les quantités restantes.

Toutes les quantités sont exprimées en unités.

| Colonne                    | Description                                       |
| :------------------------- | :------------------------------------------------ |
| **Code**                   | Code de l'article                                 |
| **Nom**                    | Nom de l'article                                  |
| **Livraisons précédentes** | Quantité livrée dans les livraisons précédentes   |
| **Cette livraison**        | Quantité sur cette livraison                      |
| **En transit**             | Quantité actuellement en transit                  |
| **Restant**                | Quantité encore à livrer                          |
| **Quantité BC**            | Quantité totale commandée sur la Commande d'Achat |

<div class="tip">
Les valeurs affichées dans l'onglet Statut livraison changent selon le statut de la livraison. Par exemple, une fois la livraison marquée comme `Livré`, les quantités passent de « En transit » à « Cette livraison ».
</div>

### Panneau d'informations

Comme pour les Livraisons Entrantes manuelles, vous pouvez ouvrir le panneau d'informations en cliquant sur le bouton `Plus` dans le coin supérieur droit. Voir [le panneau d'informations](/fr/docs/replenishment/inbound-shipments/inbound-shipments/#consulter-ou-modifier-le-panneau-d-informations) sur la page Livraisons Entrantes. La section `Documents annexes` contient un lien vers la Commande d'Achat associée.

## Séquence de statuts de la Livraison Entrante Externe

La séquence de statuts des Livraisons Entrantes Externes est la suivante :

| Statut       | Description                                                                 | Modifiable |
| :----------- | :-------------------------------------------------------------------------- | :--------: |
| **Créé**     | Statut initial lors de la création de la livraison                          |    Oui     |
| **Expédié**  | Les articles ont été expédiés et sont en transit                            |    Oui     |
| **Livré**    | Vous avez confirmé que les articles sont arrivés dans votre dépôt           |    Oui     |
| **Reçu**     | Les articles ont été inspectés et intégrés à votre inventaire               |    Oui     |
| **Vérifié**  | La vérification finale est terminée. La livraison ne peut plus être modifiée. |    Non     |

<div class="note">
Vous pouvez sauter des statuts si nécessaire. Par exemple, vous pouvez passer directement de <code>Créé</code> à <code>Livré</code> si les articles arrivent avant que vous ayez eu le temps d'enregistrer la livraison comme expédiée.
</div>

### Transitions de statut

Le bouton à menu `Confirmer` en bas à droite de l'écran vous permet d'avancer la livraison vers le statut suivant. Utilisez la flèche déroulante pour passer à un statut ultérieur.

| Confirmer...          | Statut actuel | Statut suivant |
| :-------------------- | :------------ | :------------- |
| **Confirmer Expédié** | Créé          | Expédié        |
| **Confirmer Livré**   | Expédié       | Livré          |
| **Confirmer Reçu**    | Livré         | Reçu           |
| **Confirmer Vérifié** | Reçu          | Vérifié        |

<div class="note">
La confirmation <b>Vérifié</b> nécessite la permission <code>Finaliser les marchandises reçues</code>.
</div>

### Case à cocher Bloqué

Située dans le coin inférieur gauche de l'écran, la case `Bloqué` empêche la livraison d'être mise à jour vers le statut suivant tant qu'elle est cochée.

## Ajouter des lignes à une Livraison Entrante Externe

### Lignes auto-remplies depuis une Commande d'Achat

Si vous avez sélectionné **Ajouter avec toutes les lignes** lors de la création de la livraison, les lignes seront automatiquement remplies depuis la Commande d'Achat avec les informations d'article, de quantité et de tarification.

### Ajouter des lignes manuellement

Vous pouvez également ajouter des lignes manuellement en cliquant sur le bouton `Ajouter un article`. Le processus est le même que pour une [Livraison Entrante](/fr/docs/replenishment/inbound-shipments/inbound-shipments/#ajouter-des-lignes-a-une-livraison-entrante) régulière, sauf qu'au lieu de rechercher un article, vous choisissez une ligne dans la liste déroulante `Commande d'achat`, qui ne propose que les lignes de la Commande d'Achat liée.

<div class="note">
<code>Ajouter à partir de la liste principale</code> n'est pas disponible sur une Livraison Entrante Externe liée à une Commande d'Achat : ses lignes proviennent de la commande.
</div>

### Modifier une ligne

Pour modifier une ligne, cliquez dessus pour ouvrir la fenêtre de modification. Vous pouvez ajuster :

- **Lot** et **Date d'expiration**
- **Unités / Cond. reçu** et **Cond. Reçus**
- **Tarification** (prix de coût et prix de vente par conditionnement) et **Emplacement**, dans la section `Tarifs et informations supplémentaires`
- **Statut de l'autorisation** (si l'autorisation des lignes est activée, voir ci-dessous)

### Supprimer des lignes

1. Sélectionnez les lignes en cochant la case à gauche de la liste
2. Cliquez sur `Supprimer` dans la barre de pied de page

<div class="note">
Les lignes ne peuvent être supprimées que si le statut de la livraison est inférieur à <code>Vérifié</code>.
</div>

### Autres actions sur les lignes

Lorsqu'une ou plusieurs lignes sont sélectionnées, les actions suivantes sont disponibles dans la barre de pied de page :

| Action                                 | Description                                                                 |
| :------------------------------------- | :-------------------------------------------------------------------------- |
| **Supprimer**                          | Supprime les lignes sélectionnées                                           |
| **Modifier l'emplacement**             | Déplace les lignes sélectionnées vers un emplacement de stockage            |
| **Programme / campagne**               | Associe les lignes sélectionnées à une campagne ou un programme             |
| **Mettre les quantités à 0**           | Met à zéro les quantités de conditionnements des lignes sélectionnées       |
| **Retourner les lignes sélectionnées** | Crée un retour fournisseur pour les lignes sélectionnées                    |
| **Approuver**                          | Définit le statut d'autorisation à `Approuvé` (si l'autorisation est activée) |
| **Rejeter**                            | Définit le statut d'autorisation à `Rejeté` (si l'autorisation est activée) |
| **En attente**                         | Remet le statut d'autorisation à `En attente` (si l'autorisation est activée) |

## Autorisation des lignes

Les Livraisons Entrantes Externes prennent en charge un flux de travail optionnel d'autorisation au niveau des lignes. Lorsqu'il est activé, les lignes individuelles doivent être approuvées ou rejetées avant que la livraison puisse être reçue.

### Activer l'autorisation des lignes

L'autorisation des lignes est contrôlée par la préférence de dépôt **Les lignes de livraison entrante externe doivent être autorisées**. Elle peut être activée dans [Gérer > Dépôts](/fr/docs/manage/facilities/#preferences-du-depot).

Lorsque cette préférence est activée :

- Les lignes ajoutées depuis une Commande d'Achat démarreront avec un statut d'autorisation `En attente`
- Une colonne **Statut de l'autorisation** apparaît dans la liste des lignes
- Le statut d'autorisation est également modifiable dans la fenêtre de modification de ligne

### Statuts d'autorisation

| Statut         | Description                                |
| :------------- | :----------------------------------------- |
| **En attente** | La ligne est en attente d'examen           |
| **Approuvé**   | La ligne a été approuvée et peut continuer |
| **Rejeté**     | La ligne a été rejetée                     |

### Autoriser les lignes

Pour modifier le statut d'autorisation d'une ligne, vous pouvez soit :

1. **Sélectionner des lignes** dans la liste et utiliser les boutons **Approuver**, **Rejeter** ou **En attente** dans la barre de pied de page
2. **Modifier une ligne** et changer le menu déroulant `Statut de l'autorisation` dans la fenêtre de modification

Sur une livraison liée à une Commande d'Achat, les boutons du pied de page ne sont plus disponibles une fois la livraison <code>Reçu</code> ou <code>Vérifié</code>.

<div class="note">
Passer le statut d'une ligne à <code>Approuvé</code> ou <code>Rejeté</code> nécessite la permission <code>Autoriser les marchandises reçues</code>. Les utilisateurs sans cette permission ne peuvent voir que le statut actuel.
</div>

### Impact sur les transitions de statut

Lorsque l'autorisation des lignes est activée, la livraison **ne peut pas être confirmée comme `Reçu` ou `Vérifié`** tant que des lignes sont encore en statut `En attente`. Toutes les lignes doivent être soit `Approuvé` soit `Rejeté` avant que la livraison puisse progresser.

## Recevoir du stock avec une Livraison Entrante Externe

La réception du stock suit les mêmes grandes étapes que pour une Livraison Entrante régulière :

### 1. Confirmer Expédié (optionnel)

Si vous savez que les articles ont été expédiés, vous pouvez confirmer la livraison comme `Expédié`. C'est optionnel : vous pouvez passer directement à `Livré`.

### 2. Confirmer Livré

Confirmez que les articles sont physiquement arrivés dans votre dépôt en cliquant sur `Confirmer Livré`.

<div class="note">
Les lignes non allouées avec 0 conditionnement seront automatiquement supprimées lors de la confirmation de livraison.
</div>

### 3. Confirmer Reçu

Après inspection des articles, confirmez la livraison comme `Reçu`. À ce stade :

- Les articles de la livraison sont ajoutés à votre stock en dépôt
- Les articles sont disponibles pour la distribution

<div class="note">
Si l'autorisation des lignes est activée, toutes les lignes doivent être en statut <code>Approuvé</code> ou <code>Rejeté</code> avant de pouvoir confirmer la livraison comme <code>Reçu</code>.
</div>

### 4. Confirmer Vérifié

La vérification est l'étape finale. Vérifiez que toutes les informations sont correctes :

- Numéros de lot et dates d'expiration
- Quantités et tailles de conditionnement
- Informations de tarification
- Emplacements de stockage

Une fois vérifiée :

- Le statut de la livraison est défini à `Vérifié`
- Les lignes de la livraison ne peuvent plus être modifiées
- La livraison ne peut pas être supprimée

## Permissions

Les Livraisons Entrantes Externes utilisent un ensemble de permissions distinct des Livraisons Entrantes régulières :

| Permission                               | Description                                                     |
| :--------------------------------------- | :-------------------------------------------------------------- |
| **Voir les marchandises reçues**         | Consulter les Livraisons Entrantes Externes                     |
| **Ajouter/modifier des marchandises reçues** | Créer, modifier et supprimer des Livraisons Entrantes Externes  |
| **Autoriser les marchandises reçues**    | Approuver ou rejeter des lignes (si l'autorisation est activée) |
| **Finaliser les marchandises reçues**    | Confirmer la livraison comme `Vérifié`                          |

Ces permissions peuvent être configurées pour chaque utilisateur dans le serveur central mSupply.

## Retourner du stock depuis une Livraison Entrante Externe

Vous pouvez retourner du stock reçu via une Livraison Entrante Externe en créant un [Retour fournisseur](/docs/replenishment/supplier-returns/). Le processus est le même que pour retourner du stock depuis une Livraison Entrante régulière :

1. Ouvrez la Livraison Entrante Externe
2. Assurez-vous que le statut est au moins `Livré`
3. Sélectionnez la ou les lignes à retourner
4. Cliquez sur `Retourner les lignes sélectionnées` dans la barre de pied de page
5. Suivez les instructions pour spécifier les quantités et les raisons

## Charger des documents

La Livraison Entrante Externe inclut un onglet `Documents` où vous pouvez charger et gérer les documents liés (bons de livraison, documents de transport, relevés de température). Il fonctionne de la même façon que pour une Livraison Entrante régulière : voir [Charger des documents](/fr/docs/replenishment/inbound-shipments/inbound-shipments/#charger-des-documents).
