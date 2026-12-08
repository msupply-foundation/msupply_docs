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

Si vous avez utilisé mSupply par le passé, vous connaissez peut-être ce concept sous le nom de **Facture fournisseur** plutôt que Livraison Entrante.

Tous les biens reçus doivent être enregistrés dans mSupply soit en :

- Créant manuellement une Livraison Entrante (Livraison Entrante manuelle)
- Travaillant avec une Livraison Entrante créée automatiquement suite à un transfert de stock depuis un autre dépôt de votre système mSupply

## Consulter les Livraisons Entrantes

### Accéder au menu Livraisons Entrantes

![Accéder aux Livraisons Entrantes](images-fr/is_gotois.png)

Pour accéder au menu **Livraisons Entrantes** :

1. Allez dans le menu `Réapprovisionnement` dans le panneau de navigation
2. Cliquez sur `Livraisons entrantes`

### Liste des Livraisons Entrantes

La première chose que vous voyez est une liste des Livraisons Entrantes existantes.

La liste des Livraisons Entrantes affiche les colonnes suivantes :

| Colonne              | Description                                                                                                                  |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Fournisseur**      | Nom du fournisseur, avec la couleur de la livraison et une icône indiquant s'il s'agit d'un dépôt ou d'un fournisseur externe |
| **Statut**           | Statut actuel de la livraison                                                                                                |
| **#**                | Numéro de la livraison                                                                                                       |
| **Commande liée**    | La commande d'achat (BC) ou la commande interne (CI) à laquelle la livraison est liée, le cas échéant                        |
| **Date de création** | Date de création de la livraison                                                                                             |
| **Livré**            | Date de livraison (masquée par défaut)                                                                                       |
| **Commentaire**      | Une icône indique si la livraison a un commentaire                                                                           |
| **Référence**        | Contiendra le numéro de facture fournisseur si la livraison a été créée automatiquement (masquée par défaut)                 |
| **Coût total**       | Valeur totale de la livraison (masquée par défaut)                                                                           |

Vous pouvez afficher les colonnes masquées, ou en masquer d'autres, avec le bouton `Modifier les colonnes` en haut du tableau.

<div class="note">
Les statuts existants continueront à s'afficher si vous avez déjà des Livraisons Entrantes dans votre système avant de configurer les statuts de facture pour votre dépôt.
</div>

La liste affiche un nombre fixe de livraisons par page. Si vous avez plus de livraisons, utilisez les contrôles de pagination en bas de la liste pour passer d'une page à l'autre. Pour modifier le nombre de lignes par page, ouvrez les `Paramètres` du tableau, en haut du tableau, et choisissez `Lignes par page`. Votre choix est mémorisé.

### Filtrer les Livraisons Entrantes

