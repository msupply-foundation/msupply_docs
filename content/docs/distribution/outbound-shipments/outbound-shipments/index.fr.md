+++
title = "Livraisons sortantes"
description = "Livrer du stock à vos clients."
date = 2022-03-19T18:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les livraisons sortantes permettent de livrer du stock à un client.

Si vous avez déjà utilisé mSupply, vous connaissez peut-être le terme **Facture client** au lieu de livraison sortante.
Une livraison sortante peut être utilisée pour :

- Transférer du stock vers un autre dépôt qui utilise également mSupply
- Livrer du stock à un client
- Traiter des réquisitions (commandes clients)

## Voir les livraisons sortantes

### Ouvrir le menu Livraisons sortantes

Choisissez `Distribution` > `Livraisons sortantes` dans le panneau de navigation.

![gotooos](images-fr/gotoos2.png)

La liste des livraisons sortantes s'affiche (si vous n'en voyez aucune, c'est probablement que vous venez de commencer !).

Depuis cet écran, vous pouvez :

- Voir la liste des livraisons sortantes
- Créer une nouvelle livraison sortante
- Exporter les livraisons sortantes dans un fichier `.csv`
- Imprimer une ou plusieurs livraisons sortantes

### Liste des livraisons sortantes

1. La liste des livraisons sortantes comprend 7 colonnes :

| Colonne              | Description                               |
| :------------------- | :---------------------------------------- |
| **Nom**              | Nom du client                             |
| **Statut**           | Statut actuel de la livraison             |
| **Numéro**           | Numéro de référence de la livraison       |
| **Date de création** | Date de création de la livraison          |
| **Référence**        | Référence du client                       |
| **Commentaire**      | Commentaire sur la livraison              |
| **Coût total**       | Valeur totale de la livraison             |

<div class="remarque">
Les statuts existants restent affichés si votre système contenait déjà des livraisons sortantes avant que vous ne configuriez les statuts de facture de votre dépôt.
</div>

### Recherche par nom ou par statut

Vous pouvez filtrer la liste des livraisons par nom de client, par statut ou par numéro de facture. Cela peut être utile si vous cherchez une livraison en particulier !
Sélectionnez le filtre `Nom` dans la liste pour filtrer par nom de client :

![Outbound shipment filter](images-fr/os_filter.png)

Tapez le nom d'un client dans le champ `Nom`. Toutes les livraisons de ce client apparaissent dans la liste.

### Exporter les livraisons sortantes

La liste des livraisons sortantes peut être exportée dans un fichier séparé par des virgules (csv). Cliquez simplement sur le bouton `Exporter CSV` (à droite, en haut de la page)

![Bouton Exporter](images-fr/export.png)

et le fichier sera téléchargé. La flèche à côté du bouton vous permet d'exporter plutôt vers Excel. La fonction d'exportation télécharge toutes les livraisons sortantes, et pas seulement la page actuelle.

### Supprimer une livraison sortante

Vous pouvez supprimer une livraison depuis la liste des livraisons sortantes.

1. Sélectionnez la livraison que vous souhaitez supprimer en cochant la case à l'extrémité gauche de la liste. Vous pouvez sélectionner plusieurs livraisons à supprimer. Vous pouvez même toutes les sélectionner à l'aide de la case à cocher principale dans les en-têtes de la liste.

2. Le pied de page `Actions` s'affiche en bas de l'écran lorsqu'une livraison est sélectionnée. Il indique le nombre de livraisons sélectionnées et les actions possibles. Cliquez sur `Supprimer`.

3. Une notification confirme le nombre de livraisons supprimées (coin inférieur gauche).

<div class="remarque">
Vous ne pouvez supprimer que les livraisons sortantes qui n'ont pas encore été <code>EXPÉDIÉES</code>.
</div>

![Outbound list: delete](images-fr/delete-outbound-shipment.png)

### Copier une livraison sortante

Si vous créez régulièrement des livraisons similaires pour le même client, vous pouvez faire une copie d'une livraison existante au lieu d'en créer une nouvelle à partir de zéro.

Vous pouvez le faire depuis deux endroits :

- **Depuis la liste :** sélectionnez une **seule** livraison en cochant la case à gauche, puis cliquez sur `Faire une copie` dans le pied de page `Actions` en bas de l'écran.
- **Depuis une livraison ouverte :** cliquez sur `Faire une copie` dans le panneau d'information à droite.

<div class="remarque">Vous ne pouvez copier qu'<b>une seule</b> livraison à la fois. Si vous en sélectionnez plusieurs dans la liste, le bouton <code>Faire une copie</code> est désactivé. Vous devez également avoir la permission de modifier les livraisons sortantes.</div>

Une confirmation s'affiche, par exemple _« Cela créera une copie de l'expédition n°15 pour Kamo Regional Warehouse. »_ Cliquez pour confirmer : une nouvelle livraison est créée et ouverte pour vous. Une notification confirme le numéro de la nouvelle livraison, par exemple _« Livraison n°28 copiée à partir du n°15. »_

La copie est toujours créée comme une toute nouvelle livraison avec le statut `CRÉÉ`, afin que vous puissiez la vérifier et la modifier avant de la traiter. Les éléments suivants sont repris de la livraison d'origine :

