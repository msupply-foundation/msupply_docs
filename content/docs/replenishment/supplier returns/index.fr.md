+++
title = "Retours fournisseurs"
description = "Retourner du stock à vos fournisseurs."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 45
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les Retours fournisseurs peuvent être utilisés pour retourner du stock à un fournisseur.

Il est important de pouvoir retourner des articles à un fournisseur sans que cela soit comptabilisé comme des articles émis à un client. Si vous émettez simplement des articles à votre fournisseur via une Livraison Sortante, ces articles seront comptés dans les « émissions » (consommation) de votre dépôt. Un Retour fournisseur est la bonne façon de retourner des articles à un fournisseur.

Si vous avez utilisé mSupply par le passé, vous connaissez peut-être ce concept sous le nom de **Crédit fournisseur**.

## Consulter les Retours fournisseurs

### Accéder au menu Retours fournisseurs

Choisissez `Réapprovisionnement` > `Retours fournisseurs` dans le panneau de navigation.

![Accéder aux retours fournisseurs](images-fr/gotoor.png)

Une liste des Retours fournisseurs vous sera présentée (si vous n'en voyez pas, c'est que vous débutez probablement !).

Depuis cet écran, vous pouvez :

- Consulter la liste des Retours fournisseurs
- Créer un nouveau Retour fournisseur
- Exporter les Retours fournisseurs en fichier `.csv`

### Liste des Retours fournisseurs

1. La liste des Retours fournisseurs est divisée en 6 colonnes :

| Colonne         | Description                      |
| :-------------- | :------------------------------- |
| **Nom**         | Nom du fournisseur               |
| **Statut**      | Statut actuel du retour          |
| **Numéro**      | Numéro de référence du retour    |
| **Créé**        | Date de création du retour       |
| **Commentaire** | Une icône de commentaire, si le retour a un commentaire |
| **Référence**   | Référence fournisseur            |

2. La liste peut afficher un nombre fixe de retours par page. Le nombre total de retours est affiché sous la forme `N lignes` en haut à droite de la liste.

![Page](images-fr/list_showing.png)

3. Si vous avez plus de retours que la limite actuelle, vous pouvez naviguer vers d'autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche (coin inférieur droit). Les numéros de page n'apparaissent que s'il y a plus d'une page.

![Page](images-fr/list_pagenumbers.png)

4. Vous pouvez également sélectionner un nombre différent de lignes à afficher par page à partir des paramètres du tableau (l'icône en forme d'engrenage en haut à droite de la liste).

![Lignes par page](images-fr/rows-per-page-select.png)

### Rechercher par nom de fournisseur

Vous pouvez filtrer la liste des retours par nom de fournisseur ou par statut. Cela peut être utile si vous cherchez un retour en particulier !
Cliquez sur `Ajouter un filtre` et choisissez `Nom` pour filtrer par nom de fournisseur :

![Filtre des Retours fournisseurs](images-fr/or_filter.png)

Saisissez le nom d'un fournisseur dans le champ `Nom`. Tous les retours pour ce fournisseur apparaîtront dans la liste.

### Exporter les Retours fournisseurs

La liste des Retours fournisseurs peut être exportée en fichier CSV (valeurs séparées par des virgules). Cliquez simplement sur le bouton `Exporter CSV` (à droite, en haut de la page)