Vous pouvez filtrer la liste des livraisons par fournisseur, numéro de facture, type (manuelle, à partir d'une commande interne ou à partir d'une commande d'achat), statut, référence, commande liée, date de création ou date de livraison. Cela peut être utile si vous recherchez une livraison en particulier !

![Filtre des Livraisons Entrantes](images-fr/is_filter.png)

Par exemple, pour filtrer par fournisseur, cliquez sur `Ajouter un filtre`, sélectionnez `Fournisseur` et commencez à saisir tout ou partie d'un nom de fournisseur. Toutes les livraisons de ce fournisseur apparaîtront dans la liste.

![](images-fr/is_filter_list.png)

### Exporter les Livraisons Entrantes

La liste des Livraisons Entrantes peut être exportée en fichier CSV (valeurs séparées par des virgules) ou en fichier Excel. Cliquez sur la flèche du bouton `Exporter` (à droite, en haut de la page), choisissez `Exporter CSV` ou `Exporter Excel`, et le fichier sera téléchargé.

![Bouton d'export](images/export.png)

L'export inclut toutes les Livraisons Entrantes correspondant à vos filtres actuels, pas seulement la page actuelle.

### Supprimer une Livraison Entrante

Vous pouvez supprimer une livraison depuis la liste des Livraisons Entrantes.

1. Sélectionnez la livraison à supprimer en cochant la case à gauche de la liste. Vous pouvez sélectionner plusieurs livraisons à supprimer, voire toutes en utilisant la case principale dans les en-têtes de la liste.

2. Le pied de page `Actions` s'affiche en bas de l'écran lorsqu'une livraison est sélectionnée. Il indique le nombre de livraisons sélectionnées et les actions possibles. Cliquez sur `Supprimer`.

3. Cliquez sur `Supprimer` dans la fenêtre de confirmation. Les livraisons supprimées disparaissent de la liste.

<div class="note">
Une livraison vérifiée ne peut pas être supprimée. Si une livraison a déjà été reçue, la confirmation vous avertit que sa suppression retire aussi le stock qu'elle a ajouté. Si certaines des livraisons sélectionnées ne peuvent pas être supprimées, une fenêtre vous indique lesquelles.
</div>

### Copier une Livraison Entrante

Si vous recevez régulièrement des livraisons similaires du même fournisseur, vous pouvez faire une copie d'une livraison existante au lieu d'en créer une nouvelle à partir de zéro.

Vous pouvez le faire depuis deux endroits :

- **Depuis la liste :** sélectionnez une **seule** livraison en cochant la case à gauche, puis cliquez sur `Faire une copie` dans le pied de page `Actions` en bas de l'écran.
- **Depuis une livraison ouverte :** cliquez sur `Faire une copie` dans le panneau d'informations à droite.

<div class="note">Vous ne pouvez copier qu'<b>une</b> livraison à la fois. Si vous en sélectionnez plusieurs dans la liste, le bouton <code>Faire une copie</code> est désactivé. Vous devez également avoir la permission de modifier les Livraisons Entrantes.</div>

Une confirmation s'affiche, par exemple _« Cela créera une copie de la livraison n°15 de Central Medical Stores. »_ Cliquez sur `Faire une copie` : une nouvelle livraison est créée et ouverte pour vous.

La copie est toujours créée comme une toute nouvelle livraison au statut `Créé`, afin que vous puissiez la vérifier et la modifier avant de la recevoir. Les éléments suivants sont repris de la livraison d'origine :

- le **fournisseur**, et la référence fournisseur
- le **commentaire** (précédé d'un préfixe indiquant son origine, par exemple _« Copied from shipment #15 (...) »_, toujours en anglais)
- les détails de transport, les frais, la taxe et la devise
- les **lignes** : chaque article, avec son lot, sa date d'expiration, sa taille de conditionnement, sa quantité, ses prix et son emplacement

Les éléments suivants ne sont **pas** repris, afin que la copie se comporte comme une nouvelle livraison :

- le statut (la copie commence toujours à `Créé`) et toutes les dates d'origine
- le numéro de facture (un nouveau numéro est généré)
- le réglage `Bloqué` (la copie n'est pas bloquée)
- tout lien vers une commande d'achat ou vers la livraison d'origine

<div class="warning">Si un article de la livraison d'origine n'est plus dans votre catalogue, il ne peut pas être copié. La livraison est tout de même créée, et un message vous indique combien de lignes ont été ignorées, par exemple <i>« 2 lignes ont été ignorées car leurs articles ne figurent plus dans le catalogue. »</i></div>

## Créer une nouvelle Livraison Entrante manuelle

1. Allez dans `Réapprovisionnement` > `Livraisons entrantes`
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

2. Une fois que vous avez sélectionné un fournisseur, votre Livraison Entrante est créée et ouverte. (Si votre dépôt peut lier des commandes internes, il peut d'abord vous être demandé d'en choisir une : voir [Lier une commande interne](#lier-une-commande-interne).)

<div class="imagetitle">
Si tout s'est bien passé, vous devriez voir le nom de votre fournisseur dans le coin supérieur gauche et le statut actuel devrait être <code>Créé</code>.
</div>

![Nouvelle Livraison Entrante manuelle](images-fr/is_newinboundshipment.png)

### Modifier le nom du fournisseur

Si vous avez sélectionné le mauvais fournisseur, vous pouvez le changer dans le champ `Nom du fournisseur` en en sélectionnant un autre dans la liste déroulante :

![](images-fr/is_choose_supplier.png)

### Saisir une référence fournisseur

Une fois votre Livraison Entrante créée, vous pouvez saisir une référence fournisseur dans le champ `Référence`, s'il en a une (ex. BC#1234567)

### Consulter ou modifier le panneau d'informations

Le panneau d'informations vous permet de voir ou de modifier des informations sur la Livraison Entrante. Il est divisé en plusieurs sections :

- Informations supplémentaires
- Documents annexes
- Frais et coûts
- Détails transport (uniquement pour les livraisons transférées depuis un autre dépôt)
- Actions

<div class="omsupdate">
Nous prévoyons d'ajouter d'autres sections à l'avenir, au fur et à mesure qu'Open mSupply évolue.
</div>

#### Comment ouvrir et fermer le panneau d'informations ?

Pour ouvrir le panneau d'informations, appuyez sur le bouton `Plus`, situé dans le coin supérieur droit de la vue de la Livraison Entrante.

Vous pouvez le fermer avec le bouton de fermeture en haut à droite du panneau d'informations.

#### Informations supplémentaires

Dans la section **Informations supplémentaires**, vous pouvez :

- Voir et modifier le donateur (si le [suivi par donateur](#suivre-le-stock-par-donateur) est activé)
- Voir qui a modifié la Livraison Entrante en dernier, et quand elle a été créée
- Voir et modifier la couleur de la Livraison Entrante. Pour modifier la couleur, appuyez sur le cercle coloré et sélectionnez une couleur dans la fenêtre qui s'affiche
- Rédiger ou modifier un commentaire

#### Documents annexes

Dans la section **Documents annexes**, vous pouvez voir d'autres documents de transaction liés à la Livraison Entrante.

Si votre Livraison Entrante a été créée pour satisfaire une **Commande Interne**, ou si elle est liée à une **Commande d'Achat**, un lien vers cette commande apparaît dans cette section.

À l'avenir, nous inclurons également d'autres documents comme les relevés de température, les documents de transport ou les bons de préparation.

#### Frais et coûts

Dans cette section, vous verrez les totaux de la livraison :

- **Coûts des articles** : le sous-total des articles de la livraison, la taxe et le total. Vous pouvez modifier le taux de taxe (%) en cliquant sur l'icône crayon
- **Frais additionnels** : le total des éventuels frais de service
- **Devise** : la devise de la livraison et son taux (voir [Devises étrangères](#devises-etrangeres) ci-dessous)
- **Montant total**

#### Frais de service

Vous pouvez ajouter des **Frais de service** si vous souhaitez ajouter d'autres frais, comme des `Frais de transport`. Remarque : les frais de service doivent figurer dans votre liste maîtresse pour pouvoir être utilisés. Pour ajouter des frais de service :

1. Ouvrez l'onglet `Frais de service` de la Livraison Entrante, et appuyez sur le bouton `Ajouter un frais`. Une nouvelle fenêtre s'ouvre.
2. Appuyez sur le bouton `Ajouter un frais` de la nouvelle fenêtre. Une nouvelle ligne apparaît dans la liste des frais. Vous pouvez appuyer sur `Annuler` si vous ne souhaitez rien ajouter.
3. **Nom :** sélectionnez un frais de service dans la liste déroulante. La liste des frais disponibles peut être personnalisée : contactez votre administrateur.
4. **Commentaire :** vous pouvez ajouter un commentaire pour donner plus de détails sur le nouveau frais
5. **Montant :** saisissez le montant du frais
6. **Taxe :** saisissez un pourcentage de taxe pour le frais
7. **Total :** le champ total est calculé automatiquement à partir du montant et du pourcentage de taxe
8. **Supprimer :** vous pouvez appuyer sur l'icône `Supprimer` pour supprimer le frais
9. Appuyez sur `Sauvegarder`

#### Devises étrangères

Si votre dépôt émet en devises étrangères, suivez [ces instructions](https://docs.msupply.org.nz/other_stuff:currencies) dans la documentation du serveur central pour la configuration. Vous devrez également activer la préférence de dépôt `Dépôt : Peut émettre en devise étrangère`. Cette préférence est compatible avec Open mSupply `v1.7.0+`.

![Préférence du dépôt](../../../images/store-pref-issue-in-foreign-currencies.png)

L'icône crayon à côté de `Devise`, dans la section `Frais et coûts` du panneau d'informations, devient active une fois les instructions ci-dessus suivies, et uniquement si le fournisseur n'est pas un dépôt. Cliquez sur cette icône et choisissez la devise de la livraison. Le taux de change peut également être modifié si vous et le fournisseur avez convenu d'un taux différent.
![](images-fr/is_change_foreign_currency.png)

Le panneau d'informations affiche alors également le `Total en devises`. Vous pouvez aussi voir les prix en devise étrangère dans le détail des lignes : dans la section `Tarifs et informations supplémentaires` d'une ligne, le `Coût / Cond.` et le `Coût d'achat total` sont également affichés dans la devise étrangère, avec le code de la devise entre parenthèses (par exemple `Coût d'achat total (AUD)`).

![Ligne avec tarification en devise étrangère](images-fr/is_line_with_foreign_currency.png)

<div class="tip">Voir la <a href="/fr/docs/introduction/faq/#est-ce-que-ma-monnaie-locale-est-supportee-dans-le-logiciel">question sur la prise en charge des devises</a> pour la liste des codes pris en charge</div>

#### Détails transport

Cette section est affichée pour les livraisons transférées depuis un autre dépôt. Vous pouvez y voir le mode d'expédition, la date de livraison estimée et le numéro de référence de transport (ex. un numéro de réservation ou de suivi).

#### Actions

1. **Supprimer :** vous pouvez appuyer sur le bouton `Supprimer` pour supprimer la livraison
2. **Faire une copie :** voir [Copier une Livraison Entrante](#copier-une-livraison-entrante)
3. **Copier vers le presse-papier** : vous pouvez appuyer sur le bouton `Copier vers le presse-papier` pour copier les détails de la livraison dans le presse-papiers.

### Séquence de statuts de la Livraison Entrante

La séquence de statuts est située dans le coin inférieur gauche de l'écran de la Livraison Entrante.

Le statut actuel est mis en surbrillance en orange, les statuts passés apparaissent en noir et les statuts suivants en gris.

<figure>
    <img src="images/is_statussequence1.png" alt="Séquence de statuts de la Livraison Entrante (Reçu)" style="width:100%">
    <figcaption align="center">Séquence de statuts : le statut actuel est <code>Reçu</code>.</figcaption>
</figure>

Il y a 6 statuts pour les Livraisons Entrantes (même si vous pouvez en voir moins, selon le type de livraison) :

| Statut       | Description                                                                                                                         | mSupply | Modifiable |
| :----------- | ----------------------------------------------------------------------------------------------------------------------------------- | :-----: | :--------: |
| **Créé**     | Premier statut lors de la création d'une nouvelle Livraison Entrante manuelle                                                       |   nw    |            |
| **Prélevé**  | Le fournisseur a confirmé que la livraison est prélevée et prête à être expédiée (uniquement pour les livraisons créées automatiquement) |   nw    |            |
| **Expédié**  | La livraison a été expédiée et les articles sont en transit (uniquement pour les livraisons créées automatiquement)                 |   nw    |            |
| **Livré**    | Lorsque vous confirmez que la livraison est arrivée.                                                                                |   sg    |     ✓      |
| **Reçu**     | Lorsque vous confirmez que la livraison a été validée. Les articles font maintenant partie de votre inventaire.                     |   cn    |     ✓      |
| **Vérifié**  | Lorsque vous avez vérifié la Livraison Entrante                                                                                     |   fn    |            |

<div class="note">
Si vous avez limité les statuts disponibles dans les préférences de votre dépôt, les statuts se rabattent sur le statut disponible précédent.
</div>

Vous avez probablement remarqué que deux des statuts s'appliquent uniquement aux livraisons créées automatiquement. Celles-ci sont créées par le système lorsqu'un autre dépôt du système crée une Livraison Sortante pour livrer du stock à votre dépôt. Si c'est le cas, vous verrez un message en haut de la page :

![Message livraison automatique](images-fr/is_message_automatic.png)

Notez que ce message s'affiche différemment si le statut est `Livré` ou `Vérifié` :

![Message livraison automatique : livré](images-fr/is_message_automatic_delivered.png)

Si, en revanche, vous avez créé une Livraison Entrante manuellement, le message suivant s'affiche :

![Message livraison manuelle](images-fr/is_message_manual.png)

et vous verrez que la barre de statuts ne comporte que les statuts qui s'appliquent à ce type de livraison.

<figure align="center">
    <img src="images/is_statussequence2.png" alt="Séquence de statuts de la Livraison Entrante (Créé et manuelle)" style="width:60%">
    <figcaption align="center">Séquence de statuts : le statut actuel est <code>Créé</code>.</figcaption>
</figure>

Si vous survolez la séquence de statuts, une fenêtre `Historique des statuts` apparaît. Vous pouvez y voir la date à laquelle la livraison est passée d'un statut à un autre.

<div class="imagetitle">
L'historique des statuts d'une livraison manuelle
</div>

![Statut entrant : survol 2](images-fr/is_statussequence_hover1.png)

<div class="imagetitle">
L'historique des statuts d'une livraison automatique
</div>

![Statut entrant : survol](images-fr/is_statussequence_hover2.png)

### Case à cocher Bloqué

Située dans le coin inférieur gauche, à gauche de la séquence de statuts.

Cocher la case `Bloqué` empêche la Livraison Entrante d'être mise à jour vers le statut suivant. Une confirmation vous est demandée lorsque vous cochez ou décochez la case.

![Case à cocher Bloqué](../../../images/holdcheckbox-fr.png)

### Bouton Confirmer

Pour revenir à la liste des Livraisons Entrantes, utilisez le fil d'Ariane en haut de l'écran ou le menu de navigation.

Le bouton `Confirmer` permet de mettre à jour le statut d'une livraison. Le statut que vous pouvez confirmer dépend du statut actuel de la livraison et suit la séquence ci-dessous.

Lors de la gestion d'une Livraison Entrante, vous pouvez la confirmer comme `Livré`, `Reçu` ou `Vérifié`.

| Confirmer...          | Statut actuel             | Statut suivant |
| :-------------------- | :------------------------ | :------------- |
| **Confirmer Livré**   | Créé (manuelle), Expédié  | Livré          |
| **Confirmer Reçu**    | Livré                     | Reçu           |
| **Confirmer Vérifié** | Reçu                      | Vérifié        |

Vous n'êtes pas obligé de faire passer une livraison au statut suivant de la séquence. Vous pouvez choisir d'en sauter certains pour passer directement à `Confirmer Vérifié`, par exemple.

Comme illustré ci-dessous, appuyez sur la flèche vers le bas du bouton `Confirmer` et sélectionnez le statut vers lequel vous souhaitez faire passer la livraison. Seuls les statuts accessibles sont proposés.

![](images-fr/is_skipstatus.png)

## Ajouter des lignes à une Livraison Entrante

Pour ajouter une ligne, appuyez sur le bouton `Ajouter un article` situé dans le coin supérieur droit de votre écran.

Une nouvelle fenêtre `Ajouter un article` s'ouvre.

![Livraison entrante : bouton Ajouter un article](images-fr/is_additem_button.png)

### Sélectionner un article

En haut de la fenêtre `Ajouter un article`, vous pouvez rechercher un article :

- En parcourant la liste des articles disponibles
- ou en saisissant tout ou partie du nom d'un article
- ou en saisissant tout ou partie du code d'un article

Une fois votre article mis en surbrillance, appuyez sur son nom ou sur `Entrée`.

![Liste Ajouter un article](../../../images/adding-an-item-all-fr.png)
![Ajouter un article par nom](../../../images/adding-an-item-name-fr.png)
![Ajouter un article par code](../../../images/adding-an-item-code-fr.png)

Si vous utilisez le client de bureau ou l'application Android, vous pouvez également utiliser la [lecture de codes-barres](../barcode-scanning) pour ajouter des articles en scannant le code-barres du produit.

### Détails du lot

Chaque lot que vous recevez est affiché sous forme de carte. En haut de la carte, saisissez le numéro de **Lot**. Laissez-le vide si l'article n'est pas géré par numéro de lot.

Dans la carte, vous pouvez mettre à jour les champs suivants :

1. **Cond. Reçus** : le nombre de conditionnements que vous recevez
2. **Cond. expédiés** : le nombre de conditionnements envoyés par le fournisseur (en lecture seule sur les livraisons transférées depuis un autre dépôt)
3. **Ecart** : la différence entre les conditionnements expédiés et les conditionnements reçus
4. **Unités / Cond. reçu** : le nombre d'unités par conditionnement (par défaut, la taille de conditionnement est 1)
5. **Unités / Cond. expédié** : la taille de conditionnement envoyée par le fournisseur
6. **Date d'expiration** : la date d'expiration du lot. Laissez vide si non applicable
7. **Emplacement** : un emplacement de stockage pour le lot (voir [Emplacement](#emplacement) ci-dessous)

<div class="note">Si vous passez la fenêtre en vue tableau, le nombre d'unités reçues est également affiché, avec un intitulé remplacé par le nom de l'unité définie pour cet article. Par exemple, si l'unité est « Comprimé », l'intitulé affichera « Comprimé reçu(e)s ».</div>

Si vous enregistrez un lot sans numéro de lot ou sans date d'expiration, il vous est demandé si vous souhaitez les saisir ou continuer sans.

**Colonnes vaccins supplémentaires**

La carte du lot affiche des champs supplémentaires lorsque certaines préférences sont activées. Ces préférences se règlent dans [Gérer > Dépôts](/fr/docs/manage/facilities/#preferences-du-depot).

Les champs supplémentaires disponibles avec la préférence `Afficher les vaccins en doses` activée sont :

1. **Doses / Unité** : le nombre de doses par unité.
2. **Doses reçues** : le nombre de doses que vous recevez. Il peut être saisi manuellement ou calculé à partir de Taille de conditionnement x Conditionnements x Doses

![Colonnes doses](images-fr/is_doses_columns.png)

Le champ supplémentaire disponible avec la préférence `Gérer le statut VVM pour le stock` activée est :

8. **Statut PCV** : le statut VVM (pastille de contrôle du vaccin) actuel du lot.

![Colonne statut VVM](images-fr/is_vvm_status_column.png)

<div class="note">
Les statuts VVM doivent également être configurés dans mSupply en ajoutant un statut à la <a href="https://docs.msupply.org.nz/cold_chain_equipment:configure">liste des pastilles de contrôle des vaccins</a>.
</div>

La sélection d'un statut VVM dans une Livraison Entrante génère un journal de statut VVM. Un journal est enregistré par lot pour la Livraison Entrante (au statut de livraison `Livré`). Les journaux peuvent être consultés et modifiés en sélectionnant l'article dans `Stock` puis l'onglet `Historique des statuts`.

#### Ajouter des lots

Si vous recevez plusieurs numéros de lot pour le même article, vous pouvez appuyer sur le bouton `Ajouter un lot` en haut de la fenêtre. Chaque lot a sa propre carte, avec des boutons pour copier ou supprimer le lot.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous recevons 2 numéros de lot pour le même article avec des tailles de conditionnement différentes.
</div>

![Quantités Ajouter un article](images-fr/is_additem_quantities.png)

### Tarifs et informations supplémentaires

Chaque carte de lot comporte une section `Tarifs et informations supplémentaires`. Cliquez dessus pour la déplier. Dans les champs de tarification, vous pouvez mettre à jour les éléments suivants (tous optionnels) :

- **Coût / Cond.** : le prix d'achat par conditionnement de l'article (valeur par défaut : 0)
- **Prix / Cond.** : le prix de vente par conditionnement de l'article (valeur par défaut : 0)
- **Coût d'achat total** (lecture seule) : la valeur d'achat totale du lot (`[Cond. Reçus] x [Coût / Cond.]`)

<div class="imagetitle">
Dans l'exemple ci-dessous, la section de tarification d'un lot est dépliée.
</div>

![Tarification Ajouter un article](images-fr/is_additem_pricing.png)

<div class="tip">Les champs <code>Unités / Cond. reçu</code> et <code>Prix / Cond.</code> prennent par défaut les valeurs indiquées comme <a href="https://docs.msupply.org.nz/items:item_basics:tab_storage?s%5B%5D=preferred&s%5B%5D=pack&s%5B%5D=size#preferred_pack_size">Taille de conditionnement préférée</a> et <a href="https://docs.msupply.org.nz/items:item_basics:tab_general#default_sell_price_of_preferred_pack_size">Prix de vente par défaut de la taille de conditionnement préférée</a> si elles ont été renseignées pour l'article.</div>

#### Tarification sur les livraisons transférées

Lorsqu'une Livraison Entrante est un transfert (résultat d'une Livraison Sortante depuis un autre dépôt), la tarification du stock entrant peut déjà être calculée. Cette tarification peut être configurée de plusieurs façons.

La logique suivante est utilisée pour déterminer le prix de vente sur les factures de transfert entrantes :

1. Si un `prix de vente par défaut par conditionnement` est défini pour l'article dans le dépôt récepteur, ce prix est toujours utilisé. Si la taille de conditionnement de la ligne de facture entrante diffère de celle du prix de vente par défaut, le prix est ajusté en conséquence.

2. Si l'article a plutôt une `marge` définie, cette marge est ajoutée au prix de coût (le prix de vente de la facture sortante). Cette marge peut être :

- Une marge pour l'article (configurée dans les paramètres de l'article pour le dépôt récepteur dans mSupply)
- Une marge pour les articles reçus de ce fournisseur (définie sur le dépôt du fournisseur dans mSupply)

  La marge prioritaire est déterminée par la [Préférence globale](/docs/manage/global-preferences/) `La marge article prime sur la marge fournisseur`. Si cette préférence est activée, la marge de l'article est utilisée ; sinon, c'est la marge du fournisseur. Si une seule de ces marges est définie, elle est utilisée quel que soit le réglage de la préférence globale.

3. Si ni prix de vente par défaut ni marge ne sont définis, le prix de vente de la ligne de facture entrante sera identique à celui de la ligne de facture sortante.

Ces prix calculés sont modifiables lors de la réception de la Livraison Entrante, jusqu'à ce qu'elle soit vérifiée.

### Informations supplémentaires

La section `Tarifs et informations supplémentaires` comporte également les champs suivants :

- **Donneur** : un donateur, si le suivi des donateurs est configuré. Voir [Suivre le stock par donateur](#suivre-le-stock-par-donateur) pour plus de détails.
- **Programme** et **Campagne** : si une campagne est configurée (voir [Campagnes](/docs/manage/campaigns/)) ou si l'article fait partie d'un programme visible dans ce dépôt, vous pouvez associer la ligne de stock à une campagne ou à un programme.
- **Date de fabrication**
- **Variante d'article** et **Fabricant** : si des [Variantes d'Articles](/fr/docs/catalogue/items/#variantes-d-articles) sont configurées, vous pouvez voir et modifier le fabricant de chaque ligne. Si une variante d'article est sélectionnée, le fabricant est automatiquement repris de la variante. Sinon, vous pouvez saisir un fabricant manuellement.
- **Volume / Cond. (m³)**
- **Note** : un champ de texte libre qui peut servir à ajouter un commentaire sur la ligne de livraison.

#### Emplacement

Sélectionnez simplement un emplacement de stockage dans le champ `Emplacement` de la carte du lot.

![Ajouter un article : emplacement](images-fr/is_additem_location.png)

<div class="note">
Vous ne connaissez pas encore l'emplacement de stockage ? Vous n'êtes pas obligé de le saisir tout de suite. Vous pouvez mettre à jour l'emplacement de stockage à tout moment tant que vous n'avez pas confirmé la vérification.
</div>

### Confirmer l'article et les quantités

Lorsque vous avez terminé, vous pouvez ajouter la nouvelle ligne en appuyant sur :

- `Sauvegarder` (ou `Alt`+`S`) si vous ne souhaitez pas ajouter d'autre ligne à votre livraison
- `Sauvegarder & Suivant` (ou `Entrée`) si vous avez d'autres lignes à créer

Sinon, vous pouvez appuyer sur `Annuler` (ou `Échap`) et vos modifications ne seront pas enregistrées.

## Ajouter des lignes à une Livraison Entrante via une liste maîtresse

Appuyez sur la flèche à côté du bouton `Ajouter un article` (coin supérieur droit) et sélectionnez `Ajouter à partir de la liste principale`.

<div class="note">
Cette option sera désactivée si le statut de la Livraison Entrante est autre que <strong>Créé</strong>, ou si la livraison est liée à une commande d'achat.
</div>

![Bouton Ajouter à partir de la liste principale](images-fr/is_add_from_master_list_button.png)

Une nouvelle fenêtre `Ajouter à partir de la liste principale` s'ouvre. Sélectionnez la liste voulue dans le champ `Liste maîtresse` (si vous en avez), puis cliquez sur `Ajouter`.

![Sélection d'une liste maîtresse](../../../images/add-item-master-lists-fr.png)

Des lignes provisoires sont alors ajoutées à votre livraison, qui ressemblera à ceci :

![Livraison après ajout depuis une liste maîtresse](images-fr/is-after-master-list.png)

Les lignes importées ont un nombre de conditionnements reçus à zéro, sans lot, date d'expiration ni emplacement. Vous pouvez suivre les étapes de modification de ces lignes décrites ci-dessus.

## Modifier une ligne de Livraison Entrante

Pour modifier une ligne de Livraison Entrante, appuyez simplement dessus. La même fenêtre que pour `Ajouter un article` s'ouvre, sauf que l'article est déjà choisi et ne peut pas être modifié.

### Modifier une ligne de livraison

<div class="note">
Vous pouvez modifier une ligne de livraison si la livraison a un statut inférieur à <code>Vérifié</code>.
</div>

1. Ouvrez la Livraison Entrante que vous souhaitez modifier
2. Appuyez sur la ligne à modifier. Une fenêtre identique à `Ajouter un article` s'affiche. À ce stade, vous pouvez modifier n'importe quel détail du lot, par exemple le nombre de conditionnements reçus

<div class="note">
Lors de la modification d'une ligne de livraison, vous ne pouvez pas changer l'article. Il faut supprimer la ligne et en créer une nouvelle.
</div>

### Supprimer une ligne de livraison

1. Ouvrez la Livraison Entrante que vous souhaitez modifier
2. Assurez-vous que le statut n'est pas encore `Vérifié`
3. Sélectionnez la ou les lignes à supprimer en cochant la ou les cases à gauche de la liste
4. Cliquez sur le bouton `Supprimer` qui apparaît en bas de la page.
5. Cliquez sur `Supprimer` dans la fenêtre de confirmation.

![Supprimer une ligne de livraison entrante](images-fr/is_delete_lines.png)

<div class="tip">
Vous pouvez supprimer plusieurs lignes à la fois. Vérifiez bien la sélection avant de lancer la suppression.
</div>

### Autres actions sur les lignes

Si vous avez sélectionné des lignes en cochant la case à gauche de la liste, plusieurs actions sont possibles. Elles ne concernent que les lignes sélectionnées.

| Action                             | Effet                                                                                                                                                     |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supprimer                          | Comme décrit ci-dessus, supprime la ou les lignes sélectionnées                                                                                           |
| Mettre les quantités à 0           | Met à zéro la valeur `Cond. Reçus` de toutes les lignes sélectionnées                                                                                     |
| Modifier l'emplacement             | Ouvre une fenêtre qui permet de choisir un emplacement de stockage pour toutes les lignes sélectionnées                                                  |
| Programme / campagne               | Ouvre une fenêtre qui permet de choisir un programme et une campagne. Ils seront associés à toutes les lignes sélectionnées                              |
| Retourner les lignes sélectionnées | Ouvre une fenêtre qui permet de retourner tout ou partie des lignes sélectionnées. Possible uniquement si le statut de la livraison est `Reçu` ou ultérieur |
| Désélectionner                     | Décoche les cases de sélection                                                                                                                            |

## Charger des documents

Vous pouvez avoir des documents liés que vous souhaitez charger et conserver avec une Livraison Entrante : bons de livraison, documents de transport, relevés de température, etc.

La vue de la Livraison Entrante comporte un onglet `Documents`. Depuis cet onglet, glissez-déposez des fichiers sur la zone de chargement, ou cliquez sur `Rechercher les fichiers` et sélectionnez les fichiers à charger :

![Onglet et bouton de chargement de document](images-fr/is_upload_document.png)

Les documents chargés sont listés sous la zone de chargement. Cliquez sur le nom d'un fichier pour l'ouvrir ou le télécharger, ou cliquez sur l'icône de corbeille pour le supprimer :

![Télécharger ou supprimer un document](images-fr/is_download_delete_document.png)

## Recevoir du stock avec une Livraison Entrante

### Confirmer la livraison

Que votre Livraison Entrante soit **manuelle** ou **automatique**, la première étape pour recevoir les articles est de confirmer la livraison.

À ce stade, vous n'avez pas à vérifier si les quantités ou d'autres informations sont correctes : vous reconnaissez simplement que vous avez reçu les articles de votre fournisseur.

Pour confirmer qu'une Livraison Entrante est arrivée, cliquez sur le bouton `Confirmer Livré`.

Une fois cela fait :

- Le statut de la livraison est maintenant `Livré`

<div class="note">
Dans le cas d'une Livraison Entrante <b>automatique</b>, vous ne pouvez pas confirmer la livraison tant que le fournisseur n'a pas confirmé l'expédition. En d'autres termes, le statut de votre livraison doit être <code>Expédié</code> avant que vous puissiez confirmer la réception des articles.
</div>

<div class="note">
Les lignes non allouées avec 0 conditionnement seront automatiquement supprimées lors de la confirmation de livraison.
</div>

### Réceptionner les articles de la Livraison Entrante

Une fois la livraison marquée comme `Livré`, les articles peuvent être inspectés physiquement pour confirmer que les bons articles et les bonnes quantités ont été livrés.

Une fois que vous avez inspecté les articles de la livraison, vous pouvez la confirmer comme `Reçu` en appuyant sur le bouton `Confirmer Reçu`.

Une fois cela fait :

- Le statut de la livraison est maintenant `Reçu`
- Les articles de la livraison sont ajoutés à votre stock disponible et peuvent être distribués

<div class="note">Si un lot a été distribué (par exemple s'il fait partie d'une Livraison Sortante), vous ne pouvez plus en modifier les détails. Il est conseillé de contrôler le stock entrant et d'ajuster les détails de la livraison dès que possible après son arrivée.</div>

### Vérifier votre Livraison Entrante

La vérification est la dernière étape de la réception des articles dans mSupply. À ce stade, vous pouvez contrôler ce que vous avez reçu et vous assurer que les informations dans mSupply sont correctes.

Vous pouvez vérifier les informations suivantes :

- Les numéros de lot et leurs dates d'expiration
- La quantité de conditionnements et la taille de conditionnement
- Les informations de tarification : prix de coût et de vente

Vous pouvez également indiquer où les articles reçus doivent être stockés, dans le champ `Emplacement` de chaque lot.

Une fois toutes les informations saisies ou vérifiées, vous pouvez confirmer la livraison comme `Vérifié` en appuyant sur le bouton `Confirmer Vérifié`.

Une fois cela fait :

- Le statut de la livraison est maintenant `Vérifié`
- Vous ne pouvez plus modifier les lignes de la livraison

## Retourner du stock depuis une Livraison Entrante

Parfois, vous devrez peut-être retourner du stock reçu via une Livraison Entrante. Vous pouvez le faire en créant un [Retour fournisseur](/fr/docs/replenishment/supplier-returns/).

1. Ouvrez la Livraison Entrante pour laquelle vous souhaitez retourner tout ou partie du stock
2. Assurez-vous que le statut est au moins `Livré`
3. Sélectionnez la ou les lignes à retourner en cochant la ou les cases à gauche de la liste
4. Cliquez sur le bouton `Retourner les lignes sélectionnées` qui apparaît en bas de la page.

![Retourner une ligne de livraison entrante](images-fr/return-inbound-shipment-line.png)

#### Sélectionner la quantité à retourner

Une fenêtre `Sélection article(s)` s'ouvre, avec chaque ligne que vous avez choisi de retourner. Au-dessus de la liste, elle affiche le fournisseur auquel le stock est retourné, ainsi qu'un champ `Référence fournisseur` modifiable :

|         Colonne          | Description                                                                                                                                                                                  |
| :----------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|         **Code**         | Code de l'article                                                                                                                                                                            |
|         **Nom**          | Nom de l'article                                                                                                                                                                             |
|         **Lot**          | Numéro de lot. Il désigne les produits fabriqués lors d'un même cycle de production.                                                                                                         |
|  **Date d'expiration**   | Date d'expiration du lot (format : MM/AAAA)                                                                                                                                                  |
|        **Unité**         | Unité de l'article                                                                                                                                                                           |
|    **Unités / Cond.**    | Nombre d'unités par conditionnement                                                                                                                                                          |
|  **Cond. utilisables**   | Nombre de conditionnements disponibles, c'est-à-dire non déjà alloués à d'autres livraisons ou retours : cette quantité peut donc être inférieure à la quantité reçue dans la Livraison Entrante. |
|        **Bloqué**        | Indique si le lot est bloqué                                                                                                                                                                 |
|  **Cond. à retourner**   | Nombre de conditionnements à retourner                                                                                                                                                       |

![Sélection de la quantité à retourner](images-fr/is_return_select_quantity.png)

Les valeurs `Cond. à retourner` sont initialement à `0` : vous pouvez les ajuster pour retourner tout ou partie du stock disponible.

#### Avertissements

Si vous oubliez de saisir une quantité à retourner pour l'ensemble des lots et cliquez sur `Étape suivante`, vous verrez l'avertissement _« Veuillez ajouter des quantités à retourner avant de procéder à l'étape suivante »_. Vous devez saisir une quantité à retourner pour au moins un lot. Vous pouvez cliquer sur `Annuler` si vous ne souhaitez plus retourner ce stock.
![Avertissement de quantité à retourner](images-fr/is_selectquantity_warning.png)

#### Fournir des raisons

Une fois satisfait de vos quantités à retourner, vous pouvez cliquer sur `Étape suivante`. La liste des lots est filtrée pour n'inclure que les lots pour lesquels vous avez indiqué une quantité à retourner. Dans cette vue, vous pouvez indiquer une raison de retour pour chaque lot, ainsi qu'un commentaire supplémentaire.

![Raisons du retour](images-fr/is_return_lines.png)

#### Confirmer

Lorsque vous êtes satisfait des quantités et des raisons, vous pouvez appuyer sur :

- le bouton `Sauvegarder`. Un Retour fournisseur est créé, et vous êtes redirigé pour le consulter. Les quantités de stock sélectionnées pour le retour sont réservées pour ce nouveau retour.
- le bouton `Précédent`, pour revenir à l'étape `Sélectionner la quantité`

## Consulter une Livraison Entrante

Lors de la consultation d'une livraison, chaque lot de la livraison est listé séparément.

Si vous n'avez pas assez de place sur votre écran, ou si certaines colonnes ne vous intéressent pas, vous pouvez choisir les colonnes affichées dans cette vue.

Cliquez sur le bouton `Modifier les colonnes` en haut du tableau. Il affiche la liste des colonnes disponibles, où vous pouvez choisir celles que vous voulez voir. Les choix sont enregistrés pour le navigateur actuel : la prochaine fois que vous consulterez une Livraison Entrante, seules les colonnes sélectionnées seront affichées.

![Masquer les colonnes](images/is_show_hide_columns.png)

## Suivre le stock par donateur

Vous pouvez suivre le stock par donateur dans tout le système. Un donateur peut être lié à une Livraison Entrante et vous pouvez également indiquer le donateur de chaque ligne de la livraison.

Pour commencer, activez la [Préférence globale](/docs/manage/global-preferences/) `Permettre le suivi du stock par donateur`. Configurez ensuite des donateurs dans le serveur central mSupply. Cette [page de documentation](https://docs.msupply.org.nz/receiving_goods:donors?s[]=donor#adding_or_editing_donors) vous explique comment faire.

Une fois la préférence activée et des donateurs configurés, ouvrez le [panneau d'informations](#consulter-ou-modifier-le-panneau-d-informations) de votre Livraison Entrante.

Vous pouvez y voir le donateur actuellement attribué, et ajouter ou changer un donateur. Cliquez sur l'icône crayon pour afficher la fenêtre `Donneur` :

![Modifier le donateur](images-fr/edit_donor.png)

Lors de la sélection d'un donateur, vous pouvez indiquer comment cela affectera les lignes de la livraison :

- `Attribuer à toutes les lignes` : le donateur sélectionné est lié à chaque ligne de la livraison
- `Mettre à jour les lignes qui ont déjà un donneur` : le donateur sélectionné remplace le donateur existant si une ligne en a déjà un
- `Attribuer uniquement aux lignes sans donneur` : seules les lignes sans donateur seront liées à ce donateur
- `Appliquer uniquement aux nouvelles lignes` : les lignes existantes ne sont pas modifiées

Cliquez sur `Sauvegarder` pour appliquer le donateur.

Lors de la modification d'une ligne de la livraison, la section `Tarifs et informations supplémentaires` de chaque lot comporte une sélection `Donneur` si la préférence est activée :

![Donateur par ligne](images-fr/edit_line_donor.png)

Sélectionnez simplement le donateur de cette ligne de stock.

## Lier une commande interne

Si la [préférence du dépôt](/fr/docs/settings/configuration/#preferences-du-depot) `Peut lier manuellement une réquisition à une facture fournisseur` est activée dans le dépôt actuel, il est possible de lier une Livraison Entrante créée manuellement à une commande interne.

Cela permet de créer un lien entre la commande interne et la Livraison Entrante, et d'ajouter facilement à cette Livraison Entrante tous les articles de la commande.

### Comment lier une commande interne

Assurez-vous que la préférence du dépôt mentionnée ci-dessus est activée.

Cliquez sur le bouton `Nouvelle livraison` pour créer une nouvelle Livraison Entrante manuelle et sélectionnez un fournisseur comme d'habitude. Avec la préférence activée, si ce dépôt a des commandes internes pour le fournisseur sélectionné, une fenêtre `Lien Commande Interne` les affiche.

<div class="note">Seules les commandes au statut <i>Envoyé</i> sont affichées dans la liste</div>

![Sélectionner une commande interne](images-fr/linked_internal_orders.png)

Depuis cette fenêtre, vous pouvez :

- Cliquer sur **Annuler** pour arrêter la création de la Livraison Entrante
- Cliquer sur **Suivant** pour continuer sans lier de commande interne
- Cliquer sur l'une des commandes internes du tableau : la commande sera liée à la Livraison Entrante nouvellement créée

### Travailler avec une Livraison Entrante liée

Un lien vers la commande interne est affiché dans la section _Documents annexes_ du panneau d'informations :

![Lien dans Documents annexes](images-fr/linked_related_docs.png)

et un lien correspondant est affiché sur la commande interne, ce qui vous permet de passer rapidement de l'une à l'autre.

Une fois la livraison et la commande liées, vous pouvez ajouter à la livraison des lignes de la commande interne.
Cliquez sur la flèche à côté du bouton **Ajouter un article** pour le déplier et voir les autres options :

![Ajouter depuis la commande interne](images-fr/linked_add_from_order.png)

Cliquez sur l'option **Ajouter depuis la commande interne**.

Une fenêtre `Ajouter des lignes à partir de la commande interne` affiche toutes les lignes d'articles de la commande interne, avec la quantité demandée. Cochez ensuite les lignes à ajouter à la livraison.

<div class="tip">Vous pouvez cliquer sur la case du haut pour sélectionner ou désélectionner toutes les lignes</div>

![Ajouter des lignes depuis la commande interne](images-fr/linked_add_lines.png)

Cliquez sur le bouton **Sélectionner** pour ajouter les lignes à la livraison.
