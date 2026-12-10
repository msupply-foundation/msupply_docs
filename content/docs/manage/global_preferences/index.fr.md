+++
title = "Préférences globales"
description = "Configuration des préférences globales"
date = 2025-05-21
updated = 2026-12-08
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La liste des préférences globales est disponible uniquement sur le [Serveur Central Open mSupply](/docs/getting-started/central-server). Ce sont des préférences qui s'appliquent à tous les sites Open mSupply.

<div class="note">
Pour modifier les préférences globales, y compris les traductions personnalisées, votre utilisateur a besoin de la permission <b>Peut modifier les données centrales</b> (voir <a href="/docs/settings/permissions/">Permissions</a>) et doit être connecté au serveur central. Sans cette permission, vous pouvez consulter les préférences mais pas les modifier.
</div>

## Consulter les préférences globales

Pour configurer les préférences globales, accédez à la page `Préférences globales` du menu `Gérer` :
![accéder à : préférences globales](images-fr/goto_global_preferences.png)

L'ensemble des préférences globales actuellement disponibles vous sera présenté :

![préférences globales](images-fr/edit_global_preferences.png)

Chaque modification est enregistrée dès que vous l'effectuez : il n'y a pas de bouton `Sauvegarder` sur cette page. Les exceptions sont `Traductions personnalisées` et `Logo global`, qui ouvrent leur propre éditeur, avec son propre bouton `Sauvegarder`, lorsque vous cliquez sur `Modifier`.

Certaines préférences se trouvent dans des groupes repliables sous les autres préférences : `Achat`, `Consommation mensuelle moyenne (CMM)`, `Expiration des stocks`, `Antidatage` et `Délivrance`. Cliquez sur un groupe pour l'ouvrir. Vous pouvez aussi saisir du texte dans la case `Préférences de filtre` en haut de la page pour trouver une préférence par son nom.

## Préférences disponibles