![Bouton d'export](images-fr/export.png)

et le fichier sera téléchargé. La fonction d'export téléchargera tous les Retours fournisseurs, pas seulement la page actuelle, si vous avez plus de retours que la limite de la page actuelle.

### Supprimer un Retour fournisseur

Vous pouvez supprimer un retour depuis la liste des Retours fournisseurs.

1. Sélectionnez le retour à supprimer en cochant la case à l'extrémité gauche de la liste. Vous pouvez sélectionner plusieurs retours à supprimer. Vous pouvez même tous les sélectionner à l'aide de la case principale dans l'en-tête de la liste.

2. Un pied de page s'affiche en bas de l'écran lorsqu'un retour est sélectionné. Il indique le nombre de retours sélectionnés et les actions possibles. Cliquez sur `Supprimer`. `Désélectionner` désélectionne tous les retours.

3. Une fenêtre de confirmation vous demande de confirmer le nombre de retours à supprimer. Cliquez sur `Supprimer` pour les supprimer, ou sur `Annuler` pour les conserver.

<div class="note">
Vous ne pouvez supprimer les Retours fournisseurs que s'ils n'ont pas été <code>EXPÉDIÉS</code>. La suppression d'un retour <code>PRÉLEVÉ</code> remet son stock dans votre dépôt.
</div>

![Liste sorties : supprimer](images-fr/delete_supplier_return.png)

## Créer un Retour fournisseur

### Créer depuis une Livraison Entrante

Souvent, vous retournerez des articles que vous avez reçus via une Livraison Entrante. Dans ce cas, vous pouvez [créer un Retour fournisseur depuis la Livraison Entrante](/fr/docs/replenishment/inbound-shipments/inbound-shipments/#retourner-du-stock-depuis-une-livraison-entrante) elle-même.

### Créer manuellement

1. Allez dans `Réapprovisionnement` > `Retours fournisseurs`.

2. Appuyez sur le bouton `Nouveau retour`, dans le coin supérieur droit.

![Nouveau Retour](images-fr/clicknewreturn.png)

3. Une nouvelle fenêtre `Nom du fournisseur` s'ouvre, vous invitant à sélectionner un fournisseur.

#### Sélectionner un fournisseur

1. Dans la fenêtre `Nom du fournisseur`, commencez à taper le nom du fournisseur dans le champ `Nom du fournisseur`. Les fournisseurs correspondants s'affichent en dessous, et vous pouvez sélectionner votre fournisseur dans la liste.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous souhaitons retourner du stock à <b>Ravenclaw District Store</b>.
</div>

![Recherche dans la liste des fournisseurs](images-fr/or_select_supplier.png)

<div class="tip">
Vous pouvez savoir si un fournisseur utilise également Open mSupply dans son dépôt. Si c'est le cas, vous verrez une icône comme celle-ci <img src="images-fr/is_msupplystoreicon.png" alt="Dépôt" style="width:auto"> avant le code fournisseur.
</div>

2. Une fois que vous cliquez sur un fournisseur, votre Retour fournisseur est automatiquement créé.

<div class="imagetitle">
Si tout s'est bien passé, vous devriez voir le nom de votre fournisseur dans le coin supérieur gauche et le statut devrait être <code>NOUVEAU</code>.
</div>

![Retour fournisseur : créé](images-fr/or_created.png)

### Saisir une référence fournisseur

Une fois votre Retour fournisseur créé, vous pouvez saisir une référence fournisseur dans le champ `Référence fournisseur`, s'ils en ont une (ex. _BC#1234567_).

### Consulter ou modifier le panneau d'informations du Retour fournisseur

Le panneau d'informations vous permet de voir ou de modifier des informations sur le Retour fournisseur. Il est divisé en plusieurs sections :

- Informations supplémentaires
- Documents annexes
- Détails transport

Nous prévoyons d'ajouter d'autres sections à l'avenir, au fur et à mesure que Open mSupply se développera.

#### Comment ouvrir et fermer le panneau d'informations ?

Pour ouvrir le panneau d'informations, vous pouvez appuyer sur le bouton `Plus`, situé dans le coin supérieur droit de la vue Retour fournisseur.

Vous pouvez le fermer en appuyant sur le bouton `X Fermer`, dans le coin supérieur droit du panneau d'informations.

#### Informations supplémentaires

Dans la section **Informations supplémentaires**, vous pouvez :

- Voir qui a créé le Retour fournisseur (nom de l'utilisateur)
- Afficher et modifier la couleur du Retour fournisseur. Pour modifier la couleur, appuyez sur le cercle coloré et sélectionnez une couleur dans la fenêtre contextuelle
- Écrire ou modifier un commentaire

#### Documents annexes

Dans la section **Documents annexes**, vous pouvez voir d'autres documents de transaction liés au Retour fournisseur.

Si votre Retour fournisseur a été créé depuis une **Livraison Entrante**, le numéro de référence de la Livraison Entrante apparaîtra dans cette section.

À l'avenir, nous inclurons également d'autres documents tels que des documents de transport ou des bons de prélèvement.

#### Détails transport

Dans cette section, vous pouvez voir ou modifier un numéro de référence de transport (ex. un numéro de réservation ou de suivi).

#### Actions

1. **Supprimer :** appuyez sur le bouton `Supprimer` pour supprimer le retour. Vous ne pouvez supprimer les Retours fournisseurs que s'ils n'ont pas été <code>EXPÉDIÉS</code>.
2. **Copier dans le presse-papiers** : appuyez sur le bouton `Copier dans le presse-papier` pour copier les détails de la facture dans le presse-papiers.

### Séquence de statuts du Retour fournisseur

La séquence de statuts est située dans le coin inférieur gauche de l'écran du Retour fournisseur.

Le statut actuel est mis en surbrillance en orange, les statuts passés sont affichés en noir et les statuts suivants apparaissent en gris.

<figure>
<img src="images-fr/or_statussequence2.png" alt="Séquence de statuts du Retour fournisseur (Nouveau)" style="width:100%">
<figcaption align="center">Séquence de statuts : le statut actuel est <code>NOUVEAU</code>.</figcaption>
</figure>

<figure>
<img src="images-fr/or_statussequence.png" alt="Séquence de statuts du Retour fournisseur (Expédié)" style="width:100%">
<figcaption align="center">Séquence de statuts : le statut actuel est <code>EXPÉDIÉ</code>.</figcaption>
</figure>

Il y a 5 statuts pour le Retour fournisseur :

| Statut       | Description                                                                                                                                                         |
| :----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nouveau**  | Premier statut lors de la création d'un retour. Les articles sont réservés (non disponibles pour d'autres expéditions) mais font encore partie de votre inventaire. |
| **Prélevé**  | Le retour est prélevé et prêt à être expédié. Les articles ne font plus partie de votre inventaire.                                                                  |
| **Expédié**  | Le retour a été expédié.                                                                                                                                             |
| **Reçu**     | Votre fournisseur a reçu le retour.                                                                                                                                  |
| **Vérifié**  | Votre fournisseur a vérifié la quantité du retour. Les articles font maintenant partie de son inventaire.                                                            |

Si vous survolez la séquence de statuts, une fenêtre `Historique des statuts` apparaît. Vous pouvez y voir la date à laquelle un retour est passé d'un statut à un autre.

<div class="imagetitle">
L'historique des statuts d'un retour qui a été créé, prélevé et expédié
</div>

![Statut sortie : survol](images-fr/is_statussequence_hover.png)

### Case à cocher Bloqué

Située dans le coin inférieur gauche, à gauche de la séquence de statuts.

Cocher la case `Bloqué` empêche le Retour fournisseur d'être mis à jour vers le statut suivant. Une confirmation vous est demandée avant d'activer ou de désactiver le blocage. La case n'est plus affichée une fois que le retour a été <code>EXPÉDIÉ</code>.

![Case à cocher Bloqué](../../images/holdcheckbox-fr.png)

### Bouton Confirmer

Pour revenir à la liste des Retours fournisseurs, utilisez le fil d'Ariane en haut de la page.

#### Bouton Confirmer

Le bouton `Confirmer` met à jour le statut d'un retour. Le statut que vous pouvez confirmer dépend du statut actuel du retour et suit la séquence présentée ci-dessous.

Lors de la gestion d'un Retour fournisseur, vous pouvez uniquement confirmer les statuts Prélevé et Expédié.

| Confirmer...           | Statut actuel | Statut suivant |
| :--------------------- | :------------ | :------------- |
| **Confirmer Prélevé**  | Nouveau       | Prélevé        |
| **Confirmer Expédié**  | Prélevé       | Expédié        |

Vous n'êtes pas obligé de faire passer un retour au statut suivant de la séquence. Vous pouvez choisir de passer directement à `Expédié` en sautant `Prélevé` par exemple.

Si le retour est bloqué, le bouton affiche `Lever la suspension et confirmer` suivi du statut.

Comme illustré ci-dessous, appuyez sur la flèche vers le bas du bouton `Confirmer` et sélectionnez le statut vers lequel vous voulez mettre à jour le retour. Seuls les statuts vers lesquels le retour peut encore passer sont listés.

![Sauter un statut](images-fr/or_confirm_skip_status.png)

## Ajouter des lignes à un Retour fournisseur

Appuyez sur le bouton `Ajouter un article` (coin supérieur droit).

![Bouton Ajouter un article](images-fr/or_additembutton.png)

### Sélectionner un article

Une nouvelle fenêtre s'ouvre, avec un champ de recherche d'article en haut (`Entrer le code ou le nom de l'article`). Vous pouvez rechercher un article :

- en parcourant la liste des articles disponibles
- ou en tapant tout ou partie du nom de l'article
- ou en tapant tout ou partie d'un code d'article

Une fois votre article mis en surbrillance, appuyez sur son nom ou sur `Entrée`. La fenêtre affiche également le fournisseur (`Retour à`) et la `Référence fournisseur`.

![Sélectionner un article](images-fr/or_additem.png)

#### Liste des lots disponibles :

À l'étape `Sélectionner la quantité`, vous voyez la liste des numéros de lot que vous avez en stock pour cet article :

- **Lot** : numéro de lot. C'est une désignation donnée aux produits fabriqués lors d'un même cycle de fabrication.
- **Date d'expiration** : date d'expiration du lot (format : JJ/MM/AAAA)
- **Unité** : l'unité de l'article
- **Unités / Cond.** : nombre d'unités par paquet
- **Cond. utilisables** : nombre de paquets disponibles (non déjà alloués à d'autres expéditions ou retours)
- **Bloqué** : indique si la ligne de stock est bloquée
- **Cond. à retourner** : nombre de paquets à retourner

<div class="note">
Les lignes de stock <b>bloquées</b> seront affichées dans la liste mais sont désactivées et ne peuvent pas être sélectionnées pour un retour.
</div>

![Liste des numéros de lot disponibles](images-fr/or_additem_listofbatches.png)

### Retourner une quantité de paquets

Comme vous pouvez le voir ci-dessus, la quantité de paquets à retourner pour chaque lot sera initialement à 0. Vous pouvez l'ajuster pour retourner tout ou partie du stock disponible dans ce lot.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous retournons les 9 paquets du premier lot de la liste, et seulement 5 paquets du deuxième lot.
</div>

![Définir les quantités à retourner](images-fr/or_addquantities.png)

#### Avertissements

Vous pouvez voir un ou plusieurs messages d'avertissement sur cet écran :

![Avertissement de quantité de retour !](images-fr/or_addquantities_warning.png)

Si vous oubliez de saisir une quantité à retourner pour l'un des lots et cliquez sur `Étape suivante`, vous verrez ce message d'avertissement en bas de la fenêtre. Vous devrez ajouter une quantité à retourner pour au moins un lot. Vous pouvez cliquer sur `Annuler` si vous ne souhaitez plus retourner ce stock.

### Sélectionner une raison

<div class="note">
Les raisons de retour sont configurées sur le serveur central mSupply via les <b><a href="https://docs.msupply.org.nz/preferences:options">options</a></b>.
</div>

Lorsque vous êtes satisfait des quantités, appuyez sur le bouton `Étape suivante`. La liste des lots sera filtrée pour n'inclure que ceux pour lesquels vous avez défini une quantité de retour. Dans cette étape `Sélectionner une raison`, vous pouvez choisir une `Raison` de retour pour chaque lot et ajouter un `Commentaire`.

![Fournir des raisons de retour](images-fr/or_additem_returnstep.png)

### Confirmer

Lorsque vous êtes satisfait des quantités et des raisons, vous pouvez appuyer sur :

- le bouton `Sauvegarder`. Votre article sera ajouté au Retour fournisseur. Les quantités pour chaque lot seront réservées pour ce retour.
- le bouton `Sauvegarder & Suivant` pour ajouter un autre article immédiatement
- le bouton `Précédent`, pour revenir à l'étape `Sélectionner la quantité`

## Modifier une ligne de Retour fournisseur

Pour modifier une ligne de retour, appuyez dessus. La même fenêtre que pour l'ajout d'un article s'ouvre, sauf que l'article est déjà choisi et ne peut pas être modifié.

### Modifier une ligne

<div class="note">
Vous pouvez modifier une ligne de retour si le retour a un statut inférieur à <code>EXPÉDIÉ</code>.
</div>

1. Ouvrez le Retour fournisseur à modifier.
2. Appuyez sur la ligne à modifier. La même fenêtre que pour l'ajout d'un article apparaît. À ce stade, vous pouvez :
   - Modifier la quantité à retourner pour chaque lot
   - Cliquer sur `Étape suivante` pour voir/ajuster les raisons et commentaires

Si vous définissez la quantité à retourner à `0`, cette ligne sera supprimée du retour.

Si vous définissez toutes les quantités à `0` et cliquez sur `Étape suivante`, vous verrez ce message d'avertissement. Il vous informe qu'aucune quantité de retour n'a été fournie ; vous pouvez alors cliquer à nouveau sur `Étape suivante` pour confirmer, auquel cas la fenêtre se fermera et toutes les lignes pour cet article seront supprimées.

![Avertissement : aucune quantité !](images-fr/or_edit_noquantities.png)

<div class="note">
Lors de la modification d'une ligne de retour, vous ne pouvez pas changer l'article. Vous devrez supprimer la ligne de retour et en créer une nouvelle.
</div>

### Supprimer une ligne de retour

1. Ouvrez le Retour fournisseur à modifier.
2. Sélectionnez la ou les lignes à supprimer en cochant les cases à gauche.
3. Cliquez sur le bouton `Supprimer` qui apparaît en bas de la page. `Désélectionner` désélectionne toutes les lignes.

<div class="tip">
Vous pouvez supprimer plusieurs lignes à la fois. Vérifiez bien ce qui est sélectionné avant d'effectuer l'action Supprimer.
</div>

## Traiter un Retour fournisseur

### Confirmer le prélèvement du Retour fournisseur

Le prélèvement désigne le processus consistant à récupérer les articles individuels dans un site de distribution (généralement un entrepôt ou une pharmacie).

Une fois le retour créé, l'étape suivante est d'aller chercher les articles pour préparer le retour effectif. Pour faciliter cela, vous pouvez générer un document de **bon de prélèvement** indiquant :

- Les articles à prélever
- Les quantités et numéros de lot pour chaque article
- Si vous gérez votre inventaire avec des emplacements de stockage, où les articles sont situés

Une fois tous les articles prélevés et emballés, vous pouvez confirmer le prélèvement du retour pour indiquer qu'il est prêt à être expédié.

Pour confirmer qu'un retour a été prélevé, appuyez sur le bouton `Confirmer Prélevé`.

![](images-fr/or_confirmpicked.png)

Une fois le prélèvement confirmé :

- Le statut du retour est maintenant `PRÉLEVÉ`
- Les articles ne font plus partie de votre inventaire
- Vous êtes invité à confirmer l'expédition via le bouton `Confirmer Expédié`
- Si votre fournisseur utilise également mSupply, un **Retour client** a été généré et est maintenant visible pour votre fournisseur

À ce stade, vous pouvez encore modifier les lignes de retour, ajouter des articles ou supprimer des lignes existantes. Cependant, si le prélèvement a été confirmé, veillez à informer votre site de distribution de tout changement, afin qu'il puisse s'assurer que le retour est toujours correct.

### Confirmer l'expédition du Retour fournisseur

La dernière étape pour retourner du stock avec un Retour fournisseur est de confirmer que le stock a été expédié.

Pour confirmer qu'un Retour fournisseur a été expédié, appuyez sur le bouton `Confirmer Expédié`.

Une fois l'expédition confirmée :

- Le statut du retour est maintenant `EXPÉDIÉ`
- Vous ne pouvez plus modifier les lignes de retour
- Vous ne pouvez plus supprimer le retour
- Votre fournisseur peut marquer le retour comme `REÇU` une fois qu'il le reçoit

### Suivre la progression des Retours fournisseurs

Si votre fournisseur utilise également mSupply, vous pourrez voir quand il reçoit vos retours :

- Le statut deviendra `REÇU` lorsque les articles seront reçus : votre fournisseur a confirmé avoir reçu votre retour
- Le statut deviendra `VÉRIFIÉ` lorsque le retour aura été vérifié par votre fournisseur. Les articles font maintenant partie de son inventaire.

## Consulter un Retour fournisseur

Lors de la consultation d'un retour spécifique, chaque lot du retour est listé sur sa propre ligne.

Si vous n'avez pas assez d'espace sur votre écran, ou si certaines des colonnes affichées ne vous intéressent pas, vous pouvez choisir de masquer des colonnes dans cette vue.

Cliquez sur le bouton `Modifier les colonnes` (une icône) qui se trouve en haut à droite du tableau. Cela donne une liste des colonnes disponibles : cliquez sur l'icône en forme d'œil d'une colonne pour l'afficher ou la masquer. Vous pouvez également déplacer et épingler des colonnes, et utiliser `Afficher tout`, `Cacher tout` ou `Réinitialiser l'ordre`. Les options choisies sont enregistrées pour le navigateur actuel, de sorte que la prochaine fois que vous afficherez un Retour fournisseur, vous ne verrez que les colonnes sélectionnées.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous masquons les colonnes de tarification (`Coût / Cond.` et `Coût d'achat total`).
</div>

![Masquer les colonnes](images-fr/or_filter_columns.png)
