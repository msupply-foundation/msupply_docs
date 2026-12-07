+++
title = "Livraisons Entrantes"
description = "Réception du stock des fournisseurs."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 4
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les Livraisons Entrantes peuvent être utilisées pour recevoir du stock des fournisseurs.

Si vous avez utilisé mSupply par le passé, vous connaissez peut-être ce concept sous le nom de **Facture fournisseur**.

Tous les biens reçus doivent être enregistrés dans mSupply soit en :

- Créant manuellement une Expédition Entrante
- Travaillant avec une Expédition Entrante créée automatiquement suite à un transfert de stock depuis un autre dépôt de votre système mSupply

## Consulter les Livraisons Entrantes

### Accéder au menu Livraisons Entrantes

![Accéder aux Livraisons Entrantes](images-fr/is_gotois.png)

Pour accéder au menu **Expédition Entrante** :

1. Allez dans le menu `Réapprovisionnement` dans le panneau de navigation
2. Cliquez sur `Livraison Entrante`

### Liste des Livraisons Entrantes

La première chose que vous voyez est une liste des Livraisons Entrantes existantes.

La liste affiche les colonnes suivantes :

| Colonne              | Description                                                                                                        |
| :------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **Fournisseur**      | Nom du fournisseur, avec la couleur de l'expédition et une icône indiquant s'il s'agit d'un dépôt ou d'un fournisseur externe |
| **Statut**           | Statut actuel de l'expédition                                                                                      |
| **#**                | Numéro de l'expédition                                                                                             |
| **Commande liée**    | La commande d'achat (BC) ou la commande interne (CI) à laquelle l'expédition est liée, le cas échéant              |
| **Date de création** | Date de création de l'expédition                                                                                   |
| **Livré**            | Date de livraison de l'expédition (masquée par défaut)                                                             |
| **Commentaire**      | Une icône indique si l'expédition a un commentaire                                                                 |
| **Référence**        | Contiendra le numéro de facture fournisseur si l'expédition a été créée automatiquement (masquée par défaut)       |
| **Coût total**       | Valeur totale de l'expédition (masquée par défaut)                                                                 |

Vous pouvez afficher les colonnes masquées, ou en masquer d'autres, avec le bouton `Modifier les colonnes` en haut du tableau.

<div class="note">
Les statuts existants continueront à s'afficher si vous avez déjà des Livraisons Entrantes dans votre système avant de configurer les statuts de facture pour votre dépôt.
</div>

La liste affiche un nombre fixe de livraisons par page. Si vous avez plus de livraisons, utilisez les contrôles de pagination en bas de la liste pour passer d'une page à l'autre. Pour modifier le nombre de lignes par page, ouvrez les `Paramètres` du tableau, en haut du tableau, et choisissez `Lignes par page`. Votre choix est mémorisé.

### Filtrer les Livraisons Entrantes

