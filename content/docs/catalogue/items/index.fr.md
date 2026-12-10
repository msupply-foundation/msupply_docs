+++
title = "Articles"
description = "Consulter les articles."
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 52
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Gérer votre catalogue"
toc = true
top = false
+++

Un article dans Open mSupply est généralement un produit que vous achetez auprès d'un fournisseur, que vous gardez en stock et que vous fournissez à un client.
Depuis le menu **Articles**, vous pouvez voir tous les articles qui sont actuellement visibles dans votre dépôt. La visibilité des articles est contrôlée par les listes maîtresses dans Open mSupply. L'article doit figurer sur une liste visible dans votre dépôt pour être visible.

## Visualiser la liste des articles

Dans le panneau de navigation, appuyez sur `Catalogue` > `Articles` pour afficher la liste des articles :

![Navigation articles](images-fr/cat_gotoitems.png)

Vous pouvez voir tous les articles qui sont disponibles pour utilisation par votre dépôt :

La liste des articles est divisée en 7 colonnes :

| Colonne               | Description                                                                                                                                                     |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code**              | Code assigné à cet article dans mSupply                                                                                                                         |
| **Nom**               | C'est le nom par lequel mSupply fera référence à l'article                                                                                                      |
| **Listes maîtresses** | Les listes maîtresses sur lesquelles figure l'article                                                                                                           |
| **Unité**             | L'unité de mesure pour l'article                                                                                                                                |
| **Stock total**       | Combien de stock est physiquement dans votre dépôt                                                                                                              |
| **CMM**               | Consommation Mensuelle Moyenne. C'est combien de stock votre dépôt utilise chaque mois en moyenne (basé sur un nombre configurable de mois, par défaut 3 mois). |
| **Couverture actuelle (mois)** | Nombre de mois de consommation restant avec le stock actuel. Ceci est calculé comme : `Stock total en Dépôt / CMM`.                                             |

Si des champs personnalisés sont configurés pour les articles, chacun dispose également d'une colonne.

![Liste des articles](images-fr/cat_itemslist.png)

Pour trouver un article, saisissez une partie de son code ou de son nom dans le filtre `Code ou nom`. Cliquez sur `Ajouter un filtre` pour filtrer par niveau de stock, mois de stock, liste maîtresse ou articles à risque, et sur `Réinitialiser` pour supprimer les filtres.

## Visualiser les détails d'un article

Pour voir les détails d'un article, appuyez simplement dessus. Une nouvelle fenêtre s'ouvre :