- le **client** et la référence client
- le **commentaire** (précédé d'une mention qui indique sa provenance, par exemple _« Copied from shipment #15 (...) »_)
- les détails de transport, les frais, les taxes et la devise
- les **lignes** : chaque article et sa quantité

Les éléments suivants ne sont **pas** repris, afin que la copie se comporte comme une nouvelle livraison :

- le statut (la copie commence toujours à `CRÉÉ`) et toutes les dates d'origine
- le numéro de facture (un nouveau numéro est généré)
- le réglage `Bloqué` (la copie n'est pas bloquée)
- tout lien vers une réquisition ou vers la livraison d'origine

<div class="remarque">Les lignes copiées ne sont <b>pas allouées au stock</b>. Chaque article et la quantité nécessaire sont repris, mais vous devrez à nouveau <a href="#allouer-une-livraison-sortante">allouer du stock</a> sur la nouvelle livraison, comme pour toute nouvelle livraison.</div>

<div class="avertissement">Si un article de la livraison d'origine ne figure plus dans votre catalogue, il ne peut pas être copié. La livraison est tout de même créée, et une notification vous indique combien d'articles ont été ignorés, par exemple <i>« 1 article n'a pas été copié car il n'est plus dans le catalogue. »</i></div>

## Créer une livraison sortante

1. Allez dans `Distribution` > `Livraisons sortantes`.

2. Cliquez sur le bouton `Nouvelle livraison`, dans le coin supérieur droit

![New Shipment](images-fr/os_click_new_shipment.png)

3. Une nouvelle fenêtre `Clients` s'ouvre et vous invite à sélectionner un client.

#### Sélectionner un client

1. Dans la fenêtre `Clients`, une liste de clients disponibles vous est présentée. Vous pouvez sélectionner votre client dans la liste ou taper tout ou partie du nom d'un client.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous livrons du stock à <b>Kamo Regional Warehouse</b>. 
</div>

![gif](images-fr/os_select_customer.png)

<div class="conseil">
Vous pouvez savoir si un client utilise également Open mSupply dans son dépôt s'il a une icône en forme de maison comme celle-ci <img src="images-fr/is_msupplystoreicon.png" alt="Dépôt" style="width:auto"> à côté du code client. Les clients qui n'utilisent pas Open mSupply ont une icône en forme de camion à la place.
</div>

2. Une fois que vous appuyez sur `Entrée` ou que vous cliquez sur un client, votre livraison sortante est automatiquement créée

<div class="imagetitle">
Si tout s'est bien passé, vous devriez voir le nom de votre client dans le coin supérieur gauche et le statut devrait être <code>CRÉÉ</code> 
</div>

![Outbound shipment: created](images-fr/os_created.png)

### Modifier le nom du client

Si vous avez sélectionné le mauvais client, vous pouvez modifier le nom du client dans le champ `Nom du client` ou en sélectionner un dans la liste déroulante :

![change customer](images-fr/os_change_customer.png)

### Saisir une référence client

Une fois votre livraison sortante créée, vous pouvez saisir une référence client dans le champ `Référence client`, si le client en a une (ex. _PO#1234567_)

### Voir ou modifier le panneau d'information de la livraison sortante

Le panneau d'information permet de voir ou de modifier des informations sur la livraison sortante. Il est divisé en plusieurs sections :

- Informations supplémentaires
- Documents annexes
- Détails facture
- Détails transport

Nous prévoyons d'ajouter d'autres sections à l'avenir, au fur et à mesure du développement d'Open mSupply.

#### Comment ouvrir et fermer le panneau d'information ?

Si vous utilisez un grand écran, le panneau d'information s'ouvre automatiquement. En revanche, sur un écran de taille moyenne, le panneau d'information est fermé par défaut.

Pour ouvrir le panneau d'information, appuyez sur le bouton `Plus`, situé dans le coin supérieur droit de la vue de la livraison sortante.

Vous pouvez le fermer en appuyant sur le bouton `X Fermer`, dans le coin supérieur droit du panneau d'information.

#### Informations supplémentaires

Dans la section **Informations supplémentaires**, vous pouvez :

- Voir qui a créé la livraison sortante (nom de l'utilisateur)
- Voir et modifier la couleur de la livraison sortante. Pour modifier la couleur, appuyez sur le cercle coloré et sélectionnez une couleur dans la fenêtre contextuelle
- Écrire ou modifier un commentaire

#### Documents annexes

Dans la section **Documents annexes**, vous pouvez voir les autres documents de transaction liés à la livraison sortante.

Si votre livraison sortante a été créée pour traiter une **réquisition**, le numéro de référence de la réquisition apparaît dans cette section.

À l'avenir, nous inclurons également d'autres documents tels que des relevés de température, des documents de transport ou des bordereaux de prélèvement.

#### Détails facture

Dans cette section, vous voyez par défaut le prix de vente total des articles de la livraison sortante.

Vous pouvez également ajouter des **frais de service** si vous souhaitez ajouter d'autres frais, par exemple des `Frais de transport`.

<div class="remarque">
Les frais de service doivent figurer dans votre liste maîtresse pour que vous puissiez les utiliser.
</div>

Pour ajouter des frais de service aux détails de la facture :

1. Appuyez sur les trois points à côté de `Frais additionnels` pour ouvrir une nouvelle fenêtre.
2. Appuyez sur le bouton `Ajouter un frais` dans la nouvelle fenêtre. Une nouvelle ligne apparaît dans la liste des frais. Appuyez sur `Annuler` si vous ne souhaitez rien ajouter
3. **Nom :** sélectionnez un frais de service dans la liste déroulante. Vous pouvez personnaliser la liste des frais disponibles. Contactez votre administrateur
4. **Commentaire :** vous pouvez ajouter un commentaire pour donner plus de détails sur le nouveau frais
5. **Montant :** saisissez le montant du frais
6. **Taxe :** saisissez un pourcentage de taxe pour le frais
7. **Coût total :** le total est calculé automatiquement à partir du _montant_ et du _pourcentage de taxe_
8. **Supprimer :** vous pouvez appuyer sur l'icône `Supprimer` pour supprimer le frais

Le taux de taxe (%) des frais de service et le prix de vente de l'article peuvent également être modifiés en cliquant sur l'icône en forme de crayon. Une fenêtre contextuelle s'ouvre pour que vous saisissiez une valeur.

###### Devises étrangères

Si votre dépôt livre en devises étrangères, suivez [ces instructions](https://docs.msupply.org.nz/other_stuff:currencies) de la documentation du serveur central pour configurer cette fonction. Vous devrez également activer la préférence de dépôt `Dépôt: Capacité d'émettre en devises étrangères`. Cette préférence est compatible avec Open mSupply `v1.7.0+`.

![Store preference](../../../images/store-pref-issue-in-foreign-currencies.png)

L'icône en forme de crayon devient active une fois les instructions ci-dessus suivies, et uniquement si le client est un client externe. Cliquez sur cette icône et choisissez la devise dans laquelle vous souhaitez émettre la livraison. Le taux de change peut également être modifié si vous et le client avez convenu d'un taux différent.

![change foreign currency](images-fr/os_change_foreign_currency.png)

![change foreign currency exchange rate](images-fr/os_change_exchange_rate.png)

Vous pouvez également voir les totaux en devise étrangère dans les détails des lignes de la facture.
![Line with Foreign Currency Pricing](images-fr/os-line-with-foreign-currency.png)

<div class="conseil">Consultez la <a href="/fr/docs/introduction/faq/#est-ce-que-ma-monnaie-locale-est-supportee-dans-le-logiciel">question sur les devises prises en charge</a> pour la liste des codes pris en charge</div>

#### Détails transport

Dans cette section, vous pouvez voir ou modifier un numéro de référence de transport (ex. un numéro de réservation ou de suivi).

#### Actions

1. **Supprimer :** vous pouvez appuyer sur le bouton `Supprimer` pour supprimer la facture
2. **Copier vers le presse-papier :** vous pouvez appuyer sur le bouton `Copier vers le presse-papier` pour copier les détails de la facture dans le presse-papier.

### Séquence des statuts de la livraison sortante

La séquence des statuts se trouve dans le coin inférieur gauche de l'écran de la livraison sortante.

Le statut actuel est mis en évidence en orange, les statuts passés apparaissent en noir et les statuts suivants en gris.

![status sequence 2](images-fr/os_statussequence2.png)

![status sequence 3](images-fr/os_statussequence3.png)

Il y a 7 statuts pour une livraison sortante. Ils sont listés ci-dessous avec le statut équivalent dans mSupply

| Statut      | Description                                                                                                                  | mSupply | Modifiable |
| :---------- | ---------------------------------------------------------------------------------------------------------------------------- | :-----: | :--------: |
| **Créé**    | C'est le premier statut lorsque vous créez une livraison                                                                     |   sg    |     ✓      |
| **Alloué**  | L'allocation est confirmée. Les articles ne sont plus disponibles pour d'autres livraisons mais font toujours partie de votre inventaire |   sg    |     ✓      |
| **Prélevé** | La livraison est prélevée et prête à être expédiée. Les articles ne font plus partie de votre inventaire                     |   cn    |     ✓      |
| **Expédié** | La livraison a été expédiée.                                                                                                 |   fn    |            |
| **Livré**   | Votre client a confirmé que la livraison a été livrée                                                                        |   fn    |            |
| **Reçu**    | Votre client a reçu la livraison. Les articles font désormais partie de son inventaire                                       |   fn    |            |
| **Vérifié** | Votre client a vérifié la quantité de la livraison.                                                                          |   fn    |            |

<div class="remarque">
Les statuts Livré, Reçu et Vérifié ne s'appliquent que lorsque votre client est un autre dépôt utilisant Open mSupply. Ils sont définis automatiquement au fur et à mesure que votre client traite la livraison entrante correspondante ; vous ne pouvez pas les choisir vous-même.
</div>

<div class="remarque">
Si vous avez limité les statuts disponibles dans les préférences de votre dépôt, le statut passe par défaut au statut disponible précédent. 
</div>

Si vous survolez la séquence des statuts, une fenêtre `Historique des statuts` s'affiche. Vous pouvez y voir la date à laquelle une livraison est passée d'un statut à un autre.

<div class="imagetitle">
Cette livraison a été créée, allouée et prélevée le 29/03/2022
</div>

![Outbound status: hover](images-fr/os_statussequence_hover.png)

### Case à cocher Bloqué

Elle se trouve dans le coin inférieur gauche, à gauche de la séquence des statuts.

Cocher la case `Bloqué` empêche la livraison sortante de passer au statut suivant.

![Outbound checkbox](../../../images/holdcheckbox-fr.png)

### Retour à la liste et bouton Confirmer

#### Retour à la liste

Il n'y a pas de bouton `Fermer`. Pour revenir à la liste des livraisons sortantes, appuyez sur `Livraisons sortantes` dans le fil d'Ariane en haut à gauche de l'écran, ou dans le menu de navigation.

#### Bouton Confirmer

Le bouton `Confirmer` met à jour le statut d'une livraison. Le statut que vous pouvez confirmer dépend du statut actuel de la livraison et suit la séquence indiquée ci-dessous.

Lorsque vous gérez une livraison sortante, vous ne pouvez confirmer que les statuts Alloué, Prélevé et Expédié.

| Confirmer...          | Statut actuel | Statut suivant |
| :-------------------- | :------------ | :------------- |
| **Confirmer Alloué**  | Créé          | Alloué         |
| **Confirmer Prélevé** | Alloué        | Prélevé        |
| **Confirmer Expédié** | Prélevé       | Expédié        |

Vous n'êtes pas obligé de faire passer une livraison au statut suivant de la séquence. Vous pouvez choisir d'en sauter certains pour passer directement à `Confirmer Expédié`, par exemple.

Comme indiqué ci-dessous, appuyez sur la flèche vers le bas du bouton `Confirmer` et sélectionnez le statut auquel vous souhaitez faire passer la livraison.

![Skip Status](images-fr/os_confirmbutton_skipstatuses.png)

## Ajouter des lignes à une livraison sortante

Appuyez sur le bouton `Ajouter un article` (coin supérieur droit).

Une nouvelle fenêtre `Ajouter un article` s'ouvre.

![Add Item button](images-fr/additembutton.png)

### Ajouter avec un lecteur de codes-barres

Autre façon d'ajouter des articles : si vous utilisez le client de bureau ou l'application Android, vous pouvez utiliser le [scan de codes-barres](../barcode-scanning) pour ajouter des articles.

### Sélectionner un article

Dans la fenêtre `Ajouter un article`, vous pouvez rechercher un article :

- en parcourant la liste des articles disponibles
- ou en tapant tout ou partie du nom de l'article
- ou en tapant tout ou partie d'un code article

Une fois votre article en surbrillance, appuyez sur son nom ou sur `Entrée`.

![Add Item list](../../../images/adding-an-item-all-fr.png)
![Add Item by name](../../../images/adding-an-item-name-fr.png)
![Add Item by code](../../../images/adding-an-item-code-fr.png)

Une fois l'article sélectionné, les informations suivantes s'affichent :

#### En-têtes

- Le code et le nom de l'article (ex. _030453 Amoxicillin 250 mg Tabs_)
- la quantité de stock disponible pour cet article (ex. _3527 unités_)
- l'unité de l'article (ex. _Tab_)

<div class="imagetitle">
<b>Exemple :</b> pour l'article <i>030453 - Amoxicillin 250mg tabs</i>, 3527 comprimés sont disponibles. 
</div>

![add item headers](images-fr/additem_headers.png)

#### Livrer [Quantité] [Unités]

Dans le champ `Livrer`, vous pouvez saisir la quantité que vous souhaitez livrer à votre client.

Par défaut, vous êtes invité à livrer une quantité d'**unités** : la liste déroulante `Unités` à côté du champ `Livrer` affiche l'unité de l'article (ex. `Tab`). Vous pouvez livrer une quantité de conditionnements à la place en choisissant une taille de conditionnement dans cette liste déroulante (ex. `Cond. de 12`).

![Outbound Issue quantity](images-fr/os_issuequantityinunits.png)

#### Liste des lots disponibles :

Voici la liste des numéros de lot que vous avez en stock pour cet article :

| Colonne               | Description                                                                                                                                                                                                                   |
| :-------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lot**               | Numéro de lot. C'est une désignation donnée aux produits fabriqués au cours d'un même cycle de fabrication.                                                                                                                  |
| **Date d'expiration** | Date d'expiration du lot (format : MM/AAAA). Remarque : la date s'affiche en rouge si l'expiration a lieu dans les 3 prochains mois.                                                                                         |
| **Campagne**          | Affiche le nom de la campagne à laquelle cette ligne de stock est associée, le cas échéant. Ces colonnes ne s'affichent que si des campagnes sont configurées. Voir [Campagnes](/docs/manage/campaigns/) pour la configuration. |
| **Emplacement**       | Le code de l'emplacement où l'article est stocké, si votre inventaire est géré avec des emplacements de stockage                                                                                                             |
| **Donneur**           | Affiché uniquement si la [préférence globale](/docs/manage/global-preferences/) `Permettre le suivi des stocks par donneur` est activée. Affiche le nom du donneur lié à la ligne de stock, s'il y en a un.                   |
| **Prix / Cond.**      | Prix de vente unitaire de l'article                                                                                                                                                                                           |
| **Unités / Cond.**    | Nombre d'unités par conditionnement                                                                                                                                                                                           |
| **Cond. total**       | Nombre total de conditionnements dans votre dépôt                                                                                                                                                                             |
| **Cond. utilisables** | Nombre de conditionnements disponibles (pas encore alloués à d'autres livraisons)                                                                                                                                            |
| **Cond. alloué(s)**   | Nombre total de conditionnements à livrer                                                                                                                                                                                     |
| **[Unité] alloués**   | Nombre d'unités à livrer                                                                                                                                                                                                      |
| **Bloqué**            | Indique si un lot est bloqué ou non. Vous ne pouvez pas livrer un lot bloqué.                                                                                                                                                 |

Un pied de page fixe en bas de la vue détaillée affiche le **volume total** de toute la livraison, calculé à partir du volume par conditionnement et de la quantité de chaque ligne.

Si le statut de la livraison sortante est `CRÉÉ`, le tableau contient aussi une dernière ligne, la ligne réservée.
La ligne réservée est utilisée lorsque la quantité que vous livrez est supérieure à votre stock disponible.

![List of available batch numbers](images-fr/os_additem_listofbatches.png)

Vous pouvez livrer les articles de type vaccin en doses lorsque la préférence de dépôt [Afficher et gérer les vaccins par dose](/fr/docs/manage/facilities/#preferences-du-depot) est activée. Dans ce cas, les colonnes de quantité suivantes s'affichent à la place lorsque vous livrez un vaccin :

| Colonne               | Description                                                                                                                 |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **Doses / [unité]**   | Le nombre de doses par unité                                                                                                |
| **Doses total**       | Nombre total de doses en stock dans votre dépôt                                                                             |
| **Doses utilisables** | Nombre total de doses disponibles pour la livraison (certaines peuvent être allouées à d'autres livraisons pas encore expédiées) |
| **Doses allouées**    | Nombre total de doses à livrer                                                                                              |

![List of available batch numbers with doses](images-fr/os_additem_listofbatches_with_doses.png)

Lorsque la préférence de dépôt <a href="/fr/docs/manage/facilities/#preferences-du-depot">Afficher les statuts PCV et permettre leur modification</a> est activée, vous pouvez modifier directement le statut PCV d'une ligne de stock :

![Edit VVM status](images-fr/os_edit_vvm_status.png)

<div class="remarque">Le statut n'est enregistré que si vous distribuez du stock de cette ligne de stock</div>

### Livrer une quantité d'unités

Par défaut, vous êtes invité à livrer une quantité d'**unités**, quelle que soit la taille du conditionnement (nombre d'unités dans un conditionnement).

Lorsque vous saisissez un nombre dans le champ `Livrer`, le système choisit automatiquement le ou les numéros de lot dont la date d'expiration est la plus proche (logique « premier expiré, premier sorti » ou FEFO).

<div class="remarque">Il existe un cas particulier lorsque vous livrez un vaccin et que la préférence <a href="/fr/docs/manage/facilities/#preferences-du-depot">Classer les lots utilisables par statut PCV, puis par date d'expiration</a> est activée.<br/><br/>

Dans ce cas, les lignes de stock sont allouées dans l'ordre numérique de la propriété « Niveau » du statut PCV (distincte du stade PCV, voir la <a href="https://docs.msupply.org.nz/cold_chain_equipment:configure?s[]=vvm&s[]=status#priority_of_vvm_status">documentation</a> pour plus de détails). Si plusieurs lignes ont le même niveau de statut PCV, c'est la ligne qui expire en premier parmi elles qui est choisie (règles FEFO habituelles).</div>

<div class="imagetitle">
Dans l'exemple ci-dessous, nous livrons 11 unités de l'article. Les 11 unités seront prélevées dans le même lot (troisième ligne). Les deux premiers lots n'ont pas été sélectionnés car ils sont expirés. Une coche dans la colonne de gauche indique les lignes disponibles pour l'allocation automatique.
</div>

![additem!](images-fr/os_additem_issueunits.png)

<div class="imagetitle">
Dans cet autre exemple, nous livrons 150 unités. Le système sélectionne trois lots avec des tailles de conditionnement différentes. 
</div>

![additem!](images-fr/os_additem_issueunitsthreebatches.png)

Notez que dans cette liste, les lots disponibles pour la sélection sont affichés en premier et les lots qui ne le sont pas (bloqués ou sans stock disponible) sont affichés en dessous, en gris.

#### Avertissements

Vous pouvez voir un ou plusieurs messages d'avertissement sur cet écran :

![placeholder warning!](images-fr/os_warning_placeholder.png)

Cet avertissement vous signale qu'il n'y a pas assez de stock disponible pour répondre à votre demande. Une quantité réservée est ajoutée automatiquement pour que vous puissiez garder une trace de la quantité demandée pendant que vous ajoutez du stock (par exemple au moyen d'une commande interne ou d'une livraison entrante).

Cette image montre aussi l'avertissement qui vous signale que certaines lignes de stock sont expirées ; c'est peut-être pour cette raison que le système n'a pas alloué automatiquement certaines lignes de stock.
Vous pouvez toutefois choisir manuellement ces lignes et livrer le stock expiré !

![pack sizes warning!](images-fr/os_warning_pack_sizes.png)

Cet avertissement vous indique qu'en raison des tailles de conditionnement disponibles, le système a arrondi la quantité demandée à la hausse. Dans cet exemple, il n'existe aucune taille de conditionnement inférieure à `5`. Des conditionnements de `12` sont toutefois disponibles : lorsque `3` comprimés sont demandés, le système arrondit donc la demande à `1` conditionnement de `12`.

![pack sizes warning!](images-fr/os_warning_no_quantity.png)

Si vous ajoutez un article, oubliez de saisir une quantité à livrer et cliquez sur `Sauvegarder`, ce message d'avertissement s'affiche à côté des boutons. Il vous informe qu'il n'y a pas de quantité à livrer ; vous pouvez alors cliquer à nouveau sur `Sauvegarder` pour confirmer que vous vouliez saisir `0`. Dans ce cas, la fenêtre se ferme et une ligne réservée est ajoutée à la livraison. Vous pourrez modifier la ligne plus tard et ajouter une quantité. Attention : si vous oubliez d'ajouter une quantité et que vous confirmez la livraison comme allouée, cette ligne sera supprimée !

### Livrer une quantité de conditionnements

Vous pouvez choisir de livrer une quantité de **conditionnements**. Pour cela, changez la valeur de la liste déroulante.

<div class="imagetitle">
Imaginons que votre client ne veuille que des conditionnements de 12 unités. Vous pouvez changer la liste déroulante `Unités` de l'unité de l'article (ex. `Sachet`) à `Cond. de 12`. 
</div>

![Alt Text](images-fr/os_additem_switchtopack_1.png)

![Alt Text](images-fr/os_additem_switchtopack_2.png)

Il vous est maintenant proposé de livrer un nombre de conditionnements de 12 unités. Seuls les numéros de lot dont la taille de conditionnement est de 12 unités seront livrés automatiquement. Vous pouvez voir que la coche de la première colonne a changé pour indiquer les lignes qui seront allouées automatiquement (vous pouvez toutefois toujours demander manuellement un nombre de conditionnements pour les autres lignes si nécessaire !).

<div class="remarque">
Si vous aviez déjà saisi une quantité d'unités et que vous passez à une quantité de conditionnements, la quantité d'unités est automatiquement convertie en la quantité de conditionnements correspondante.  
</div>

![Alt Text](images-fr/os_issuepacks_1.png)

Passez ensuite aux conditionnements

![Alt Text](images-fr/os_issuepacks_2.png)

Cela change la valeur `Livrer` tout en conservant la quantité totale :

![Alt Text](images-fr/os_issuepacks_3.png)

Lorsqu'une taille de conditionnement est sélectionnée, les lignes de stock dont la taille de conditionnement est différente ne sont pas allouées automatiquement.

### Allocation manuelle

Que vous ayez choisi de livrer une quantité d'unités ou de conditionnements, vous pouvez toujours modifier manuellement la quantité au niveau du numéro de lot avant d'appuyer sur `Sauvegarder`.

Il vous suffit de saisir ou de modifier la quantité dans la colonne `Cond. alloué(s)`.

Les totaux en bas de la fenêtre sont automatiquement mis à jour avec la nouvelle quantité.

<div class="remarque">
 <b></b> Lorsque vous allouez des quantités au niveau du numéro de lot, la quantité saisie est toujours une quantité de conditionnements. 
</div>

![Allocation des quantités dans une livraison sortante](images-fr/os_additem_manualallocation_1.png)

<figure>
<img src="images/os_additem_manualallocation_2.png" style="width:100%" alt="Allocation manuelle d'un lot dans une livraison sortante">
<figcaption align="center"><i>Allocation manuelle de 5 conditionnements du lot B_EXP_01</i></figcaption>
</figure>

### Livrer quand il n'y a pas assez de stock (ligne réservée)

Si la quantité à livrer est supérieure au stock total disponible sur l'ensemble des lignes disponibles, la quantité à livrer est automatiquement placée dans le champ `ligne réservée`, en bas de la liste des numéros de lot disponibles.

Les lignes réservées peuvent être allouées plus tard, à l'arrivée de nouveau stock. Toutefois, toutes les lignes de la livraison doivent être allouées avant de confirmer l'allocation.

<div class="imagetitle">
Comme il n'y a pas de stock disponible pour <i>050457 Amoxicillin Dry Powder for Suspension 125mg/5ml Bot/100ml</i>, le système place 120 flacons dans le champ de la ligne réservée. 
</div>

![Alt Text](images-fr/os_additem_placeholder.png)

Lorsque vous consultez une livraison sortante, vous pouvez voir si une ligne n'a pas été allouée ou a été partiellement allouée lorsqu'elle est mise en évidence (une ligne teintée avec une barre colorée sur son bord gauche, et `Non alloué` dans la colonne `Lot`).

![Alt Text](images-fr/os_placeholderlines.png)

### Confirmer l'article et la quantité

Lorsque la quantité vous convient, vous pouvez appuyer sur :

- le bouton `Sauvegarder`. Vous êtes redirigé vers la vue de la livraison sortante et votre article a été ajouté à la liste

- le bouton `Sauvegarder & Suivant` pour ajouter un autre article tout de suite
- le bouton `Annuler` si vous ne voulez plus ajouter l'article à la livraison sortante

## Ajouter des lignes à une livraison sortante avec une liste maîtresse

Appuyez sur le bouton `Utiliser une liste maîtresse` (coin supérieur droit).

![Add Item button](images-fr/os-add-from-master-list-button.png)

Une nouvelle fenêtre `Listes maîtresses` s'ouvre. Elle vous permet de sélectionner la liste maîtresse souhaitée. Cliquez simplement sur l'une des listes (si vous en avez).
Notez que les listes affichées sont celles qui sont visibles pour le client de la livraison.

![Add Item button](../../../images/add-item-master-lists-fr.png)

Sélectionnez la liste et cliquez sur `Sauvegarder`. Il n'y a pas de demande de confirmation : les lignes sont ajoutées immédiatement.

Des lignes non allouées (lignes réservées) sont alors ajoutées à votre livraison, qui ressemble alors à ceci :

![Add Item button](images-fr/os-after-master-list.png)

Comme vous pouvez le voir, toutes les quantités sont à zéro. Vous pouvez suivre les étapes de modification de ces lignes décrites ci-dessus.

## Modifier une ligne de livraison sortante

Pour modifier une ligne de livraison, appuyez dessus. La fenêtre `Modifier article` s'affiche. Elle est identique à la fenêtre `Ajouter un article`, sauf que l'article est déjà choisi.

### Modifier une ligne de livraison

<div class="remarque">
 <b></b> Vous pouvez modifier une ligne de livraison si la livraison n'a pas encore atteint le statut <code>Expédié</code>. 
</div>

1. Ouvrez la livraison sortante que vous voulez modifier.
2. Appuyez sur la ligne que vous voulez modifier. Une fenêtre identique à `Ajouter un article` s'affiche. À cette étape, vous pouvez :
   - modifier le champ principal `Livrer`
   - ou modifier le nombre de conditionnements au niveau du numéro de lot

<div class="remarque">
 <b></b> Lorsque vous modifiez une ligne de livraison, vous ne pouvez pas changer l'article. Vous devez supprimer la ligne de livraison et en créer une nouvelle. 
</div>

### Supprimer une ligne de livraison

1. Ouvrez la livraison sortante que vous voulez modifier.
2. Sélectionnez la ou les lignes que vous voulez supprimer en cochant la ou les cases sur le côté gauche de la liste.
3. Cliquez sur le bouton `Supprimer` qui apparaît en bas de la page.

![Outbound Shipment: delete line](images-fr/delete_os_line.png)

<div class="conseil">
 <b></b> Vous pouvez supprimer plusieurs lignes à la fois. Vérifiez bien ce qui est sélectionné avant d'effectuer la suppression. 
</div>

## Traiter une livraison sortante

### Allouer une livraison sortante

L'allocation consiste à affecter un ou plusieurs numéros de lot de l'inventaire à une ligne de livraison. Autrement dit, vous affectez du stock à votre livraison. Une fois alloué, le stock est réservé pour la livraison, et donc pour votre client.

Il y a 2 façons principales d'allouer une ligne de livraison :

1. Lorsque vous ajoutez des articles, le système affecte automatiquement du stock à la nouvelle ligne de livraison quand vous saisissez une quantité. Si vous n'avez pas assez de stock, le système ajoute des lignes réservées (lignes non allouées).

2. Action groupée `Allocation automatique` : sélectionnez les lignes que vous voulez allouer en cochant les cases sur le côté gauche de la liste

3. Cliquez sur le bouton `Allocation automatique` qui apparaît en bas de la page. Le système vérifie s'il y a du stock disponible pour chaque ligne sélectionnée et les alloue selon la logique « premier expiré, premier sorti » (FEFO). Une notification vous indique si l'opération a réussi ou non.

<div class="remarque">
Vous ne pourrez pas traiter votre livraison sortante si elle contient des lignes non allouées (lignes de livraison sans numéro de lot affecté) dont la quantité est supérieure à 0. Vous pouvez attendre l'arrivée de nouveau stock ou supprimer les lignes réservées. Les lignes non allouées dont la quantité est 0 sont automatiquement supprimées lors de l'allocation.
</div>

### Confirmer l'allocation d'une livraison sortante

Une fois toutes les lignes de votre livraison allouées, vous pouvez **confirmer l'allocation** :

- Le statut actuel de la livraison doit être `CRÉÉ`
- Un ou plusieurs numéros de lot doivent être affectés aux lignes. Vous ne pourrez pas confirmer l'allocation si votre livraison contient des lignes sans numéro de lot affecté (lignes réservées).

Pour confirmer l'allocation, appuyez sur le bouton `Confirmer Alloué`.

Une fois l'allocation confirmée :

- Le statut de la livraison est `ALLOUÉ`
- Vous êtes maintenant invité à confirmer le prélèvement avec le bouton `Confirmer Prélevé`
- Tous les articles et leurs quantités sont réservés, ce qui signifie qu'ils ne sont plus disponibles pour une allocation
- Vous pouvez imprimer un **bordereau de prélèvement** à envoyer à votre entrepôt pour qu'il commence à préparer la livraison

### Confirmer le prélèvement d'une livraison sortante

Le prélèvement désigne le processus par lequel les articles sont prélevés un par un dans un site de distribution (généralement un entrepôt ou une pharmacie).

Une fois une livraison allouée, l'étape suivante consiste à aller chercher les articles pour préparer la livraison proprement dite. Pour vous aider, vous pouvez générer un **bordereau de prélèvement**. Un bordereau de prélèvement indique :

- Les articles à prélever
- La quantité et les numéros de lot de chaque article
- L'emplacement des articles, si vous gérez votre inventaire avec des emplacements de stockage

Une fois tous les articles prélevés et emballés, vous pouvez confirmer le prélèvement de la livraison pour indiquer qu'elle est prête à être expédiée. Une fois le statut passé à `PRÉLEVÉ`, les articles ne font plus partie de votre inventaire et ne peuvent plus être alloués à d'autres livraisons.

Pour confirmer qu'une livraison a été prélevée, appuyez sur le bouton `Confirmer Prélevé`.

Une fois le prélèvement confirmé :

- Le statut de la livraison est maintenant `PRÉLEVÉ`
- Vous êtes maintenant invité à confirmer l'expédition avec le bouton `Confirmer Expédié`
- Si votre client utilise également mSupply, une **livraison entrante** a été générée et est maintenant visible par votre client

À ce stade, vous pouvez encore modifier les lignes de la livraison, ajouter des articles ou supprimer des lignes existantes. Toutefois, si le prélèvement a été confirmé, veillez à informer votre site de distribution de toute modification pour qu'il puisse s'assurer que la livraison est toujours correcte.

### Confirmer l'expédition d'une livraison sortante

La dernière étape pour livrer du stock avec une livraison sortante consiste à confirmer que le stock a été expédié. C'est une étape essentielle car, une fois les articles confirmés comme expédiés, ils ne font plus partie de vos enregistrements d'inventaire.

Pour confirmer qu'une livraison sortante a été expédiée, appuyez sur le bouton `Confirmer Expédié`.

Une fois l'expédition confirmée :

- Le statut de la livraison est maintenant `EXPÉDIÉ`
- Les articles ne font plus partie de votre inventaire
- Vous ne pouvez plus modifier les lignes de la livraison
- Vous ne pouvez plus supprimer la livraison
- Vous pouvez imprimer un **bon de livraison** ou une **facture**

### Suivre l'avancement des livraisons sortantes

Si votre client utilise également mSupply, vous pouvez voir quand il reçoit vos livraisons :

- le statut devient `LIVRÉ` lorsque votre client confirme que la livraison a été livrée
- le statut devient `REÇU` lorsque votre client a reçu les articles. Les articles font désormais partie de son inventaire.
- le statut devient `VÉRIFIÉ` lorsque la livraison a été vérifiée par votre client.

## Traiter le retour de stock d'une livraison sortante

Il arrive que du stock envoyé avec une livraison sortante doive être retourné. Pour cela, vous pouvez créer un [retour client](/fr/docs/distribution/customer-returns/).

1. Ouvrez la livraison sortante pour laquelle vous souhaitez traiter le retour d'une partie ou de la totalité du stock
2. Vérifiez que le statut est au moins `EXPÉDIÉ`
3. Sélectionnez la ou les lignes dont vous voulez traiter le retour en cochant la ou les cases à droite de la liste
4. Cliquez sur le bouton `Retourner les lignes sélectionnées` qui apparaît en bas de la page.

### Sélectionner la quantité retournée

Une fenêtre s'ouvre, contenant chaque ligne que vous avez sélectionnée pour le retour :

| Colonne               | Description                                                                                                 |
| :-------------------- | :---------------------------------------------------------------------------------------------------------- |
| **Code**              | Code de l'article                                                                                           |
| **Nom**               | Nom de l'article                                                                                            |
| **Lot**               | Numéro de lot. C'est une désignation donnée aux produits fabriqués au cours d'un même cycle de fabrication. |
| **Date d'expiration** | Date d'expiration du lot (format : MM/AAAA)                                                                 |
| **Unités / Cond.**    | Nombre d'unités par conditionnement                                                                         |
| **Cond. alloué(s)**   | Nombre de conditionnements livrés dans la livraison sortante                                                |
| **Cond. retourné(s)** | Nombre de conditionnements à retourner                                                                      |

Les valeurs de `Cond. retourné(s)` sont initialement à `0` : vous pouvez les modifier pour retourner une partie ou la totalité du stock disponible.

#### Avertissements

Si vous oubliez de saisir une valeur dans `Cond. retourné(s)` pour toutes les lignes et que vous cliquez sur `Étape suivante`, ce message d'avertissement s'affiche. Vous devez saisir une quantité retournée pour au moins une ligne. Vous pouvez cliquer sur `Annuler` si vous ne voulez plus traiter le retour de ce stock.

![Select quantity warning](images-fr/os_selectquantity_warning.png)

### Indiquer les raisons

Lorsque les quantités retournées vous conviennent, vous pouvez cliquer sur `Étape suivante`. La liste des lignes est filtrée pour ne contenir que les lignes pour lesquelles vous avez saisi une quantité retournée. Dans cette vue, vous pouvez saisir une raison pour le retour de chaque ligne, ainsi qu'un commentaire.

![Return lines](images-fr/os_return_lines_modal.png)

### Confirmer

Lorsque les quantités et les raisons vous conviennent, vous pouvez appuyer sur :

- le bouton `OK`. Un retour client est créé et vous êtes redirigé vers celui-ci.
- le bouton `Précédent`, pour revenir à l'étape `Sélectionner la quantité`

## Voir une livraison sortante

Chaque lot de la livraison est affiché sur sa propre ligne. (L'interrupteur `Grouper par article` des versions précédentes n'est pas disponible.)

Si vous manquez de place sur votre écran, ou si certaines des colonnes affichées ne vous intéressent pas, vous pouvez masquer des colonnes dans cette vue.

Cliquez sur le bouton `Modifier les colonnes` (une icône) en haut à droite du tableau. La liste des colonnes disponibles s'affiche : cliquez sur l'icône en forme d'œil d'une colonne pour l'afficher ou la masquer. Vous pouvez également déplacer et épingler des colonnes, et utiliser `Afficher tout`, `Cacher tout` ou `Réinitialiser l'ordre`. Les options choisies sont enregistrées pour le navigateur actuel : la prochaine fois que vous consulterez une livraison sortante, vous ne verrez que les colonnes sélectionnées.

![Hide column button](../../../images/table_filter_button-fr.png)