Vous pouvez filtrer la liste par fournisseur, numéro de facture, type (manuelle, à partir d'une commande interne ou à partir d'une commande d'achat), statut, référence, commande liée, date de création ou date de livraison.

![Filtre des Livraisons Entrantes](images-fr/is_filter.png)

Par exemple, pour filtrer par fournisseur, cliquez sur `Ajouter un filtre`, sélectionnez `Fournisseur` et commencez à saisir tout ou partie d'un nom de fournisseur. Toutes les livraisons pour ce fournisseur apparaîtront dans la liste.

![](images-fr/is_filter_list.png)

### Exporter les Livraisons Entrantes

La liste des Livraisons Entrantes peut être exportée en fichier CSV ou en fichier Excel. Cliquez sur la flèche du bouton `Exporter` (à droite, en haut de la page), choisissez `Exporter CSV` ou `Exporter Excel`, et le fichier sera téléchargé.

![Bouton d'export](images/export.png)

L'export inclut toutes les Livraisons Entrantes correspondant à vos filtres actuels, pas seulement la page actuelle.

### Supprimer une Expédition Entrante

Vous pouvez supprimer une expédition depuis la liste.

1. Sélectionnez l'expédition à supprimer en cochant la case à gauche. Vous pouvez en sélectionner plusieurs, voire toutes en utilisant la case principale dans les en-têtes.

2. Le pied de page `Actions` s'affichera en bas de l'écran. Cliquez sur `Supprimer`.

3. Cliquez sur `Supprimer` dans la fenêtre de confirmation. Les livraisons supprimées disparaissent de la liste.

<div class="note">
Une livraison vérifiée ne peut pas être supprimée. Si une livraison a déjà été reçue, la confirmation vous avertit que sa suppression retire aussi le stock qu'elle a ajouté. Si certaines des livraisons sélectionnées ne peuvent pas être supprimées, une fenêtre vous indique lesquelles.
</div>

## Créer une nouvelle Expédition Entrante manuelle

1. Allez dans `Réapprovisionnement` > `Expédition Entrante`
2. Appuyez sur le bouton `Nouvelle livraison`, dans le coin supérieur droit
3. Une nouvelle fenêtre `Fournisseurs` s'ouvre, vous invitant à sélectionner un fournisseur

### Sélectionner un fournisseur

1. Dans la fenêtre `Fournisseurs`, saisissez tout ou partie du nom d'un fournisseur dans le champ `Nom du fournisseur`, puis sélectionnez votre fournisseur dans la liste.

<div class="tip">
Vous pouvez savoir si un fournisseur utilise également Open mSupply dans son dépôt. Si c'est le cas, vous verrez une icône comme celle-ci <img src="images/is_msupplystoreicon.png" alt="Dépôt" style="width:auto"> à côté du code fournisseur.
</div>

<div class="imagetitle">
Dans l'exemple ci-dessous, nous recevons du stock de <b>Tamaki Central Medical Store</b>.
</div>

![](images-fr/is_select_supplier.png)

2. Une fois que vous avez sélectionné un fournisseur, votre Expédition Entrante est créée et ouverte. (Si votre dépôt peut lier des commandes internes, il peut d'abord vous être demandé d'en choisir une : voir [Lier une commande interne](#lier-une-commande-interne).)

<div class="imagetitle">
Si tout s'est bien passé, vous devriez voir le nom de votre fournisseur dans le coin supérieur gauche et le statut actuel devrait être <code>Nouvelle</code>.
</div>

![Nouvelle Expédition Entrante manuelle](images-fr/is_newinboundshipment.png)

### Modifier le nom du fournisseur

Si vous avez sélectionné le mauvais fournisseur, vous pouvez le changer dans le champ `Nom du fournisseur` en en sélectionnant un autre dans la liste déroulante :

![](images-fr/is_choose_supplier.png)

### Saisir une référence fournisseur

Une fois votre Expédition Entrante créée, vous pouvez saisir une référence fournisseur dans le champ `Référence`, s'ils en ont une (ex. BC#1234567)

### Consulter ou modifier le panneau d'informations

Le panneau d'informations vous permet de voir ou de modifier des informations sur l'Expédition Entrante. Il est divisé en plusieurs sections :

- Informations supplémentaires
- Documents annexes
- Frais et coûts
- Détails transport (uniquement pour les livraisons transférées depuis un autre dépôt)
- Actions

#### Comment ouvrir et fermer le panneau d'informations ?

Pour ouvrir le panneau, appuyez sur le bouton `Plus` dans le coin supérieur droit. Pour le fermer, utilisez le bouton de fermeture en haut à droite du panneau d'informations.

#### Informations supplémentaires

Dans cette section, vous pouvez : voir et modifier le donateur (si le suivi des donateurs est activé), voir qui a modifié l'Expédition Entrante en dernier et quand elle a été créée, voir et modifier la couleur de l'expédition, et rédiger ou modifier un commentaire.

#### Documents annexes

Dans cette section, vous pouvez voir d'autres documents de transaction liés à l'Expédition Entrante. Si votre expédition a été créée pour satisfaire une **Commande Interne**, ou si elle est liée à une **Commande d'Achat**, un lien vers cette commande apparaît dans cette section.

#### Frais et coûts

Dans cette section, vous verrez les totaux de l'expédition :

- **Coûts des articles** : le sous-total des articles de l'expédition, la taxe et le total. Vous pouvez modifier le taux de taxe (%) en cliquant sur l'icône crayon
- **Frais additionnels** : le total des éventuels frais de service
- **Devise** : la devise de l'expédition et son taux (voir [Devises étrangères](#devises-etrangeres) ci-dessous)
- **Montant total**

#### Frais de service

Vous pouvez ajouter des **Frais de service** (ex. `Frais de transport`). Pour ajouter des frais de service :

1. Ouvrez l'onglet `Frais de service` de l'Expédition Entrante, et appuyez sur le bouton `Ajouter un frais`. Une nouvelle fenêtre s'ouvre.
2. Appuyez sur `Ajouter un frais`. Une nouvelle ligne apparaît dans la liste.
3. **Nom :** sélectionnez un frais de service dans la liste déroulante.
4. **Commentaire :** vous pouvez ajouter un commentaire.
5. **Montant :** saisissez le montant du frais.
6. **Taxe :** saisissez un pourcentage de taxe.
7. **Total :** calculé automatiquement.
8. **Supprimer :** vous pouvez appuyer sur l'icône `Supprimer` pour effacer le frais.
9. Appuyez sur `Sauvegarder`.

#### Devises étrangères

Si votre dépôt émet en devises étrangères, suivez [ces instructions](https://docs.msupply.org.nz/other_stuff:currencies) dans la documentation du serveur central pour la configuration. Vous devrez également activer la préférence de dépôt `Dépôt : Peut émettre en devise étrangère`.

![Préférence du dépôt](../../../images/store-pref-issue-in-foreign-currencies.png)

![](images-fr/is_change_foreign_currency.png)
![Ligne avec tarification en devise étrangère](images-fr/is_line_with_foreign_currency.png)

<div class="tip">Voir la <a href="/docs/introduction/faq/#is-there-support-for-my-currency">question sur la prise en charge des devises</a> pour la liste des codes pris en charge</div>

#### Détails transport

Cette section est affichée pour les livraisons transférées depuis un autre dépôt. Vous pouvez y voir le mode d'expédition, la date de livraison estimée et le numéro de référence de transport (ex. un numéro de réservation ou de suivi).

#### Actions

1. **Supprimer :** appuyez sur le bouton `Supprimer` pour supprimer la livraison
2. **Faire une copie :** crée une copie de la livraison
3. **Copier vers le presse-papier** : appuyez sur le bouton `Copier vers le presse-papier` pour copier les détails de la livraison dans le presse-papiers.

### Séquence de statuts de l'Expédition Entrante

La séquence de statuts est située dans le coin inférieur gauche de l'écran.

Le statut actuel est mis en surbrillance en orange, les statuts passés apparaissent en noir et les statuts suivants en gris.

<figure>
    <img src="images/is_statussequence1.png" alt="Séquence de statuts de l'Expédition Entrante (Reçue)" style="width:100%">
    <figcaption align="center">Séquence de statuts : le statut actuel est <code>Réceptionnée</code>.</figcaption>
</figure>

Il y a 6 statuts pour les Livraisons Entrantes :

| Statut       | Description                                                                                                                   | mSupply | Modifiable |
| :----------- | ----------------------------------------------------------------------------------------------------------------------------- | :-----: | :--------: |
| **Nouvelle** | Premier statut lors de la création d'une nouvelle Livraison Entrante manuelle                                                 |   nw    |            |
| **Prélevée** | Le fournisseur a confirmé que la livraison est prélevée et prête à être envoyée (uniquement pour les livraisons automatiques) |   nw    |            |
| **Expédiée** | La livraison a été envoyée et les articles sont en transit (uniquement pour les livraisons automatiques)                      |   nw    |            |
| **Livrée**   | Lorsque vous confirmez que la livraison a été livrée.                                                                         |   sg    |     ✓      |
| **Reçue**    | Lorsque vous confirmez que la livraison a été validée. Les articles font maintenant partie de votre inventaire.               |   cn    |     ✓      |
| **Vérifiée** | Lorsque vous avez vérifié la Livraison Entrante                                                                               |   fn    |            |

Vous avez probablement remarqué que deux statuts s'appliquent uniquement aux livraisons créées automatiquement. Si c'est le cas, vous verrez un message en haut de la page :

![Message expédition automatique](images-fr/is_message_automatic.png)

Ce message s'affiche différemment si le statut est `Livrée` ou `Vérifiée` :

![Message expédition automatique : livrée](images-fr/is_message_automatic_delivered.png)

Si vous avez créé une Expédition Entrante manuellement, le message suivant s'affiche :

![Message expédition manuelle](images-fr/is_message_manual.png)

<figure align="center">
    <img src="images/is_statussequence2.png" alt="Séquence de statuts Expédition Entrante (Nouvelle et manuelle)" style="width:60%">
    <figcaption align="center">Séquence de statuts : le statut actuel est <code>Nouvelle</code>.</figcaption>
</figure>

Si vous survolez la séquence de statuts, une fenêtre `Historique des statuts` apparaît avec les dates de chaque changement de statut.

<div class="imagetitle">
L'historique des statuts d'une expédition manuelle
</div>

![Statut entrante : survol 1](images-fr/is_statussequence_hover1.png)

<div class="imagetitle">
L'historique des statuts d'une expédition automatique
</div>

![Statut entrante : survol](images-fr/is_statussequence_hover2.png)

### Case à cocher En attente

Située dans le coin inférieur gauche, à gauche de la séquence de statuts.

Cocher la case `Bloqué` empêche l'Expédition Entrante d'être mise à jour vers le statut suivant. Une confirmation vous est demandée lorsque vous cochez ou décochez la case.

![Case à cocher En attente](../../../images/holdcheckbox.png)

### Bouton Confirmer

Pour revenir à la liste des Livraisons Entrantes, utilisez le fil d'Ariane en haut de l'écran ou le menu de navigation.

Le bouton `Confirmer` met à jour le statut de l'expédition. Lors de la gestion d'une Expédition Entrante, vous pouvez la confirmer comme Livrée, Reçue ou Vérifiée.

| Confirmer...          | Statut actuel                 | Statut suivant |
| :-------------------- | :---------------------------- | :------------- |
| **Confirmer Livré**   | Nouvelle (manuelle), Expédiée | Livrée         |
| **Confirmer Reçu**    | Livrée                        | Reçue          |
| **Confirmer Vérifié** | Reçue                         | Vérifiée       |

Vous n'avez pas à suivre la séquence dans l'ordre. Vous pouvez choisir de passer directement à `Confirmer Vérifié` par exemple.

![](images-fr/is_skipstatus.png)

## Ajouter des lignes à une Expédition Entrante

Pour ajouter une ligne, appuyez sur le bouton `Ajouter un article` dans le coin supérieur droit.

Une nouvelle fenêtre `Ajouter un article` s'ouvre.

![Expédition entrante : bouton ajouter un article](images-fr/is_additem_button.png)

### Sélectionner un article

En haut de la fenêtre `Ajouter un article`, vous pouvez rechercher un article par la liste, par nom ou par code.

Une fois votre article mis en surbrillance, appuyez sur son nom ou sur `Entrée`.

![Liste Ajouter un article](../../../images/adding-an-item-all-fr.png)
![Ajouter un article par nom](../../../images/adding-an-item-name-fr.png)
![Ajouter un article par code](../../../images/adding-an-item-code-fr.png)

### Détails du lot

Chaque lot que vous recevez est affiché sous forme de carte. En haut de la carte, saisissez le numéro de **Lot**. Laissez-le vide si l'article n'est pas géré par numéro de lot.

Dans la carte, vous pouvez mettre à jour les champs suivants :

1. **Cond. Reçus** : le nombre de conditionnements que vous recevez
2. **Cond. expédiés** : le nombre de conditionnements envoyés par le fournisseur (en lecture seule sur les livraisons transférées depuis un autre dépôt)
3. **Ecart** : la différence entre les conditionnements expédiés et les conditionnements reçus
4. **Unités / Cond. reçu** : le nombre d'unités par conditionnement (par défaut : 1)
5. **Unités / Cond. expédié** : la taille de conditionnement envoyée par le fournisseur
6. **Date d'expiration** : la date d'expiration du lot. Laissez vide si non applicable
7. **Emplacement** : un emplacement de stockage pour le lot

<div class="note">Si vous passez la fenêtre en vue tableau, le nombre d'unités reçues est également affiché, avec un intitulé remplacé par le nom de l'unité définie pour cet article. Par exemple, si l'unité est « Comprimé », l'intitulé affichera « Comprimé reçu(e)s ».</div>

Si vous enregistrez un lot sans numéro de lot ou sans date d'expiration, il vous est demandé si vous souhaitez les saisir ou continuer sans.

**Colonnes vaccins supplémentaires**

La carte du lot affichera des champs supplémentaires lorsque certaines préférences sont activées dans [Gérer > Dépôts](/docs/manage/facilities/#editing-store-preferences).

Avec la préférence `Afficher les vaccins en doses` :

1. **Doses / Unité** : le nombre de doses par unité.
2. **Doses reçues** : le nombre de doses reçues.

![Colonnes doses](images-fr/is_doses_columns.png)

Avec la préférence `Gérer le statut VVM pour le stock` :

8. **Statut PCV** : le statut VVM actuel pour le lot.

![Colonne statut VVM](images-fr/is_vvm_status_column.png)

#### Ajouter des lots

Si vous recevez plusieurs numéros de lot pour le même article, appuyez sur le bouton `Ajouter un lot` en haut de la fenêtre. Chaque lot a sa propre carte, avec des boutons pour copier ou supprimer le lot.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous recevons 2 numéros de lot pour le même article avec des tailles de conditionnement différentes.
</div>

![Quantités Ajouter un article](images-fr/is_additem_quantities.png)

### Tarifs et informations supplémentaires

Chaque carte de lot comporte une section `Tarifs et informations supplémentaires`. Cliquez dessus pour la déplier. Dans les champs de tarification, vous pouvez mettre à jour les éléments suivants (tous optionnels) :

- **Coût / Cond.** : prix d'achat par conditionnement (valeur par défaut : 0)
- **Prix / Cond.** : prix de vente par conditionnement (valeur par défaut : 0)
- **Coût d'achat total** (lecture seule) : valeur d'achat totale pour le lot (`[Cond. Reçus] x [Coût / Cond.]`)

<div class="imagetitle">
Dans l'exemple ci-dessous, la section de tarification d'un lot est dépliée.
</div>

![Tarification Ajouter un article](images-fr/is_additem_pricing.png)

#### Tarification sur les livraisons transférées

Lorsqu'une Livraison Entrante est un transfert (résultat d'une Livraison Sortante depuis un autre dépôt), la tarification peut déjà être calculée. La logique suivante est utilisée pour déterminer le prix de vente :

1. Si un `prix de vente par défaut par conditionnement` est défini pour l'article dans le dépôt récepteur, ce prix est toujours utilisé.
2. Si l'article a une `marge` définie, cette marge est ajoutée au prix de coût. La priorité entre marge article et marge fournisseur est déterminée par la [Préférence globale](/docs/manage/global-preferences/) `La marge article prime sur la marge fournisseur`.
3. Si ni prix de vente par défaut ni marge ne sont définis, le prix de vente de la ligne entrante sera identique à celui de la ligne sortante.

### Informations supplémentaires

La section `Tarifs et informations supplémentaires` comporte également les champs suivants :

- **Donneur** : un donateur, si le suivi des donateurs est configuré.
- **Programme** et **Campagne** : associez la ligne de stock à une campagne ou un programme.
- **Date de fabrication**
- **Variante d'article** et **Fabricant** : si des [Variantes d'Articles](/docs/catalogue/items/#item-variants) sont configurées, vous pouvez voir et modifier le fabricant.
- **Volume / Cond. (m³)**
- **Note** : champ de texte libre pour un commentaire.

### Confirmer l'article et les quantités

Lorsque vous avez terminé, vous pouvez ajouter la nouvelle ligne en appuyant sur :

- `Sauvegarder` (ou `Alt`+`S`) si vous ne souhaitez pas ajouter d'autre ligne
- `Sauvegarder & Suivant` (ou `Entrée`) si vous avez d'autres lignes à créer

Sinon, appuyez sur `Annuler` (ou `Échap`) pour ne pas enregistrer vos modifications.

## Ajouter des lignes via une liste maîtresse

Appuyez sur la flèche à côté du bouton `Ajouter un article` (coin supérieur droit) et sélectionnez `Ajouter à partir de la liste principale`.

<div class="note">
Cette option sera désactivée si le statut de l'Expédition Entrante est autre que <strong>Nouvelle</strong>, ou si l'expédition est liée à une commande d'achat.
</div>

![Bouton Ajouter un article](images-fr/is_add_from_master_list_button.png)

Une nouvelle fenêtre `Ajouter à partir de la liste principale` s'ouvre. Sélectionnez la liste voulue dans le champ `Liste maîtresse` (si vous en avez), puis cliquez sur `Ajouter`.

![Bouton Ajouter un article](../../../images/add-item-master-lists-fr.png)

Des lignes de remplacement seront ajoutées à votre expédition avec une quantité de conditionnements reçus à zéro, sans lot, date d'expiration ni emplacement.

![Bouton Ajouter un article](images-fr/is-after-master-list.png)

## Modifier une ligne d'Expédition Entrante

Pour modifier une ligne, appuyez simplement dessus. La même fenêtre que pour `Ajouter un article` s'ouvre, sauf que l'article est déjà choisi et ne peut pas être modifié.

### Modifier une ligne

<div class="note">
Vous pouvez modifier une ligne d'expédition si l'expédition a un statut inférieur à <code>Vérifiée</code>.
</div>

### Supprimer une ligne

1. Ouvrez l'Expédition Entrante à modifier
2. Assurez-vous que le statut n'est pas encore `VÉRIFIÉE`
3. Sélectionnez la ou les lignes à supprimer en cochant les cases à gauche
4. Cliquez sur le bouton `Supprimer` en bas de la page.
5. Cliquez sur `Supprimer` dans la fenêtre de confirmation.

![Supprimer une ligne d'expédition entrante](images-fr/is_delete_lines.png)

### Autres actions sur les lignes

| Action                             | Effet                                                                                                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supprimer                          | Supprime les lignes sélectionnées                                                                                                                    |
| Mettre les quantités à 0           | Définit la valeur `Cond. Reçus` à zéro pour toutes les lignes sélectionnées                                                                          |
| Modifier l'emplacement             | Ouvre une fenêtre pour choisir un emplacement de stockage pour toutes les lignes sélectionnées                                                       |
| Programme / campagne               | Ouvre une fenêtre pour choisir un programme et une campagne à associer à toutes les lignes sélectionnées                                             |
| Retourner les lignes sélectionnées | Ouvre une fenêtre pour retourner tout ou partie des lignes sélectionnées. Disponible uniquement si le statut de la livraison est `Reçu` ou ultérieur |
| Désélectionner                     | Efface les cases de sélection                                                                                                                        |

## Télécharger des documents

Vous pouvez avoir des documents liés que vous souhaitez télécharger avec une Expédition Entrante (bons de livraison, documents de transport, relevés de température, etc.).

L'Expédition Entrante inclut un onglet `Documents`. Depuis cet onglet, glissez-déposez des fichiers sur la zone de téléchargement, ou cliquez sur `Rechercher les fichiers` et sélectionnez les fichiers à télécharger :

![Onglet et bouton Télécharger un document](images-fr/is_upload_document.png)

Les documents chargés sont listés sous la zone de téléchargement. Cliquez sur le nom d'un fichier pour l'ouvrir ou le télécharger, ou cliquez sur l'icône de corbeille pour le supprimer :

![Télécharger ou supprimer un document](images-fr/is_download_delete_document.png)

## Recevoir du stock avec une Expédition Entrante

### Confirmer la livraison de l'expédition

Que votre Expédition Entrante soit **manuelle** ou **automatique**, la première étape pour recevoir les articles est de confirmer la livraison.

À ce stade, vous n'avez pas à vérifier si les quantités ou d'autres informations sont correctes — vous reconnaissez simplement que vous avez reçu les articles de votre fournisseur.

Pour confirmer qu'une Expédition Entrante a été livrée, cliquez sur le bouton `Confirmer Livrée`.

Une fois cela fait :

- Le statut de l'expédition est maintenant `LIVRÉE`

<div class="note">
Dans le cas d'une Expédition Entrante <b>automatique</b>, vous ne pouvez pas confirmer la livraison tant que le fournisseur n'a pas confirmé l'expédition. En d'autres termes, le statut de votre expédition doit être <code>EXPÉDIÉE</code> avant que vous puissiez confirmer la réception des articles.
</div>

<div class="note">
Les lignes non allouées avec 0 conditionnement seront automatiquement supprimées lors de la confirmation de livraison.
</div>

### Réceptionner les articles

Une fois l'expédition marquée comme `LIVRÉE`, les articles peuvent être inspectés physiquement pour confirmer que les bons articles et les bonnes quantités ont été livrés.

Une fois que vous avez inspecté les articles, confirmez l'expédition comme `RÉCEPTIONNÉE` en appuyant sur `Confirmer Réceptionnée`.

Une fois cela fait :

- Le statut de l'expédition est maintenant `RÉCEPTIONNÉE`
- Les articles sont ajoutés à votre stock en dépôt et sont disponibles pour la distribution

### Vérifier votre Expédition Entrante

La vérification est la dernière étape pour recevoir des articles dans mSupply. À ce stade, vous pouvez vérifier :

- Les numéros de lot et leurs dates d'expiration
- La quantité de conditionnements et la taille de conditionnement
- Les informations de tarification : prix de coût et de vente
- L'emplacement de stockage des articles reçus

Une fois toutes les informations capturées ou vérifiées, confirmez l'expédition comme `VÉRIFIÉE` en appuyant sur `Confirmer Vérifiée`.

Une fois cela fait :

- Le statut de l'expédition est maintenant `VÉRIFIÉE`
- Vous ne pouvez plus modifier les lignes
- Vous ne pouvez plus supprimer l'expédition

## Retourner du stock depuis une Expédition Entrante

Parfois, vous devrez peut-être retourner du stock reçu via une Expédition Entrante. Vous pouvez le faire en créant un [Retour fournisseur](../supplier-returns).

1. Ouvrez l'Expédition Entrante pour laquelle vous souhaitez retourner du stock
2. Assurez-vous que le statut est au moins `LIVRÉE`
3. Sélectionnez la ou les lignes à retourner en cochant les cases à gauche
4. Cliquez sur le bouton `Retourner les lignes sélectionnées` en bas de la page.

![Traiter le retour d'une ligne d'expédition entrante](images-fr/return-inbound-shipment-line.png)

#### Sélectionner la quantité à retourner

Une fenêtre `Sélection article(s)` s'ouvrira avec chaque ligne sélectionnée. Au-dessus de la liste, elle affiche le fournisseur auquel le stock est retourné, ainsi qu'un champ `Référence fournisseur` modifiable :

|               Colonne               | Description                                                                                             |
| :---------------------------------: | :------------------------------------------------------------------------------------------------------ |
|              **Code**               | Code de l'article                                                                                       |
|               **Nom**               | Nom de l'article                                                                                        |
|               **Lot**               | Numéro de lot                                                                                           |
|           **Expiration**            | Date d'expiration du lot (format : MM/AAAA)                                                             |
|              **Unité**              | Unité de l'article                                                                                      |
|          **Unités / Cond.**         | Nombre d'unités par conditionnement                                                                     |
| **Quantité disponible pour retour** | Nombre de conditionnements disponibles, c'est-à-dire non déjà alloués à d'autres livraisons ou retours. |
|             **Bloqué**              | Indique si le lot est bloqué                                                                            |
|      **Quantité à retourner**       | Nombre de conditionnements à retourner                                                                  |

![](images-fr/is_return_select_quantity.png)

Les valeurs `Quantité à retourner` seront initialement à `0` : vous pouvez les ajuster pour retourner tout ou partie du stock disponible.

#### Avertissements

Si vous oubliez de saisir une quantité à retourner, vous verrez l'avertissement _« Veuillez ajouter des quantités à retourner avant de procéder à l'étape suivante »_.

![](images-fr/is_selectquantity_warning.png)

#### Fournir des raisons

Une fois satisfait de vos quantités, cliquez sur `Étape suivante`. La liste sera filtrée pour n'inclure que les lots pour lesquels vous avez fourni une quantité de retour. Vous pouvez fournir une raison et un commentaire supplémentaire pour chaque lot.

![](images-fr/is_return_lines.png)

#### Confirmer

Lorsque vous êtes satisfait des quantités et des raisons, vous pouvez appuyer sur :

- le bouton `Sauvegarder`. Un Retour fournisseur sera créé et vous serez redirigé pour le consulter.
- le bouton `Retour`, pour revenir à l'étape `Sélectionner la quantité`.

## Consulter une Expédition Entrante

Lors de la consultation d'une expédition spécifique, chaque lot de l'expédition est listé séparément.

Si vous n'avez pas assez d'espace sur votre écran, vous avez la possibilité de masquer certaines colonnes. Cliquez sur le bouton `Modifier les colonnes` en haut du tableau.

![Masquer les colonnes](images/is_show_hide_columns.png)

## Suivre le stock par donateur

Vous pouvez suivre le stock par donateur dans tout le système. Un donateur peut être lié à une expédition entrante et vous pouvez également spécifier le donateur pour chaque ligne.

Pour commencer, activez la [Préférence globale](/docs/manage/global-preferences/) `Permettre le suivi du stock par donateur`. Puis configurez des donateurs dans le serveur central mSupply.

Une fois la préférence activée et des donateurs configurés, ouvrez le [panneau d'informations](#consulter-ou-modifier-le-panneau-d-informations) de votre expédition entrante. Cliquez sur l'icône crayon pour afficher la fenêtre `Donneur` :

![Modifier le donateur](images-fr/edit_donor.png)

Lors de la sélection d'un donateur, vous avez la possibilité de spécifier comment cela affectera les lignes de l'expédition :

- `Attribuer à toutes les lignes` : le donateur sélectionné est lié à chaque ligne
- `Mettre à jour les lignes qui ont déjà un donneur` : remplace le donateur existant si assigné
- `Attribuer uniquement aux lignes sans donneur` : uniquement les lignes sans donateur seront liées
- `Appliquer uniquement aux nouvelles lignes` : les lignes existantes ne sont pas modifiées

Cliquez sur `Sauvegarder` pour appliquer le donateur.

Lors de la modification d'une ligne, la section `Tarifs et informations supplémentaires` de chaque lot aura une sélection `Donneur` si la préférence est activée :

![Donateur par ligne](images-fr/edit_line_donor.png)

## Lier une commande interne

Si la [préférence du dépôt](/docs/settings/configuration/#store-preferences) `Peut lier manuellement une réquisition à une facture fournisseur` est activée, il est possible de lier une expédition entrante créée manuellement à une commande interne.

### Comment lier une commande interne

Cliquez sur le bouton `Nouvelle livraison` pour créer une nouvelle expédition entrante manuelle et sélectionnez un fournisseur. Avec la préférence activée, si ce dépôt a des commandes internes pour le fournisseur sélectionné, une fenêtre `Lien Commande Interne` les affiche.

<div class="note">Seules les commandes au statut <i>Envoyée</i> sont affichées dans la liste</div>

![Sélectionner une commande interne](images-fr/linked_internal_orders.png)

Depuis cette fenêtre, vous pouvez :

- Cliquer sur **Annuler** pour arrêter la création de l'expédition entrante
- Cliquer sur **Suivant** pour continuer sans lier de commande interne
- Cliquer sur l'une des commandes internes dans le tableau : cela liera la commande à la nouvelle expédition entrante

### Travailler avec une expédition liée

Un lien vers la commande interne est affiché dans la section _Documents annexes_ du panneau d'informations :

![Lien Documents liés](images-fr/linked_related_docs.png)

Une fois l'expédition et la commande liées, vous pouvez ajouter des lignes depuis la commande interne à l'expédition. Cliquez sur la flèche à côté du bouton **Ajouter un article** :

![Ajouter depuis la commande interne](images-fr/linked_add_from_order.png)

Cliquez sur l'option **Ajouter depuis la commande interne**.

Une fenêtre `Ajouter des lignes à partir de la commande interne` affiche toutes les lignes d'articles de la commande interne, avec la quantité demandée. Cochez les lignes à ajouter à l'expédition.

<div class="tip">Vous pouvez cliquer sur la case principale pour sélectionner ou désélectionner toutes les lignes</div>

![Ajouter des lignes depuis la commande interne](images-fr/linked_add_lines.png)

Cliquez sur le bouton **Sélectionner** pour ajouter les lignes à l'expédition.
