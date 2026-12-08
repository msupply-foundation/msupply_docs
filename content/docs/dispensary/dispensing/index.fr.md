+++
title = "Dispensation"
description = "Dispenser des articles aux patients."
date = 2022-03-19
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les enregistrements de délivrance servent à délivrer des médicaments aux patients. Un enregistrement de délivrance sort le stock de votre dépôt et enregistre le patient qui l'a reçu, le clinicien, la posologie et l'éventuel paiement.

<div class="note">
<b>Terminologie.</b> Avant la version 3.2 d'Open mSupply, cet écran s'appelait <code>Prescriptions</code>, et les enregistrements de délivrance sont encore appelés <i>prescriptions</i> tout au long de cette page et dans certains messages de l'application. Depuis la version 3.2, l'entrée <code>Prescriptions</code> du menu <code>Dispensaire</code> est un écran distinct dans lequel les prescripteurs enregistrent ce qu'un patient doit recevoir <i>avant</i> la délivrance – voir <a href="/docs/dispensary/prescriptions/">Prescriptions</a>.
</div>

## Afficher les enregistrements de délivrance

Pour utiliser la délivrance, assurez-vous que votre dépôt est configuré en mode `Dispensaire` (voir la documentation des [dépôts virtuels](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) pour savoir comment procéder).

### Ouvrir le menu Délivrance

Choisissez `Dispensaire` > `Délivrance` dans le volet de navigation.