![Détail de l'article](images-fr/cat_itemdetail.png)

En haut de l'écran, vous pouvez voir les informations suivantes :

- **Stock présent dans le dépôt** : Combien de stock est actuellement dans votre dépôt
- **Consommation mensuelle moyenne (CMM)** : Consommation Mensuelle Moyenne. C'est combien de stock votre dépôt utilise chaque mois en moyenne (basé sur un nombre configurable de mois, par défaut 3 mois).
- **Mois de stock** : Nombre de mois de consommation restant avec le stock actuel. Ceci est calculé comme : `Stock en Dépôt / CMM`.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous avons 20 219 unités d'Acide Acétylsalicylique disponibles dans notre dépôt. La consommation moyenne est de 3 443,67 unités par mois ce qui signifie qu'il y a l'équivalent de 5,87 mois de stock dans l'inventaire.
</div>

![En-têtes détails article](images-fr/cat_itemdetailsheaders.png)

Il y a plusieurs onglets dans la partie inférieure de l'écran : Général, Dépôt, Listes maîtresses, Grand livre, Article auxiliaire, Codes-barres, Champs personnalisés et Journal. Sur le [Serveur Central](../../getting-started/central-server/), il y a également un onglet Variantes.

Les onglets Général et Dépôt affichent les détails de l'article : vous ne pouvez pas les modifier ici.

### Général

L'onglet général inclut les informations de base sur l'article, notamment :

**Détails**

- **Nom** : C'est le nom par lequel mSupply fera référence à l'article
- **Code** : Ceci doit être unique pour chaque article et est un raccourci utile pour faire référence aux articles
- **Unité** : L'unité que vous utilisez pour cet article. Il est utile de distinguer les articles que vous émettez par paquet (ex. gouttes pour les yeux) des articles que vous émettez par volume (ex. liquides oraux)
- **Teneur en principes actifs** : Pour un médicament, la concentration de ses ingrédients actifs (ex. pour Amoxilline 250mg, la teneur est 250mg)
- **Dose Définie Journalière (DDJ)** : La dose de maintenance moyenne supposée par jour pour un médicament utilisé pour son indication principale chez les adultes
- **Type** : Le type d'article (ex. Stock ou Service)
- **Vaccin** : `Oui` si cet article est un vaccin, sinon `Non`
- **Doses (total)** : Pour les vaccins, le nombre de doses par flacon. Affiché uniquement pour les vaccins.

**Catégories**

- **Catégorie ATC** : ATC signifie Anatomique, Thérapeutique, Chimique et est une méthode de classification des entités, et de les identifier par catégorie
- **Nom universel** : si l'article est lié à la [base de données universelle de codes de médicaments](https://codes.msupply.foundation/), ceci montre le nom universel, ou générique pour l'article donné
- **Code universel** : de même, le code alloué à l'article de code de médicament universel

**Entreposage**

- **Type d'équipement frigorifique** : Le type d'emplacement auquel cet article est restreint. Utilisé pour les articles devant être stockés dans un type d'emplacement spécifique, tel que le stockage à froid.

**Conditionnement**

- **Unités / Cond. (défaut)** : C'est la taille de conditionnement par défaut qui sera assignée au stock entrant lors de sa réception
- **Unités / Cond. externe** : Le nombre d'unités dans un carton (conditionnement externe). Pas le nombre de conditionnements de taille préférée dans un carton.
- **Volume / Cond. (m³)** : Le volume par défaut par conditionnement de taille préférée, en mètres cubes. C'est le volume qui sera utilisé par défaut lors de la réception des marchandises. Il correspond généralement au volume d'un carton divisé par le nombre de conditionnements de taille préférée dans un carton.
- **Volume / Cond. externe** : Le volume par défaut d'un paquet de taille de conditionnement externe de cet article
- **Poids / Cond. (kg)** : Le poids d'un conditionnement de taille préférée en kg

### Dépôt

L'onglet Dépôt affiche les configurations spécifiques à votre dépôt actuel pour cet article. Chaque dépôt peut avoir des valeurs différentes.

![Onglet dépôt détail article](images-fr/item_store_properties.png)

**Tarification**

- **Prix de vente par conditionnement** : C'est le prix de vente par défaut à définir sur un nouveau stock à son arrivée dans votre dépôt. Ce paramètre est prioritaire sur la `Marge` si les deux sont définis.
- **Marge** : C'est la marge par défaut, en pourcentage, qui sera appliquée à cet article sur les Livraisons Entrantes pour calculer le prix de vente

**Commandes en cours**

- **Ignorer lors des commandes** : Si la valeur est `Oui`, l'article n'est pas inclus dans les commandes de ce dépôt

### Listes maîtresses

Cet onglet liste les listes maîtresses associées à cet article.

![Onglet listes maîtresses du détail de l'article](images-fr/cat_itemmasterlists.png)

### Grand livre

L'onglet grand livre de l'article montre un historique des transactions dans ce dépôt pour l'article.

![Registre des mouvements de stock pour Ibuprofène 200mg comprimés](images-fr/item_ledger.png)

Le grand livre est divisé en 17 colonnes :

| Colonne                       | Description                                                   |
| :---------------------------- | :------------------------------------------------------------ |
| **Type**                      | Le type de la transaction                                     |
| **Numéro**                    | Le numéro de facture (expédition) de la transaction           |
| **Date**                      | La date à laquelle la transaction a été confirmée             |
| **Heure**                     | L'heure à laquelle la transaction a été confirmée             |
| **Nom**                       | Le nom du client ou fournisseur                               |
| **Statut**                    | Le statut de la transaction                                   |
| **Date d'expiration**         | La date d'expiration de la ligne de stock                     |
| **Lot**                       | Le numéro de lot de la ligne de stock                         |
| **Unités / Cond.**            | La taille du conditionnement                                  |
| **Nombre de cond.**           | Le nombre de conditionnements dans la transaction             |
| **Variation (unités)**        | La variation du stock due à la transaction, en unités         |
| **Stock final**               | Le solde de la ligne de stock                                 |
| **Coût / Cond.**              | Le coût du conditionnement                                    |
| **Prix / Cond.**              | Le prix de vente du conditionnement                           |
| **Total avant taxe**          | Le coût total de la transaction avant taxe (en devise locale) |
| **Raison**                    | La raison de l'ajustement (si requis)                         |
| **Utilisateur**               | L'utilisateur qui a effectué la transaction                   |

### Filtrer le grand livre par transactions

Vous pouvez filtrer le grand livre par la date et l'heure, le type ou le statut de la transaction. Ceci est utile quand vous devez réviser un ensemble spécifique de transactions qui répondent à certains critères.

![Filtre article](images-fr/ledger_filter.png)

Le filtre `Date / heure` est toujours présent. Cliquez sur `Ajouter un filtre` pour ajouter un filtre Type ou Statut, et sur `Réinitialiser` pour supprimer les filtres. La liste se met à jour pour montrer les transactions du grand livre qui correspondent.

## Articles auxiliaires

L'onglet **Article auxiliaire** de la vue détaillée de l'article vous permet de configurer les fournitures supplémentaires qui doivent être proposées automatiquement chaque fois que cet article figure dans une commande interne.

Les vaccins en sont un cas d'usage courant : commander un vaccin nécessite aussi des seringues, des boîtes de sécurité, du diluant et des tampons alcoolisés. Une fois la configuration faite ici, tout dépôt qui ajoute le vaccin à une commande interne se verra automatiquement proposer d'inclure les bonnes quantités de ces fournitures, sans aucun calcul manuel.

![Onglet Article auxiliaire](images-fr/ancillary_tab.png)

<div class="note">
Tous les dépôts voient l'onglet Article auxiliaire, mais vous ne pouvez ajouter, modifier ou supprimer des articles auxiliaires que sur le <a href="../../getting-started/central-server/">Serveur Central</a>. Les modifications qui y sont faites sont synchronisées automatiquement vers tous les dépôts.
</div>

### Ajouter un article auxiliaire

Cliquez sur le bouton `Ajouter article auxiliaire` dans le coin supérieur droit de l'onglet ; la fenêtre `Article auxiliaire` s'ouvre :

![Fenêtre d'ajout d'un article auxiliaire](images-fr/ancillary_add_modal.png)

1. Dans le champ **Article auxiliaire**, recherchez et sélectionnez la fourniture auxiliaire que vous souhaitez lier à cet article.
2. Saisissez le **Ratio** qui indique combien d'unités de la fourniture auxiliaire sont nécessaires par unités de cet article. Le ratio se saisit sous la forme `x:y`, où `x` est la quantité de l'article principal et `y` la quantité de la fourniture auxiliaire.

<div class="imagetitle">
Par exemple, un ratio de <code>1 : 1.1</code> signifie qu'il faut 1,1 seringue par dose de vaccin, ce qui tient compte de 10 % de déperdition. Un ratio de <code>100 : 1</code> signifie qu'il faut 1 boîte de sécurité pour 100 vaccins.
</div>

3. Cochez **Exclure la déperdition de l'article principal** lorsque l'article auxiliaire n'est pas perdu en même temps que l'article principal. Par exemple, les seringues d'un vaccin soumis à une déperdition liée aux flacons ouverts : elles sont alors commandées pour la quantité de l'article principal diminuée de son taux de déperdition, plutôt que pour chaque unité.
4. Cliquez sur `Sauvegarder`, ou sur `Sauvegarder & Suivant` pour en ajouter un autre.

L'article auxiliaire apparaît maintenant dans le tableau :

![Liste des articles auxiliaires](images-fr/ancillary_list.png)

| Colonne                                          | Description                                                               |
| :----------------------------------------------- | :------------------------------------------------------------------------ |
| **Article auxiliaire**                           | Le nom de l'article auxiliaire                                            |
| **Code**                                         | Le code de l'article auxiliaire                                           |
| **Ratio**                                        | Le rapport de quantité entre cet article et la fourniture auxiliaire      |
| **Exclure la déperdition de l'article principal** | Indique si la déperdition de l'article principal est exclue               |
| **Supprimer**                                    | Cliquez sur l'icône de corbeille pour retirer cet article auxiliaire      |

Pour modifier un article auxiliaire, cliquez sur sa ligne : la même fenêtre s'ouvre avec ses détails déjà remplis.

### Taux de déperdition propre

Lorsque cet article est lui-même l'article auxiliaire d'un autre article, l'onglet affiche aussi un champ **Taux de déperdition propre** (%). Il s'agit de la déperdition propre à l'article lorsqu'il est commandé comme fourniture auxiliaire, par exemple des seringues cassées ou tombées. Elle s'ajoute à ce que commande chaque lien auxiliaire, partout où l'article est lié. Il ne peut être modifié que sur le Serveur Central.

<div class="tip">
Les fournitures auxiliaires peuvent s'enchaîner. Par exemple, les seringues peuvent elles-mêmes avoir des boîtes de sécurité comme fourniture auxiliaire. Lorsqu'un vaccin figure dans une commande, le système calcule automatiquement les quantités nécessaires pour toute la chaîne.
</div>

---

## Variantes d'Articles

Sur le [Serveur Central Open mSupply](../../getting-started/central-server/), un onglet **Variantes** est disponible. Cet onglet vous permet de configurer des variations de l'article, telles que différents fabricants ou tailles de conditionnement.

![onglet variantes](images-fr/variants_tab.png)

Chaque variante s'affiche sous forme de carte avec son type d'emplacement, son fabricant, son type de VVM, ses niveaux de conditionnement et ses groupes.

### Ajouter une Variante d'Article

Pour créer une nouvelle Variante d'Article, cliquez sur le bouton `Ajouter une variante` dans le coin supérieur droit.

![bouton ajouter variante](images-fr/add_variant_button.png)

Cela ouvre la fenêtre `Ajouter une variante`. Entrez un nom pour la variante (obligatoire) et ses détails : type d'emplacement, fabricant et type de VVM.

![fenêtre ajouter variante](images-fr/add_item_variant_modal.png)

Les types d'emplacement sont configurés comme [Types d'Emplacement](https://docs.msupply.org.nz/items:item_locations?s[]=location&s[]=type#location_types) sur le Serveur Central mSupply. Les [Fabricants](https://docs.msupply.org.nz/names:adding_and_editing?s[]=manufacturers#adding_a_customer_supplier_manufacturer_donor_or_benchmark) sont également gérés dans mSupply.

**Conditionnement**

Différents établissements travaillent à différents niveaux de conditionnement, ex. un entrepôt peut travailler en cartons, tandis qu'une clinique travaille en boîtes ou unités individuelles. Dans la section Conditionnement, vous pouvez définir le nom, la taille du conditionnement (unités par conditionnement) et le volume par unité (en litres) pour les différents niveaux de conditionnement d'une variante d'article.

Cliquez sur `Sauvegarder` pour ajouter la variante.

Lors de l'introduction d'une nouvelle ligne de stock, les utilisateurs sélectionneront la Variante d'Article appropriée (ex. selon le fabricant) via le panneau de sélection de Variante d'Article. Ce panneau affiche les variantes sous forme de cartes cliquables indiquant le nom de la variante, le fabricant et le type de VVM (pour les vaccins). Une option `Non, saisir les valeurs manuellement` est également disponible si vous devez saisir des informations ne correspondant pas à une variante existante. Si vous avez configuré un niveau de conditionnement pour cette variante, avec une taille de conditionnement correspondant à celle de la ligne de stock, Open mSupply définira automatiquement le `Volume / Cond. (m³)` de la ligne de stock, sur la base du `Volume / Unité (L)` défini ici.

Le panneau de sélection de Variante d'Article est disponible lors de l'ajout ou de la modification de lignes dans les Livraisons Entrantes, lors de l'ajout de stock et dans les modifications de lignes d'inventaire.

### Modifier une Variante d'Article

Pour modifier une Variante d'Article, cliquez sur l'icône `Modifier` (crayon) en haut de la carte de la variante.

![bouton modifier variante](images-fr/item_variant_edit_button.png)

Cela ouvre la fenêtre `Modifier la Variante`, avec les détails existants pré-remplis. Faites les changements nécessaires, et cliquez sur `Sauvegarder` pour mettre à jour la variante.

![fenêtre modifier variante](images-fr/edit_item_variant_modal.png)

### Supprimer une Variante d'Article

Pour supprimer une Variante d'Article, cliquez sur l'icône `Supprimer` (corbeille) en haut de la carte de la variante.

![bouton supprimer variante](images-fr/item_variant_delete_button.png)

Il vous sera demandé de confirmer que vous souhaitez supprimer définitivement la variante. Cliquez sur `Supprimer` pour confirmer, ou `Annuler` si vous ne souhaitez plus supprimer la variante.

<p align="center">
    <img src="images-en/item_variant_confirm_delete.png" width="450">
</p>

### Regroupement d'articles

Vous pouvez également ajouter des articles groupés à chaque Variante d'Article. Ce sont d'autres articles qui sont toujours émis avec cet article, donc les calculs GAPS devraient considérer le stockage requis pour tous les articles du groupe.

<div class="note">
  Les articles groupés ne sont pas implémentés dans les flux de travail de dispensation dans Open mSupply. Vous devez encore dispenser chaque article du groupe séparément.
</div>

Le regroupement se fait au niveau de la Variante d'Article, vous donnant un contrôle fin sur quelles variantes devraient être regroupées ensemble. Par exemple, un vaccin peut seulement pouvoir être regroupé avec un diluant spécifique du même fabricant.

**Ajouter des articles groupés**

Pour regrouper un article avec la variante actuelle, cliquez sur le bouton `Ajouter un article groupé` sous la section `Grouper avec`.

<p align="center">
    <img src="images-en/add_bundled_item.png" width="300">
</p>

Cela ouvre la fenêtre `Grouper avec`. Cliquez sur le champ **Article** pour rechercher l'article que vous souhaitez regrouper avec la variante actuelle.

<p align="center">
    <img src="images-en/add_bundled_item_select_item.png" width="700">
</p>

Après avoir sélectionné l'article, sélectionnez la **Variante** spécifique de cet article et saisissez le **Ratio** : le nombre d'unités de l'article groupé pour chaque unité de cet article.

<p align="center">
    <img src="images-en/add_bundled_item_modal.png" width="700">
</p>

Cliquez sur `Sauvegarder` pour ajouter l'article groupé. Il apparaîtra alors dans la section `Grouper avec`.

![variante d'article avec article groupé](images-fr/item_variant_with_bundled_item.png)

<div class="note">
Vous ne pouvez pas modifier un article groupé. Pour changer sa variante ou son ratio, retirez-le puis ajoutez-le à nouveau.
</div>

**Retirer des articles groupés**

Pour retirer un article groupé, cliquez sur l'icône Supprimer à côté de l'article que vous souhaitez retirer.

![bouton retirer article groupé](images-fr/remove_bundled_item.png)

Il vous sera demandé de confirmer le retrait de l'article groupé. Cliquez sur `Supprimer` pour confirmer, ou `Annuler` si vous ne souhaitez plus le retirer.

<p align="center">
    <img src="images-en/confirm_remove_from_bundle.png" width="450">
</p>

**Variantes d'articles qui font partie de groupes**

Vous n'êtes pas en mesure de regrouper des articles pour une variante d'article qui fait déjà partie d'un autre groupe.

Le bouton `Ajouter un article groupé` sera désactivé, et un titre `Grouper sur` liste les variantes d'articles avec lesquelles cette variante est déjà groupée.

![variante d'article partie d'un autre groupe](images-fr/item_variant_is_bundled.png)