| Nom de la préférence                                                                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| :----------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Permettre le suivi des stocks par donneur**                                              | Ajoute une colonne donneur aux écrans de gestion du stock. Cela vous permet de suivre de quel donneur provient un article en stock.                                                                                                                                                                                                                                                                                                                                                                                      |
| **Options de sélection des genres**                                                        | Les options de genre disponibles pour les cliniciens et les patients. Définit les options affichées dans les filtres de genre et pouvant être assignées aux cliniciens et aux patients.                                                                                                                                                                                                                                                                                                                                  |
| **Afficher la traçabilité des contacts**                                                   | Active la fonctionnalité [Recherche des contacts](/fr/docs/programs/patient-programs/#recherche-des-contacts) pour les patients                                                                                                                                                                                                                                                                                                                                                                                              |
| **Traductions personnalisées**                                                             | Configurer des substitutions pour les termes utilisés dans l'application.                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Nombre maximum d'enregistrements synchronisés à afficher**                               | Le nombre d'enregistrements de synchronisation qui doivent être en attente avant que leur nombre ne soit affiché dans l'état de synchronisation du pied de page de l'application                                                                                                                                                                                                                                                                                                                                         |
| **Exiger l’autorisation des commandes d’achat**                                            | Dans le groupe `Achat`. Indique si le processus de commande d'achat inclut une étape d'autorisation                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Période de restriction des transferts avant initialisation (mois)**                      | Lors de la migration d'anciens sites mSupply Desktop et mobile vers Open mSupply, cette préférence peut éviter la génération de centaines de livraisons entrantes bloquées. Open mSupply ne créera pas de livraisons entrantes au statut `Prélevé` correspondant aux livraisons sortantes des dépôts fournisseurs prélevées ce nombre de mois avant la date d'initialisation du site. De même, il ne créera pas de réquisitions client pour les commandes internes finalisées ce nombre de mois avant l'initialisation. |
| **Appliquer la marge article en priorité sur la marge fournisseur**                        | Donne la priorité à la marge de l'article dans le dépôt récepteur sur la marge du fournisseur si les deux sont configurées lors de la réception d'une livraison entrante.                                                                                                                                                                                                                                                                                                                                                |
| **Afficher les prévisions basées sur la population**                                       | Indique si le calcul de prévision basé sur la population doit remplacer le calcul CMM standard dans les commandes internes et les réquisitions. Affiche également le champ stock cible (population) dans les commandes internes et les réquisitions.                                                                                                                                                                                                                                                                     |
| **Avertir lorsque la quantité demandée dépasse la quantité suggérée dans une réquisition** | Signale les lignes de réquisition et de commande interne dont la quantité demandée est supérieure à la quantité suggérée.                                                                                                                                                                                                                                                                                                                                                                                               |
| **Transférer le stock aux clients internes au prix coûtant**                               | Les livraisons sortantes vers des clients internes (d'autres dépôts de ce système) sont valorisées au prix coûtant du dépôt fournisseur plutôt qu'à son prix de vente.                                                                                                                                                                                                                                                                                                                                                  |
| **Activer GAPS (Système d'Analyse et Planification des Stocks)**                           | Active les fonctionnalités [GAPS](/docs/coldchain/gaps/).                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Logo global**                                                                            | Le logo imprimé sur les rapports de tout dépôt qui n'a pas son propre logo. Cliquez sur `Modifier` pour le téléverser, le remplacer ou le supprimer.                                                                                                                                                                                                                                                                                                                                                                     |
| **Nombre de décimales à afficher pour les nombres**                                        | Le nombre de décimales avec lequel les nombres sont affichés, de 0 à 10. La valeur par défaut est 2.                                                                                                                                                                                                                                                                                                                                                                                                                     |

### Consommation Mensuelle Moyenne (CMM)

Les préférences du groupe `Consommation mensuelle moyenne (CMM)` vous permettent de personnaliser le calcul de consommation des articles pour vos dépôts.

![préférences CMM](images-fr/amc_preferences.png)

Le calcul de base est : **(Consommation / Mois de référence) \* Jours de référence / (Jours de référence - Jours en rupture de stock)**

Vous pouvez ajuster le fonctionnement du calcul à l'aide des préférences suivantes :

| Nom de la préférence                                                | Description                                                                                                                                                                                                                                                                                                                                                                                                              |
| :------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ajuster le calcul de la CMM selon le nombre de jours de rupture :** | Exclure les jours de la période de référence où l'article était en rupture de stock toute la journée. Les jours de référence sont ajustés pour exclure les jours en rupture si cette préférence est activée. Remarque : les jours sont comptés en rupture de stock lorsque l'article a déjà été en stock (c'est-à-dire pas un nouvel article), et avait un solde nul à la fin de la journée et de la journée précédente. |
| **Nombre de jours par mois :**                                      | Le nombre de jours par mois utilisé dans le calcul de la CMM. Si aucune valeur n'est fournie, la valeur par défaut est utilisée (jours moyens par mois = 30,4375).                                                                                                                                                                                                                                                       |

Les [mois de référence](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) sont configurables par dépôt dans mSupply avec la préférence `Période de référence de la consommation mensuelle`. Le paramètre par défaut est 3 mois.

Les jours de référence sont calculés comme suit : `Nombre de jours par mois * Mois de référence`.

<div class="note">
Si vous utilisez des plugins qui excluent les transferts du calcul de la CMM, votre calcul sera (consommation - transferts).
</div>

### Antidatage

Le groupe `Antidatage` permet d'activer et de configurer l'antidatage des livraisons (entrantes et sortantes) et des ajustements d'inventaire.

![préférences d'antidatage](images-fr/backdating_preference.png)

Les livraisons peuvent être activées séparément des ajustements d'inventaire. Vous pouvez également définir le nombre maximum de jours dans le passé pouvant être sélectionnés.

### Traductions personnalisées

La préférence `Traductions personnalisées` vous permet de remplacer des termes spécifiques utilisés dans l'application. Cliquez sur `Modifier` à côté pour ouvrir l'éditeur `Modifier les traductions personnalisées`. C'est utile pour la localisation ou pour adapter la terminologie à votre contexte spécifique.

<div class="note">
Utilisez cette fonctionnalité avec précaution. Elle peut créer de la confusion si les termes ne correspondent pas à notre documentation ou s'ils ne sont pas cohérents dans l'application.
</div>

#### Les traductions sont propres à chaque langue

À partir de la v2.20, les traductions personnalisées sont enregistrées **séparément pour chaque langue**. Remplacer un terme dans une langue (par exemple l'anglais) n'affecte plus le même terme dans une autre langue (comme le français ou l'espagnol) : vous pouvez ainsi adapter la terminologie langue par langue.

L'éditeur de traductions personnalisées modifie toujours **la langue actuellement active dans l'application**. À l'ouverture de l'éditeur, une bannière indique la langue que vous modifiez, par exemple : _« Modification des traductions personnalisées pour : Français. Changez de langue pour en modifier une autre. »_

Pour modifier les traductions d'une autre langue :

1. Fermez l'éditeur de traductions personnalisées.
2. Changez la langue de l'application dans `Paramètres` > `Paramètres d'affichage` (voir [Paramètres d'affichage](/docs/settings/display/)).
3. Rouvrez l'éditeur. Il modifiera désormais la langue nouvellement sélectionnée.

<div class="warning">Si vous changez la langue de l'application alors que l'éditeur est encore ouvert, un avertissement s'affiche et l'enregistrement est désactivé, afin que vous ne puissiez pas écraser par erreur les traductions de la mauvaise langue. Fermez puis rouvrez l'éditeur pour continuer à modifier la nouvelle langue.</div>

#### Trouver une traduction

La plupart des termes se trouvent dans l'espace de noms `common`, qui est sélectionné à l'ouverture de l'éditeur. Utilisez le sélecteur `Espace de noms` pour modifier les termes d'un autre espace de noms, comme `desktop` ou un plugin.

L'éditeur comporte deux champs de recherche :

- **Ajouter une traduction** trouve un terme que vous n'avez pas encore remplacé. Saisissez tout texte visible dans l'application (le texte **par défaut**), ou la clé de traduction si vous la connaissez.
- **Filtrer les traductions** restreint la liste des substitutions que vous avez déjà ajoutées. La recherche porte sur la clé de traduction, le texte **par défaut** ou le texte **personnalisé** que vous avez saisi, ce qui facilite grandement la recherche et la maintenance des substitutions que vous avez déjà configurées.

Les deux recherches sont insensibles à la casse et correspondent à toute partie du texte.

![recherche de traductions personnalisées](images-fr/custom_translation_search.png)

Sélectionnez la traduction que vous souhaitez modifier dans la liste `Ajouter une traduction`. Elle est ajoutée à la liste des substitutions : saisissez le nouveau texte dans son champ `Personnalisé` :

![modification de traductions personnalisées](images-fr/custom_translation_edit.png)

Certaines traductions incluent des variables, qui seront remplacées par les valeurs appropriées lors de leur utilisation. Vous pouvez déplacer ces variables dans le texte, mais assurez-vous de les conserver intactes pour que les messages restent cohérents. Les variables sont entourées de doubles accolades, comme ceci : `{{nom_variable}}`.

![variable de traduction personnalisée](images-fr/custom_translation_variable.png)

Pour les traductions incluant des variables numériques, nous prenons également en charge la pluralisation. Si vous sélectionnez l'une de ces traductions, vous verrez que les traductions `_one` et `_other` sont toutes deux ajoutées. Assurez-vous de fournir le texte correct pour les deux cas :

![pluralisation de traductions personnalisées](images-fr/custom_translation_count.png)

Pour supprimer une substitution, cliquez sur l'icône de suppression dans sa colonne `Supprimer`. `Tout supprimer` supprime toutes les traductions personnalisées.

Cliquez sur `Sauvegarder` pour enregistrer vos modifications en gardant l'éditeur ouvert, ou sur `Sauvegarder et fermer` pour enregistrer et le fermer. `Annuler` ferme l'éditeur sans enregistrer.

#### Exporter

Vous avez effectué de nombreuses modifications aux traductions personnalisées et souhaitez les partager avec quelqu'un ? Ou simplement les sauvegarder ?

Pas de problème : cliquez sur le bouton `Exporter` pour enregistrer toutes les traductions personnalisées au format JSON.

#### Importer

Si vous avez exporté des traductions et souhaitez maintenant les appliquer à votre serveur, cliquez simplement sur le bouton `Importer`. Une nouvelle fenêtre s'affichera, où vous pourrez choisir le `Mode d'importation` et sélectionner un fichier au format JSON à téléverser. Le fichier peut contenir des traductions pour plusieurs langues et espaces de noms ; un fichier plat de clés et de valeurs est importé dans la langue et l'espace de noms actuellement sélectionnés dans l'éditeur.

Les options de mode sont :

- **Ajouter nouvelles traductions uniquement** (par défaut) : les traductions du fichier d'import qui existent déjà comme traductions personnalisées sur votre serveur ne seront pas importées
- **Ajouter nouveau et remplacer l’existant** : les nouvelles traductions sont ajoutées et les traductions personnalisées existantes sont remplacées par la traduction de votre fichier d'import
- **Supprimer existant et tout remplacer** : table rase ! Toutes les traductions personnalisées existantes sont supprimées et toutes les traductions du fichier d'import sont ajoutées.

![import de traductions personnalisées](images-fr/custom_translation_import.png)

Cliquez sur `OK` pour charger les traductions dans l'éditeur, puis cliquez sur `Sauvegarder` pour les appliquer.

## Paramètres par défaut des tableaux

Il existe un type particulier de configuration globale accessible d'une manière spéciale : les paramètres par défaut des tableaux.

Les tableaux Open mSupply sont hautement personnalisables. Vous pouvez afficher ou masquer des colonnes, les réorganiser, les redimensionner, les épingler et modifier la densité des lignes. Par défaut, ces modifications sont enregistrées uniquement dans votre navigateur et ne s'appliquent qu'à vous.

Les administrateurs du serveur central peuvent aller plus loin : ils peuvent enregistrer leur configuration de tableau actuelle comme valeur par défaut globale applicable à tous les utilisateurs du système. Cela définit une base cohérente pour que chaque utilisateur voie la même disposition du tableau jusqu'à ce qu'il choisisse de la personnaliser.

### Qui peut enregistrer des valeurs par défaut globales

Pour enregistrer une configuration de tableau par défaut globale, vous devez remplir les deux conditions suivantes :

- Vous êtes connecté au serveur central (pas un site distant)
- Votre compte dispose de la permission Modifier les données centrales

Si vous ne remplissez pas ces conditions, vous pouvez tout de même personnaliser les tableaux pour vous-même, mais vous ne verrez pas l'option d'enregistrement d'une valeur par défaut globale.

### Ce qui est enregistré

Lorsque vous enregistrez une valeur par défaut globale, les paramètres suivants sont capturés pour ce tableau :

| Paramètre               | Description                                                |
| ----------------------- | ---------------------------------------------------------- |
| Visibilité des colonnes | Quelles colonnes sont affichées ou masquées                |
| Ordre des colonnes      | La séquence dans laquelle les colonnes apparaissent        |
| Taille des colonnes     | La largeur de chaque colonne                               |
| Épinglage des colonnes  | Quelles colonnes sont épinglées à gauche ou à droite       |
| Densité des lignes      | La hauteur des lignes – compacte, confortable ou spacieuse |

Chaque tableau dans Open mSupply a sa propre valeur par défaut globale indépendante. Enregistrer une valeur par défaut sur le tableau _Articles_ n'affecte pas le tableau _Livraisons sortantes_ ni aucun autre tableau.

### Comment enregistrer une valeur par défaut globale

1. Accédez au tableau que vous souhaitez configurer
2. Ajustez le tableau selon votre disposition préférée – affichez ou masquez des colonnes, réorganisez-les, redimensionnez-les, épinglez des colonnes et définissez la densité des lignes
3. Cliquez sur l'icône **Paramètres** (la roue dentée) à l'extrémité droite de la barre d'outils du tableau. Un menu déroulant s'ouvre
4. Vers le bas du menu, cliquez sur **Enregistrer comme valeur par défaut pour tous les dépots**
5. `Enregistré` apparaît à côté de l'option pour confirmer que la configuration a été enregistrée

![menu d'administration du tableau](images-fr/table_administration_menu.png)

La valeur par défaut globale est maintenant en vigueur pour tous les utilisateurs qui n'ont pas encore effectué leurs propres personnalisations pour ce tableau.

<div class="note">L'option <b>Enregistrer comme valeur par défaut pour tous les dépots</b> n'apparaît que pour les administrateurs du serveur central disposant de la permission Modifier les données centrales. Si vous ne voyez pas cette option, vérifiez que vous êtes connecté au serveur central avec les permissions appropriées.</div>

### Comment les valeurs par défaut sont appliquées

Lorsqu'un utilisateur ouvre un tableau, Open mSupply détermine la configuration à afficher selon l'ordre de priorité suivant :

1. **Personnalisation personnelle** – Si l'utilisateur a déjà ajusté ce tableau dans son navigateur, ces paramètres personnels sont utilisés
2. **Valeur par défaut globale** – Si aucune personnalisation personnelle n'existe, la valeur par défaut globale définie par un administrateur est utilisée
3. **Valeur par défaut intégrée** – Si ni personnalisation personnelle ni valeur par défaut globale n'existent, la valeur par défaut intégrée de l'application est utilisée

Les personnalisations personnelles ont toujours la priorité. Cela signifie que les utilisateurs qui préfèrent une disposition différente peuvent toujours ajuster les tableaux selon leurs propres besoins sans être affectés par la valeur par défaut globale.

### Réinitialiser un tableau

Le menu des paramètres propose plusieurs façons de réinitialiser un tableau à ses valeurs par défaut.

#### Réinitialiser le tableau entier

Cliquez sur l'icône **Paramètres** puis sur **Restaurer l'affichage par défaut** (affiché en rouge en bas du menu). Un message de confirmation apparaît :

`L'ordre, la taille, l'épinglage et la visibilité des colonnes seront réinitialisés avec les paramètres par défaut pour cette table`

Ce qui se passe lors de la confirmation dépend de votre rôle :

- **Utilisateurs réguliers** – Le tableau est réinitialisé à la valeur par défaut globale (si une a été définie par un administrateur). Si aucune valeur par défaut globale n'existe, il est réinitialisé à la valeur par défaut intégrée.
- **Administrateurs du serveur central** – Le tableau est réinitialisé à la valeur par défaut intégrée de l'application, ignorant toute valeur par défaut globale. Cela permet aux administrateurs de repartir de zéro avant d'enregistrer une nouvelle valeur par défaut globale.

#### Réinitialiser des paramètres individuels

Le menu des paramètres inclut également des options pour réinitialiser des aspects spécifiques du tableau indépendamment :

- **Réinitialiser l’ordre des colonnes** – restaure la séquence de colonnes par défaut
- **Montrer toutes colonnes** – rend toutes les colonnes disponibles visibles
- **Réinitialiser taille des colonnes** – restaure les largeurs de colonnes par défaut
- **Réinitialiser colonnes épinglées** – désépingle toutes les colonnes

Chacune de ces réinitialisations individuelles suit la même priorité : elle restaure la valeur par défaut globale si elle existe, sinon la valeur par défaut intégrée.

### Points importants à retenir

- **Les valeurs par défaut globales sont par tableau**. Vous devez configurer et enregistrer chaque tableau séparément.
- **Les utilisateurs ne sont pas contraints à votre disposition**. Tout utilisateur peut toujours personnaliser ses propres tableaux. La valeur par défaut globale n'affecte que les utilisateurs qui n'ont pas effectué de modifications personnelles.
- **Enregistrer un tableau inchangé supprime la valeur par défaut globale**. Si vous enregistrez une configuration de tableau qui correspond à la valeur par défaut intégrée (ou est vide), la valeur par défaut globale pour ce tableau est supprimée plutôt que stockée.