![Menu de navigation Dispensaire avec l'option Délivrance](images-fr/goto_prescriptions.png)

Une liste d'enregistrements de délivrance s'affiche (si vous n'en voyez aucun, vous ne faites probablement que commencer !).

Depuis cet écran, vous pouvez :

- Afficher une liste d'enregistrements de délivrance
- Créer un nouvel enregistrement de délivrance
- Exporter la liste vers un fichier `.csv`

### Liste des enregistrements de délivrance

1. La liste des enregistrements de délivrance est divisée en 6 colonnes :

| Colonne                | Description                                                          |
| :--------------------- | :------------------------------------------------------------------- |
| **Nom**                | Nom du patient                                                       |
| **Statut**             | Statut actuel de la prescription                                     |
| **Numéro**             | Numéro de la prescription                                            |
| **Date de délivrance** | Date de la prescription (la date antidatée, si une date a été fixée) |
| **Référence**          | Référence de la prescription                                         |
| **Commentaire**        | Une icône de commentaire, si la prescription a un commentaire        |

2. La liste peut afficher un nombre fixe de prescriptions par page. Le nombre total de prescriptions est affiché sous la forme `N lignes` en haut à droite de la liste.

![Nombre de lignes indiquant le nombre total de prescriptions de la liste](images-fr/os_list_showing.png)

3. Si vous avez plus de prescriptions que la limite actuelle, vous pouvez naviguer vers les autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche (coin inférieur droit). Les numéros de page ne s'affichent que s'il y a plus d'une page.

![Commandes de navigation entre les pages de la liste des prescriptions, avec les numéros de page et les flèches](images-fr/os_list_pagenumbers.png)

4. Vous pouvez également choisir un nombre différent de lignes à afficher par page dans les paramètres du tableau (l'icône en forme d'engrenage en haut à droite de la liste).

![Paramètres du tableau ouverts depuis l'icône en forme d'engrenage, affichant le choix du nombre de lignes par page](images-fr/rows-per-page-select.png)

### Rechercher une prescription

Les prescriptions peuvent être filtrées par Statut, Référence, Numéro de facture, Date de délivrance et Nom du patient. Les filtres de nom du patient et de date de délivrance sont toujours affichés au-dessus de la liste ; les autres s'ajoutent avec le bouton `Ajouter un filtre`.

![Panneau de filtres des prescriptions, avec des options pour filtrer par Statut, Référence, Numéro de facture, Date de délivrance et Nom du patient](images-fr/prescription_filters.png)

<div class="note">
Le filtre du numéro de facture nécessite une correspondance exacte : rechercher « 1 » ne renverra donc pas les factures 10, 11, 12, etc.
</div>

### Exporter les prescriptions

La liste des prescriptions peut être exportée vers un fichier séparé par des virgules (csv). Cliquez simplement sur le bouton `Exporter CSV` (à droite, en haut de la page) et le fichier sera téléchargé. La flèche à côté du bouton vous permet d'exporter plutôt vers Excel.

![Bouton Exporter CSV, avec sa flèche pour exporter vers Excel](images-fr/export.png)

La fonction d'exportation téléchargera toutes les prescriptions, pas seulement la page actuelle. Les prescriptions sont exportées de la plus récente à la plus ancienne, quel que soit l'ordre de tri du tableau, mais vous pouvez bien sûr facilement trier la liste dans Excel ou dans tout autre programme avec lequel vous ouvrez le fichier .csv.

### Supprimer une prescription

Vous pouvez supprimer une prescription depuis la liste des prescriptions.

1. Sélectionnez la prescription à supprimer en cochant la case à l'extrémité gauche de la liste. Vous pouvez sélectionner plusieurs prescriptions à supprimer. Vous pouvez même toutes les sélectionner à l'aide de la case à cocher principale dans les en-têtes de la liste.
2. Le pied de page `Actions` s'affiche en bas de l'écran lorsqu'une prescription est sélectionnée. Il indique le nombre de prescriptions sélectionnées et les actions possibles. Cliquez sur `Supprimer`.
3. Acceptez la confirmation. Les enregistrements supprimés disparaissent de la liste.

<div class="note">
Vous ne pouvez supprimer que les prescriptions dont le statut est <code>CRÉÉ</code> ou <code>PRÉLEVÉ</code>. Les prescriptions vérifiées peuvent être annulées, mais pas supprimées. Les prescriptions générées à partir d'une <a href="/docs/dispensary/prescriptions/">ordonnance</a> ne peuvent pas être supprimées du tout – voir <a href="#delivrer-une-ordonnance">Délivrer une ordonnance</a>.
</div>

![Étape 1 : sélection d'une prescription dans la liste en cochant sa case](images-fr/prescription_delete_step_1.png)
![Étape 2 : le pied de page Actions apparaît en bas, avec l'option Supprimer mise en évidence](images-fr/prescription_delete_step_2.png)

## Créer un enregistrement de délivrance

1. Allez à `Dispensaire` > `Délivrance`

2. Appuyez sur le bouton `Nouveau record de délivrance`, dans le coin supérieur droit

![Bouton Nouveau record de délivrance dans le coin supérieur droit de la liste des délivrances](images-fr/click_new_prescription.png)

3. La fenêtre `Créer un enregistrement de délivrance` s'ouvre ; vous y recherchez le patient

![Fenêtre Créer un enregistrement de délivrance avec le champ de recherche de patient et les détails facultatifs de la prescription](images-fr/prescription_new_prescription_name.png)

#### Choisir un patient

Dans la fenêtre `Créer un enregistrement de délivrance`, recherchez le patient à l'aide de l'un des champs `Prénom`, `Nom`, `Date de naissance` ou `Identifiant patient`. Les patients correspondants s'affichent au fur et à mesure de la saisie – vous n'avez pas besoin d'entrer le nom complet ou le code. Cliquez sur le patient pour le choisir : l'enregistrement de délivrance est créé immédiatement.

Pour rechercher des patients créés dans un autre dépôt, cliquez sur `Rechercher dans les autres dépôts`.

Si aucune correspondance n'est trouvée, cliquez sur `Cliquez ici pour ajouter une entrée` (ou sur le bouton `Nouveau patient` en haut de la fenêtre) pour saisir les détails du patient.  
![Lien Cliquez ici pour ajouter une entrée et bouton Nouveau patient affichés lorsqu'aucun patient correspondant n'est trouvé](images-fr/prescription_new_prescription_no_match.png)

Le formulaire de nouveau patient est prérempli avec les noms que vous avez recherchés, et vérifie si un patient portant ce nom existe déjà. Saisissez les détails restants, puis cliquez sur `Sauvegarder et délivrer` pour ajouter le patient et créer l'enregistrement de délivrance.

![Formulaire de nouveau patient prérempli à partir de la recherche, avec une vérification des doublons et un bouton Sauvegarder et délivrer](images-fr/prescription_new_prescription_create_patient.png)

<div class="tip">
Si vous avez trouvé un patient correspondant mais que ce n'est pas le bon, cliquez sur le bouton <b>Nouveau patient</b> en haut de la fenêtre
</div>

### Patient

Si vous avez choisi le mauvais patient, cliquez dans le champ `Patient`. La fenêtre de recherche de patient s'ouvre, en indiquant le patient que vous remplacez : recherchez le bon patient et cliquez dessus. Si aucune correspondance n'est trouvée, vous pouvez également créer un nouveau patient à partir d'ici.

![Étape 1 : saisie dans le champ Patient pour rechercher un autre patient](images-fr/prescription_change_patient_step_1.png)
![Étape 2 : liste déroulante des patients correspondants à sélectionner](images-fr/prescription_change_patient_step_2.png)
![Étape 3 : prescription mise à jour avec le nom du nouveau patient sélectionné](images-fr/prescription_change_patient_step_3.png)

### Modifier les détails du patient

Pour modifier les détails du patient sélectionné, cliquez sur l'icône crayon à côté du nom du patient. Après avoir apporté vos modifications, cliquez sur Sauvegarder pour mettre à jour les informations, ou choisissez `Voir Patient` pour ouvrir le dossier du patient.

![Étape 1 : icône crayon à côté du nom du patient pour modifier ses détails](images-fr/prescription_edit_patient_step_1.png)
![Étape 2 : formulaire de modification des détails du patient avec les options Sauvegarder et Voir Patient](images-fr/prescription_edit_patient_step_2.png)

Les détails d'assurance peuvent être consultés dans l'onglet Assurance si vous avez configuré des [fournisseurs d'assurance](/fr/docs/dispensary/patients/#assurance) dans mSupply</a>

#### Clinicien

Il s'agit d'un champ facultatif, dans l'en-tête de l'enregistrement de délivrance, pour le clinicien qui a prescrit le médicament. Vous pouvez rechercher un clinicien existant par code ou par nom. Si aucune correspondance n'est trouvée, cliquez sur `Ajouter un clinicien` pour en ajouter un nouveau.

![Champ de recherche de clinicien affichant les résultats et une option Ajouter un clinicien lorsqu'aucune correspondance n'est trouvée](images-fr/clinicians_search_new_prescription.png)

Saisissez les détails du clinicien, puis cliquez sur `Sauvegarder` pour enregistrer le clinicien et l'ajouter à la prescription.

![Formulaire de création d'un nouveau clinicien avec les champs des détails du clinicien et un bouton de création](images-fr/clinicians_create_from_new_prescription.png)

### Changer le clinicien

Si vous avez choisi le mauvais clinicien, vous pouvez le changer en saisissant du texte dans le champ `Clinicien` pour rechercher le bon et le sélectionner dans la liste déroulante. Si aucune correspondance n'est trouvée, vous pouvez également créer un nouveau clinicien à partir d'ici.

![Étape 1 : saisie dans le champ Clinicien pour rechercher un autre clinicien](images-fr/prescription_change_clinician_step_1.png)
![Étape 2 : liste déroulante des cliniciens correspondants à sélectionner](images-fr/prescription_change_clinician_step_2.png)
![Étape 3 : prescription mise à jour avec le nouveau clinicien sélectionné](images-fr/prescription_change_clinician_step_3.png)

<div class="note">
La modification des cliniciens sera disponible dans les futures versions d'Open mSupply
</div>

#### Renseigner les autres champs de la prescription

Le choix d'un patient crée immédiatement l'enregistrement de délivrance. Les champs suivants sont facultatifs ; ils se trouvent dans l'en-tête de l'enregistrement de délivrance, et vous pouvez les remplir par la suite :

- **Date** : la date de délivrance. Elle correspond par défaut à la date du jour, mais peut être changée pour une date passée si vous saisissez une prescription antidatée.
- **Référence** : un champ de texte libre qui peut servir à enregistrer un numéro de référence ou d'autres informations sur la prescription.
- **Clinicien** : le clinicien qui a prescrit le médicament.
- **Programme** : le programme auquel cette prescription est associée. S'il est sélectionné, seuls les articles de ce programme pourront être ajoutés à la prescription.

<div class="imagetitle">
Si tout s'est bien passé, vous devriez voir le nom de votre patient dans le coin supérieur gauche et le statut devrait être <code>CRÉÉ</code> 
</div>

![Prescription nouvellement créée affichant le nom du patient en haut à gauche et le statut Créé](images-fr/prescription_created.png)

### Afficher ou modifier le volet d'informations de la prescription

Le volet d'informations vous permet de consulter ou de modifier les informations de la prescription. Il est divisé en sections :

- Détails de la dispensation
- Informations supplémentaires
- Tarification
- Détails du patient
- Actions

D'autres sections seront ajoutées au fur et à mesure qu'Open mSupply évolue.

#### Comment ouvrir et fermer le volet d'informations ?

Si vous utilisez un grand écran, le volet d'informations s'ouvre automatiquement. Sur un écran de taille moyenne, en revanche, le volet d'informations est fermé par défaut.

Pour ouvrir le volet d'informations, appuyez sur le bouton `Plus`, situé dans le coin supérieur droit de la vue de la prescription.

![Bouton Plus dans le coin supérieur droit, qui ouvre le volet d'informations de la prescription](images-fr/prescription_infopanel_more.png)

Vous pouvez le fermer en appuyant sur le bouton `X Fermer`, dans le coin supérieur droit du volet d'informations.

![Volet d'informations de la prescription ouvert, avec les sections Détails de la dispensation, Informations supplémentaires, Tarification, Détails du patient et Actions](images-fr/prescription_infopanel_open.png)

#### Volet d'informations

Dans la section **Informations supplémentaires**, vous pouvez :

- Voir qui a créé la prescription (nom de l'utilisateur)
- Afficher et modifier la couleur de la prescription. Pour modifier la couleur, appuyez sur le cercle coloré et sélectionnez une couleur dans la fenêtre contextuelle
- Écrire ou modifier un commentaire

Dans la section **Tarification**, vous pouvez :

- Voir le prix de vente total des articles de la prescription.
- Voir toute information d'assurance liée à cette prescription.

Dans la section **Détails du patient**, vous pouvez :

- Voir le nom, le code, le genre et la date de naissance du patient
- Sélectionner un diagnostic lié à la prescription

Dans la section **Actions**, vous pouvez :

- Supprimer ou annuler la prescription
- Copier la prescription

### Suivi du statut de la prescription

Le suivi du statut se trouve dans le coin inférieur gauche de l'écran de la prescription.

Le statut actuel est mis en évidence en orange, les statuts passés apparaissent en noir et les statuts suivants en gris.

![Barre de statut de la prescription avec les statuts Créé et Prélevé mis en évidence comme passés](images-fr/prescription_statussequence1.png)

![Barre de statut de la prescription avec Vérifié comme statut suivant, en gris](images-fr/prescription_statussequence2.png)

Une prescription a 3 statuts :

| Statut       | Description                                                                                                                                                                   |
| :----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Créé**     | C'est le premier statut lorsque vous créez une prescription.                                                                                                                  |
| **Prélevé**  | La prescription est prélevée et prête à être remise au patient. Les produits font toujours partie de votre stock et la prescription peut encore être modifiée.                 |
| **Vérifié**  | Le patient a reçu son médicament.                                                                                                                                             |

Si vous passez la souris sur le suivi du statut, une fenêtre `Historique des statuts` apparaît. Vous pouvez y voir la date à laquelle une prescription est passée d'un statut à un autre.

<div class="imagetitle">
Cette prescription a été créée, prélevée et vérifiée le 18/08/2023
</div>

![Fenêtre d'historique de la prescription affichant les dates des passages de Créé à Prélevé puis à Vérifié](images-fr/prescription_statussequence_hover.png)

### Revenir à la liste et bouton Confirmer

#### Revenir à la liste

Il n'y a pas de bouton `Fermer`. Pour revenir à la liste des délivrances, appuyez sur `Délivrance` dans le fil d'Ariane en haut à gauche de l'écran, ou dans le menu de navigation.

#### Bouton Confirmer

Le bouton `Confirmer` met à jour le statut de la prescription. Le statut que vous pouvez confirmer dépend du statut actuel de la prescription et suit l'ordre indiqué ci-dessous.

Lors de la gestion d'une prescription, vous ne pouvez confirmer que les statuts Prélevé et Vérifié. Dès que vous avez ajouté un article à une prescription, le statut passe automatiquement à `Prélevé`.

| Confirmer...           | Statut actuel | Statut suivant |
| :--------------------- | :------------ | :------------- |
| **Confirmer Prélevé**  | Créé          | Prélevé        |
| **Confirmer Vérifié**  | Prélevé       | Vérifié        |

## Ajouter des lignes à une prescription

Appuyez sur le bouton `Ajouter un article` (coin supérieur droit) de la fenêtre de la prescription, ou appuyez sur `Alt`+`N` sur le clavier, pour commencer à ajouter des articles à la prescription.

![Bouton Ajouter un article dans le coin supérieur droit de la vue de la prescription](images-fr/prescription_add_item_button.png)

La fenêtre `Ajouter un article` ajoute un article à la fois. Pour ajouter un autre article, appuyez à nouveau sur `Ajouter un article` une fois le premier enregistré.

### Choisir un article

Dans la fenêtre `Ajouter un article`, vous pouvez rechercher un article :

- en parcourant la liste des articles disponibles
- ou en saisissant tout ou partie du nom de l'article
- ou en saisissant tout ou partie d'un code d'article

Une fois votre article mis en évidence, appuyez sur son nom ou appuyez sur `Entrée`.

![Étape 1 : fenêtre Ajouter un article avec un champ de recherche d'articles par nom ou par code](images-fr/prescription_additem_step_1.png)
![Étape 2 : liste des articles filtrée par le terme recherché, avec les résultats correspondants](images-fr/prescription_additem_step_2.png)
![Étape 3 : article sélectionné et mis en évidence dans la fenêtre Ajouter un article, prêt à être confirmé](images-fr/prescription_additem_step_3.png)

Une fois l'article sélectionné, vous pouvez voir les informations sur l'article, réparties en différentes sections

#### Section Article

Elle affiche le nom et le code de l'article.

![Section Article affichant le nom et le code de l'article sélectionné](images-fr/prescription_item_section.png)

#### Section Quantité

Cette section affiche :

- les lots disponibles pour cet article
- l'unité de l'article (par ex. _Comprimés_)

![Section Quantité affichant les lots disponibles et l'unité de l'article](images-fr/prescription_qty_section.png)

### Délivrer du stock

Dans le champ `Livrer`, vous pouvez saisir la quantité que vous voulez délivrer à votre patient.
Si vous enregistrez les [quantités prescrites](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab), vous pouvez d'abord saisir la quantité prescrite, ce qui remplira automatiquement le champ `Livrer` pour vous.
![Champ Quantité prescrite qui remplit automatiquement le champ Livrer lorsqu'une quantité est saisie](images/prescriptions_prescribed_qty.png)

Le système alloue alors automatiquement le stock pour la prescription, en privilégiant le stock qui expire en premier.

<div class="note">Il existe un cas particulier lors de la délivrance d'un vaccin lorsque la préférence <a href="/fr/docs/manage/facilities/#preferences-du-depot">Classer les lots utilisables par statut PCV, puis par date d'expiration</a> est activée.<br/><br/>

Dans ce cas, les lignes de stock sont allouées dans l'ordre numérique de la propriété « Niveau » du statut PCV (distincte de l'étape PCV, voir la <a href="https://docs.msupply.org.nz/cold_chain_equipment:configure?s[]=vvm&s[]=status#priority_of_vvm_status">documentation</a> pour plus de détails). S'il y a plusieurs lignes avec le même niveau de statut PCV, c'est la ligne qui expire en premier parmi celles-ci qui est sélectionnée (règles FEFO normales).</div>

#### Liste des lots disponibles :

Il s'agit de la liste des numéros de lot dont vous disposez dans le dépôt pour cet article :

| Colonne                   | Description                                                                                           |
| :------------------------ | :---------------------------------------------------------------------------------------------------- |
| **Date d'expiration**     | Date d'expiration du lot (format : MM/AAAA)                                                           |
| **Lot**                   | Numéro de lot. C'est une désignation donnée aux produits fabriqués lors d'une même série de production. |
| **Unités / Cond.**        | Nombre d'unités par conditionnement                                                                   |
| **[Unité]s en stock**     | Nombre total d'unités dans votre dépôt                                                                |
| **[Unité]s utilisables**  | Nombre d'unités disponibles (pas encore allouées à d'autres factures)                                 |
| **[Unité]s alloués**      | Quantité totale d'unités à délivrer                                                                   |

![Liste des numéros de lot disponibles avec les colonnes Date d'expiration, Lot, Unités / Cond., unités en stock, unités utilisables et unités allouées](images-fr/prescription_additem_listofbatches.png)

#### Délivrer une quantité

<div class="imagetitle">
Dans l'exemple ci-dessous, nous délivrons 1000 unités de l'article. Les 1000 unités seront toutes prises dans le même lot (première ligne). Les deux autres lots n'ont pas été sélectionnés car ils sont périmés ou bloqués.
</div>

![1000 unités allouées automatiquement à partir d'un seul lot, la première ligne étant sélectionnée et les autres lots exclus car périmés ou bloqués](images-fr/prescription_additem_1.png)
![Vue réduite des 1000 unités allouées automatiquement à partir d'un seul lot](images-fr/prescription_additem_1_collapsed.png)

<div class="imagetitle">
Dans cet autre exemple, nous délivrons 11 unités. Le système sélectionne deux lots avec des tailles de conditionnement différentes. 
</div>

![11 unités allouées sur deux lots avec des tailles de conditionnement différentes](images-fr/prescription_additem_issueunitstwobatches.png)
![Vue réduite des 11 unités allouées sur deux lots avec des tailles de conditionnement différentes](images-fr/prescription_additem_issueunitstwobatches_collapsed.png)

#### Avertissements

Vous pouvez voir un ou plusieurs messages d'avertissement sur cet écran :

![Message d'avertissement indiquant que la quantité demandée dépasse le stock disponible](images-fr/prescription_warning_cant_allocate_more_than_we_have.png)
Cet avertissement vous indique que vous essayez de délivrer plus d'unités que vous n'en avez en stock. Vous devrez réduire la quantité que vous essayez de délivrer, ou ajouter du stock dans le système.

![Message d'avertissement indiquant que la quantité entraînerait la délivrance d'un conditionnement partiel](images-fr/prescription_warning_non-whole-packs.png)

Cet avertissement vous indique qu'en raison des tailles de conditionnement disponibles, la quantité que vous essayez de délivrer entraînerait la délivrance d'un conditionnement partiel. Si vous ne voulez pas entamer un conditionnement, vous devrez saisir une quantité qui est un multiple de la ou des tailles de conditionnement disponibles.

![Message d'avertissement indiquant qu'une partie du stock est bloquée ou périmée et ne peut pas être allouée automatiquement](images-fr/prescription_warning_on-hold.png)

Cet avertissement vous indique qu'une partie de votre stock est périmée et n'a pas été allouée automatiquement. Le stock bloqué n'est pas du tout affiché lors de la délivrance.

#### Délivrer en doses

Les vaccins peuvent être délivrés en doses plutôt qu'en unités, si la préférence de dépôt [Afficher et gérer les vaccins par dose](/fr/docs/manage/facilities/#preferences-du-depot) est activée.

Les colonnes de quantité suivantes sont alors affichées lors de la délivrance d'un vaccin :

| Colonne                 | Description                                                                                                                                                                                       |
| :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Statut PCV**          | Si la préférence de dépôt [Afficher les statuts PCV et permettre leur modification](/fr/docs/manage/facilities/#preferences-du-depot) est activée, une colonne affiche le statut PCV de cette ligne de stock |
| **Doses / [Unité]**     | Le nombre de doses par unité (le libellé de l'unité varie, car il provient de l'article. Par exemple `Flacon`)                                                                                     |
| **[Unité]s en stock**   | Nombre total d'unités (par ex. `Flacons`) en stock dans votre dépôt                                                                                                                               |
| **Doses utilisables**   | Nombre total de doses disponibles dans votre dépôt                                                                                                                                                |
| **Doses allouées**      | Nombre total de doses à délivrer                                                                                                                                                                  |

![Liste des lots d'un vaccin avec les colonnes Statut PCV, Doses par unité, unités en stock, Doses utilisables et Doses allouées](images-fr/prescription_additem_listofbatches_with_doses.png)

### Allocation manuelle

Quelle que soit la façon dont le système alloue automatiquement le stock, vous pouvez toujours modifier manuellement la quantité directement au niveau du numéro de lot.
Cette méthode vous permet également de sélectionner des lots périmés. Les lots bloqués ne sont pas listés.

Pour sélectionner les lots ou ajuster les lots sélectionnés, saisissez ou modifiez la quantité dans la colonne `[Unité]s alloués`.

<figure>
<img src="images/prescription_additem_manual_step_1.png">
<img src="images/prescription_additem_manual_step_2.png">
<figcaption align="center"><i>Allocation manuelle au niveau du numéro de lot.</i></figcaption>
</figure>

### Posologie / Conseil d'utilisation

Cette section vous permet de saisir ou de sélectionner la posologie / les conseils d'utilisation de l'article pour le patient. Cette posologie sera imprimée sur les étiquettes si l'impression d'étiquettes est utilisée.
Il y a 3 façons de saisir la posologie

1. Vous pouvez sélectionner la posologie par défaut de l'article dans la liste déroulante [(voir la documentation mSupply pour la configuration de la posologie des articles)](https://docs.msupply.org.nz/items:item_basics:tab_dispensing?#default_directions)

![Liste déroulante des posologies par défaut de l'article](images-fr/prescriptions_default_item_directions.png)

2. Vous pouvez saisir dans la zone de texte une posologie prédéfinie ou abrégée, qui sera développée dans le champ de posologie complet
   [(voir la documentation mSupply pour la configuration des abréviations)](https://docs.msupply.org.nz/dispensing:abbreviations)

Lorsque l'abréviation est développée, la zone d'abréviation est vidée et le texte complet s'affiche dans la zone de posologie. Cliquez en dehors de la zone (ou appuyez sur `Tab`) pour la développer : appuyer sur `Entrée` enregistre la ligne.

![Posologie abrégée saisie dans la zone de texte et développée automatiquement en texte complet](images-fr/prescriptions_abbr_expansion.png)

3. Vous pouvez saisir ou modifier la posologie dans la zone de texte

![Zone de texte de la posologie avec des instructions d'utilisation saisies manuellement](images-fr/prescription_manual_directions.png)

### Confirmer l'article, la quantité et les autres détails

Lorsque la quantité vous convient, vous pouvez appuyer :

- sur le bouton `Sauvegarder` (ou appuyer sur `Alt`+`S` sur le clavier)

- sur le bouton `Annuler` (ou la touche `Échap`) si vous ne voulez plus ajouter l'article à la prescription

## Modifier une ligne de prescription

Pour modifier une ligne de prescription, appuyez dessus. La fenêtre `Modifier article` s'affiche ; elle est identique à la fenêtre `Ajouter un article`, sauf que l'article est déjà choisi.

### Modifier une ligne de prescription

<div class="note">
 <b></b> Vous pouvez modifier une ligne de prescription si le statut de la prescription est antérieur à <code>Vérifié</code>. 
</div>

1. Ouvrez la prescription que vous voulez modifier.
2. Appuyez sur la ligne que vous voulez modifier.

<div class="note">
 <b></b> Lors de la modification d'une ligne de prescription, vous ne pouvez pas changer l'article. Vous devez supprimer la ligne de prescription et en créer une nouvelle. 
</div>

### Supprimer une ligne de prescription

1. Ouvrez la prescription que vous voulez modifier
2. Sélectionnez la ou les lignes à supprimer en cochant la ou les cases à gauche de la liste
3. Le pied de page `Actions` s'affiche en bas de l'écran lorsqu'une ligne de prescription est sélectionnée. Il indique le nombre de lignes de prescription sélectionnées et les actions possibles.
4. Cliquez sur `Supprimer`
5. Acceptez la confirmation. Les lignes supprimées disparaissent de la liste.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous supprimons <i>l'article 088882 - Ibuprofène 200mg comprimés</i>
</div>

![Étape 1 : sélection d'une ligne de prescription en cochant sa case pour la supprimer](images-fr/prescription_delete_lines_step_1.png)
![Étape 2 : le pied de page Actions apparaît en bas, avec le nombre de lignes sélectionnées et l'option Supprimer](images-fr/prescription_delete_lines_step_2.png)

<div class="tip">
Vous pouvez supprimer plusieurs lignes à la fois. Vérifiez bien la sélection avant d'effectuer l'action Supprimer. 
</div>

## Antidater une prescription

Une prescription peut être antidatée en modifiant le champ Date dans l'en-tête. Cela doit être fait avant d'ajouter des articles à la prescription.

![Champ Date de l'en-tête de la prescription, mis en évidence pour antidater la prescription](images-fr/prescription_backdate_highlight.png)

#### Niveaux de stock

Lors de l'ajout d'articles à une prescription antidatée, le stock disponible est ajusté à ce qui était disponible à cette date (et n'a pas été utilisé depuis).
Les autres champs affichent toujours l'état actuel du système.

![Liste des lots affichant les niveaux de stock ajustés à ce qui était disponible à la date antidatée de la prescription](images/prescription_backdate_stock_levels.png)

<div class="tip">
Si un stock que vous vous attendez à voir ne s'affiche pas comme disponible, utilisez le <a href="/fr/docs/inventory/stock-view/#onglet-grand-livre">Grand livre</a> dans Gestion des stocks -> Stocks pour voir quand ce stock a été reçu.
</div>

#### Changer la date après avoir ajouté des articles

Si vous avez déjà affecté du stock à une prescription et que vous changez ensuite la date de la prescription, cet avertissement s'affiche :

![Avertissement affiché lors du changement de date de la prescription après l'affectation de stock, indiquant que les lignes existantes seront supprimées](images-fr/prescription_backdate_delete_lines.png)

Le système doit recalculer les niveaux de stock disponibles en fonction de la nouvelle date : les lignes existantes seront donc supprimées et vous devrez les ajouter à nouveau. Il est par conséquent recommandé de définir la date avant d'ajouter des articles à la prescription !

## Traiter une prescription

### Confirmer le prélèvement de la prescription

Le prélèvement désigne le processus par lequel les articles sont prélevés un à un dans la pharmacie.

Dès qu'un article a été ajouté à votre prescription, le statut passe automatiquement à prélevé :

- Le statut de la prescription est maintenant `PRÉLEVÉ`
- Vous êtes maintenant invité à confirmer la prescription avec le bouton `Confirmer Vérifié`

À ce stade, vous pouvez encore modifier les lignes de facture, ajouter des articles ou supprimer des lignes existantes.

### Vérifier la prescription

La dernière étape de la délivrance d'un médicament consiste à vérifier la prescription.

Pour vérifier une prescription, appuyez sur le bouton `Confirmer Vérifié`.

Une fois la prescription confirmée :

- Le statut de la prescription est maintenant `VÉRIFIÉ`
- Les produits ne font plus partie de votre stock
- Vous ne pouvez plus modifier les lignes de la prescription
- Vous ne pouvez plus supprimer la prescription

## Délivrer une ordonnance

Lorsqu'un prescripteur passe une [ordonnance](/docs/dispensary/prescriptions/) au statut `Prêt pour délivrance`, Open mSupply crée automatiquement un enregistrement de délivrance pour celle-ci. Il apparaît dans la liste `Délivrance` avec le statut `CRÉÉ`, et se traite comme tout autre enregistrement de cette page, avec les différences suivantes :

- Les champs **Patient**, **Clinicien** et **Diagnostic** sont en lecture seule. Ils ont été renseignés par le prescripteur.
- Chaque ligne est déjà présente, avec la **Quantité prescrite** et la **Posologie** renseignées, mais sans stock alloué. La quantité prescrite est en lecture seule et sert de cible lorsque vous ouvrez la ligne et que le stock est alloué automatiquement. Vous pouvez toujours ajuster les lots utilisés et la quantité délivrée.
- Le volet latéral comporte un lien `Ordonnance` dans la section `Documents annexes`, qui ouvre l'ordonnance d'origine (visible uniquement par les utilisateurs disposant de la permission de consulter les ordonnances).
- L'enregistrement ne peut pas être supprimé, même au statut `CRÉÉ`. S'il ne doit pas être délivré, vérifiez-le puis [annulez-le](#annuler-une-prescription).

Lorsque vous confirmez l'enregistrement comme `Vérifié`, l'ordonnance d'origine passe automatiquement au statut `Délivré`.

## Imprimer des étiquettes

Open mSupply dispose d'une impression d'étiquettes basique, qui gagnera en flexibilité à l'avenir.

![Exemple d'étiquette de prescription imprimée, avec le nom du patient, l'article, la quantité et la posologie](images/prescription_label.jpg)
![Étiquette de prescription avec la posologie abrégée développée en texte complet pour l'impression](images-fr/prescription_abbreviation.png)

### Commencer

Pour commencer à imprimer des étiquettes, assurez-vous d'abord d'avoir configuré une imprimante dans les [Paramètres](/docs/settings/devices/).

<div class="note">Une note technique : pour le moment, nous utilisons en arrière-plan le langage d'impression ZPL, qui couvre environ la moitié des imprimantes d'étiquettes du marché. Vous devrez ajuster la configuration de l'imprimante (directement sur l'appareil) pour qu'elle convienne parfaitement à notre impression d'étiquettes. La prise en charge d'autres imprimantes et formats d'étiquettes arrivera dans les futures versions d'Open mSupply.</div>

### Posologie / Conseil d'utilisation

Pour chaque article de la prescription, vous devrez définir la posologie / les conseils d'utilisation de l'article à imprimer sur les étiquettes. Ceux-ci peuvent être saisis manuellement, avec des abréviations ou à partir de la posologie par défaut des articles.

Voir la section [Posologie / Conseil d'utilisation](#posologie-conseil-d-utilisation) pour plus d'informations.

### Tout imprimer

Dans la vue d'ensemble de la prescription, les lignes qui ont une posologie affichent une icône de bulle de commentaire. Une fois la posologie saisie sur toutes les lignes, c'est le bon moment pour imprimer toutes vos étiquettes ! Appuyez sur le bouton `Imprimer toutes les étiquettes` en haut de la page, ou utilisez le raccourci clavier `Alt` + `L`.

![Vue détaillée de la prescription avec le bouton d'impression des étiquettes et les icônes de bulle de commentaire sur les lignes qui ont une posologie](images-fr/prescription_page.png)

Remarque : si vous avez plusieurs lots du même article, une seule étiquette sera imprimée, avec le nombre total d'unités de tous les lots indiqué sur la première ligne de l'étiquette.

### Imprimer les lignes sélectionnées

Vous pouvez sélectionner des lignes de la prescription pour lesquelles imprimer des étiquettes en cochant la colonne de gauche, puis en appuyant sur `Imprimer les étiquettes sélectionnées` dans la barre d'actions en bas de l'écran.

![Barre d'actions en bas de la prescription avec le bouton d'impression des étiquettes après la sélection de lignes](images-fr/prescription_print_label_row.png)

### Dépannage

Si quelque chose ne fonctionne pas correctement, [support@msupply.foundation](mailto:support@msupply.foundation) se fera un plaisir de vous aider à configurer votre imprimante.

Voici quelques problèmes courants que vous pourriez rencontrer :

#### Mes étiquettes sont mal coupées en haut, en bas, à gauche ou à droite

Cela est probablement dû à une configuration incompatible de l'imprimante d'étiquettes. La solution la plus simple est d'utiliser mSupply pour imprimer une étiquette avec une _bonne_ configuration, car il reconfigure comme par magie l'imprimante en fonction des paramètres d'impression, ce qu'Open mSupply ne fait pas encore tout à fait !

#### Les détails du clinicien manquent

Cela est probablement dû au fait que le clinicien n'a pas été renseigné pour la prescription.

#### Toute ma posologie ne s'affiche pas

Malheureusement, nous ne prenons en charge pour le moment que 5 lignes de posologie par prescription. À l'avenir, nous chercherons à ajuster la taille du texte pour en permettre davantage, et à imprimer plusieurs étiquettes s'il y a trop de texte.

#### Le nom de l'article s'est imprimé par-dessus lui-même

Les noms d'articles du système sont trop longs pour ce format d'étiquette ! Veuillez contacter [support@msupply.foundation](mailto:support@msupply.foundation).

## Afficher une prescription

La vue détaillée de la prescription affiche chaque article de la prescription, avec la quantité délivrée et de nombreuses autres informations utiles.

Si vous manquez de place à l'écran, ou si certaines des colonnes affichées ne vous intéressent pas, vous pouvez choisir les colonnes à masquer dans cette vue.

Cliquez sur le bouton des colonnes situé au-dessus du tableau, à droite. Il affiche la liste des colonnes disponibles – cliquez sur l'icône en forme d'œil à côté d'une colonne pour l'afficher ou la masquer. Vous pouvez également déplacer et épingler des colonnes à partir de cette liste. Les options choisies sont enregistrées pour le navigateur actuel : la prochaine fois que vous afficherez une prescription, vous ne verrez que les colonnes sélectionnées. Si vous avez masqué des colonnes, le bouton est mis en évidence pour vous rappeler que d'autres colonnes sont disponibles.

![Étape 1 : bouton d'affichage/masquage des colonnes en haut à droite du tableau de la prescription](images-fr/prescription_columns_step_1.png)
![Étape 2 : liste des colonnes indiquant celles qui peuvent être affichées ou masquées](images-fr/prescription_columns_step_2.png)
![Étape 3 : tableau de la prescription mis à jour pour n'afficher que les colonnes sélectionnées, avec le bouton mis en évidence en bleu](images-fr/prescription_columns_step_3.png)

Si certaines colonnes sont masquées, vous pouvez cliquer sur `Afficher tout` pour afficher à nouveau toutes les colonnes.

## Annuler une prescription

Si une prescription a déjà été vérifiée, elle ne peut pas être supprimée, mais elle peut être annulée.

Cela se fait avec le bouton `Annuler dispensation` dans le volet latéral.
![Bouton d'annulation dans la section Actions du volet latéral, pour annuler une prescription vérifiée](images-fr/prescriptions_cancel_button.png)

Une fois annulée, une prescription reste affichée dans la liste des prescriptions, mais avec le statut `Annulé`, et la ligne est grisée.

![Prescription de la liste affichant le statut Annulé](images-fr/prescription_cancelled.png)

## Paiement

1. Une fois que vous avez fini de saisir les articles de la prescription, cliquez sur le bouton `Confirmer Vérifié`.

   ![Bouton Confirmer Vérifié, qui vérifie une prescription et ouvre la fenêtre de paiement](images-fr/prescription_confirm_verified.png)

2. Si des [fournisseurs d'assurance](/fr/docs/dispensary/patients/#assurance) sont configurés et que le prix de vente des articles de la prescription n'est pas nul, une nouvelle fenêtre s'affiche pour vous permettre de saisir les détails de paiement de la prescription du patient.

   ![Fenêtre de paiement avec les champs du mode de paiement et du montant d'une prescription](images-fr/prescription_payment_modal.png)

3. Cliquez sur le bouton `OK` une fois que tout est terminé.

4. Cliquer sur le bouton `Annuler` interrompt l'enregistrement.

### Assurance

Si des polices d'assurance sont disponibles pour vos patients, vous pouvez indiquer que le paiement a été partiellement couvert par l'assurance.

1. Une fois que vous avez fini de saisir les articles de la prescription, cliquez sur le bouton `Confirmer Vérifié`.

   ![Bouton Confirmer Vérifié, qui déclenche le paiement avec assurance](images-fr/prescription_confirm_verified.png)

2. Cliquez sur la liste déroulante `Police / Nom d'assurance` et sélectionnez l'assurance à utiliser.

   ![Liste déroulante des polices d'assurance dans la fenêtre de paiement, pour sélectionner l'assurance du patient](images-fr/insurance_select_provider_modal.png)

3. Le montant de la réduction et le montant payé par l'assurance s'affichent automatiquement après la sélection d'une assurance.

   ![Fenêtre de paiement affichant le montant de la réduction et le montant couvert par l'assurance après la sélection d'une police d'assurance](images-fr/insurance_covered.png)

4. Cliquez sur le bouton `OK` une fois que tout est terminé.

## Raccourcis

Quelques raccourcis clavier utiles permettent d'accélérer le traitement des prescriptions. Vous pouvez retrouver à tout moment tous les raccourcis disponibles dans l'application en appuyant sur `Control (Ctrl)`+`K` (ou `Commande (⌘)`+`K` sur Mac).

Depuis la page de détail de la prescription :

| Action                                                                                                       | Raccourci   |
| :----------------------------------------------------------------------------------------------------------- | :---------- |
| Ajouter un article                                                                                           | `Alt` + `N` |
| Imprimer les étiquettes                                                                                      | `Alt` + `S` |
| Mettre à jour le statut (par ex. Confirmer Vérifié – selon le statut suivant indiqué dans le pied de page)   | `Alt` + `V` |

Depuis la fenêtre de modification d'une ligne de prescription :

| Action                                  | Raccourci   |
| :-------------------------------------- | :---------- |
| Ajouter un article                      | `Alt` + `N` |
| Sauvegarder la ligne de prescription    | `Alt` + `S` |
| Fermer la fenêtre                       | `Échap`     |
