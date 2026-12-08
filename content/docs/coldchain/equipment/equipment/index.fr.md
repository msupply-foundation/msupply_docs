+++
title = "Equipements"
description = "Gestion des Equipements de la chaîne du froid"
date = 2023-11-08T15:20:00+00:00
updated = 2026-12-08
draft = false
weight = 10
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Le module d'inventaire des équipements de la chaîne du froid (CCEI) est un registre et un inventaire numériques pour la gestion des actifs de la chaîne du froid, tels que les réfrigérateurs, les congélateurs et les dispositifs de surveillance de la température à distance. Il permet aux services de santé de suivre leurs actifs de la chaîne du froid, y compris leur localisation et leur état de fonctionnement.

Les utilisateurs interagissent avec la gestion des actifs dans Open mSupply de trois façons principales :

- Pour les gestionnaires :
  - Se connecter au serveur central Open mSupply pour avoir une vue d'ensemble des actifs de tous les établissements, et pour ajouter et modifier des actifs
  - Utiliser le tableau de bord mSupply (mSupply Dashboard) pour consulter des données personnalisées sur les actifs
- Pour les utilisateurs d'un établissement :
  - Se connecter à Open mSupply dans leur établissement pour mettre à jour le statut des actifs (et occasionnellement ajouter un actif, même si cela est généralement fait par les gestionnaires centraux)

A partir de `Chaîne du froid` > `Équipement`, l'ensemble des actifs disponibles dans le dépôt actuel sont visibles.

<!--
TODO: Add link to central server docs when they are created
-->

Sur le serveur central Open mSupply, les équipements de la chaîne du froid de **tous** les dépôts sont visibles depuis `Gérer` > `Équipement`, qui ajoute une colonne et un filtre `Dépôt`. `Chaîne du froid` > `Équipement` affiche toujours uniquement le dépôt actuel.

![Aller aux équipements](images-fr/equipment.png)

Ici, vous pouvez consulter tous les équipements de la chaîne du froid disponibles dans votre dépôt.

La liste des équipements est divisée en 11 colonnes :

| Colonne                     | Description                                                                                                       |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Numéro d'équipement**     | Le numéro d'actif                                                                                                 |
| **Catégorie**               | La catégorie d'actif, par exemple `Réfrigérateurs et congélateurs`                                                |
| **Type**                    | Le type d'actif                                                                                                   |
| **Fabricant**               | Le fabricant de votre actif                                                                                       |
| **Modèle**                  | Le numéro de modèle de l'actif                                                                                    |
| **Statut opérationnel**     | L'état de fonctionnement de l'actif, par exemple `Fonctionnel`                                                    |
| **Numéro de série**         | Le numéro de série de l'actif                                                                                     |
| **Hors catalogue**          | Indique si l'actif n'a pas été créé à partir d'un article du catalogue (voir [Catalogue > Équipements](/docs/catalogue/assets/)) |
| **Date d'installation**     | La date d'installation de l'actif                                                                                 |
| **Date de remplacement dû** | La date à laquelle l'actif doit être remplacé                                                                     |
| **Notes**                   | Notes saisies au sujet de l'actif                                                                                 |

![Liste des équipements](images-fr/equipment_list.png)

#### Paginer les équipements

La liste peut afficher un nombre fixe d'actifs par page. Le nombre total d'actifs est affiché sous la forme `N lignes` en haut à droite de la liste.

Si vous disposez de plus d'actifs que la limite actuelle, vous pouvez accéder aux autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche en bas de la page.

Vous pouvez également sélectionner un nombre différent de lignes à afficher par page depuis les paramètres du tableau (l'icône d'engrenage).

#### Filtrer les équipements

Les filtres `Statut opérationnel`, `Catégorie`, `Numéro d'équipement` et `Numéro de série` sont affichés par défaut. D'autres filtres (`Type`, `Hors catalogue`, `Date d'installation`, `Date de remplacement dû` et `Notes`) peuvent être ajoutés avec le bouton `Ajouter un filtre`. Plusieurs filtres peuvent être combinés, et `Réinitialiser` les supprime tous.

![Filtrer les équipements](images-fr/equipment_filter.png)

#### Supprimer des équipements

Sélectionnez les actifs à l'aide des cases à cocher, puis cliquez sur `Supprimer` dans le pied de page. Une confirmation vous sera demandée. `Désélectionner` désélectionne tous les actifs.

![Supprimer des équipements de la chaîne du froid](images-fr/delete-coldchain-equipment.png)

### Importer et exporter

#### Import

Les actifs de la chaîne du froid peuvent être importés à partir d'un fichier de valeurs séparées par des virgules (csv) à l'aide du bouton `Importer`.

![Page Équipements montrant le bouton Importer mis en évidence](images-fr/equipment_import_button.png)

Cette action ouvre une fenêtre d'import. Cliquez sur `Téléchargez un modèle` pour télécharger un modèle csv qui peut être utilisé pour importer des actifs.

![Boîte de dialogue d'importation d'équipements de chaîne du froid avec zone de dépôt de fichier et lien Téléchargez un modèle](images-fr/equipment_import_modal.png)

Les actifs sont automatiquement attribués au dépôt connecté.

Il en va autrement lors de l'importation d'actifs sur le serveur central Open mSupply : un champ supplémentaire `Dépôt` sera requis pour attribuer les actifs à leurs dépôts respectifs.

Les informations devront être saisies dans le format fourni par le modèle csv pour qu'Open mSupply puisse traiter et téléverser ces données.

| Colonne                         | Description                                                                                   | Exemple                    | Obligatoire                         |
| :------------------------------ | :-------------------------------------------------------------------------------------------- | :------------------------- | :---------------------------------- |
| **Dépôt**                       | Le code du dépôt auquel l'actif doit être attribué                                            | CMS                        | \* (Open mSupply Central seulement) |
| **Numéro d'équipement**         | Le numéro d'actif attribué par l'organisation de l'utilisateur                                | 1                          | \*                                  |
| **Code catalogue**              | Le [code du catalogue d'actifs](/docs/catalogue/assets), c'est-à-dire le type d'actif à importer | E003/002                   | \*                                  |
| **Date d'installation**         | La date d'installation de l'actif dans le dépôt                                               | 14/01/2024                 |                                     |
| **Date de remplacement dû**     | La date à laquelle l'actif doit être remplacé                                                 | 14/01/2026                 |                                     |
| **Date de début de garantie**   | La date de début de la garantie de l'actif                                                    | 14/01/2024                 |                                     |
| **Date de fin de garantie**     | La date de fin de la garantie de l'actif                                                      | 14/01/2025                 |                                     |
| **Numéro de série**             | Le numéro de série de cet actif particulier                                                   | 123456789ABC               |                                     |
| **Statut**                      | Le [statut opérationnel](#historique-des-statuts) de l'actif                                  | Functional                 |                                     |
| **Remplacement nécessaire**     | Indique si l'actif doit être remplacé                                                         | TRUE                       |                                     |
| **Notes**                       | Notes générales sur l'actif                                                                   | Bureau du PEV              |                                     |
| **Propriétés de l'équipement**  | De nombreuses colonnes peuvent également être disponibles ici pour les propriétés d'actif configurées | energy_source: Electricity |                                     |

Lorsque vous êtes prêt, glissez-déposez le fichier csv dans la fenêtre ou cliquez sur le bouton `Rechercher les fichiers` pour sélectionner le fichier sur votre ordinateur. Une fois le fichier choisi, la fenêtre passe à l'étape `Vérification`, et `Importer` crée les actifs.

![Boîte de dialogue d'importation avec le bouton Rechercher les fichiers mis en évidence](images-fr/equipment_import_upload.png)

#### En cas de problème

Des erreurs surviennent parfois lors de l'importation d'équipements de la chaîne du froid. Voici quelques erreurs courantes que vous pourriez rencontrer :

##### Erreurs de téléversement

Après le téléversement de votre fichier CSV, vos données sont validées et affichées pour que vous puissiez les vérifier. À cette étape, si les données de votre fichier ne sont pas valides, vous verrez le message `Impossible d'importer le fichier. Veuillez corriger les erreurs et réessayer` et vous ne pourrez pas passer à l'étape d'import.

![Boîte de dialogue d'importation d'équipements de chaîne du froid affichant des erreurs d'import avec leurs messages](images/cce_import_error.png)

Les erreurs courantes sont le téléversement d'un fichier d'un autre type que CSV, ou la présence de numéros d'équipement en double dans votre fichier. Vous verrez ces erreurs dans la colonne `Message d'erreur`.

Vous pouvez utiliser le bouton `Exporter` en bas de la fenêtre de téléversement pour télécharger un fichier CSV contenant les messages d'erreur, afin de comprendre ce qui n'a pas fonctionné.

Une fois les erreurs corrigées, cliquez sur `Annuler` et rouvrez la fenêtre d'import pour téléverser le fichier corrigé.

##### Avertissements de téléversement

Si certaines données sont manquantes ou incorrectes (comme la date d'installation et les autres colonnes de dates), vous verrez un message d'avertissement plutôt qu'une erreur. En effet, l'actif peut quand même être créé sans ces dates, mais il est recommandé de les renseigner.

![Boîte de dialogue d'importation d'équipements de chaîne du froid affichant des avertissements pour des actifs dont la date d'installation pose problème](images/cce_import_warning.png)

Une colonne `Avertissement` vous indiquera quels champs sont manquants ou incorrects. Vous pouvez tout de même poursuivre l'import avec ces données manquantes si vous le souhaitez.

<div class="note">Les tableurs reformatent parfois les dates dans un format que nous ne pouvons pas traiter. Si vos dates manquent à l'import, vérifiez votre fichier CSV et assurez-vous que les dates sont au format JJ/MM/AAAA !</div>

##### Erreurs d'import

L'étape d'import est celle où les nouveaux équipements de la chaîne du froid sont réellement créés dans le système. En cas d'erreur à cette étape, vous verrez le message `Certains ou tous les équipements n'ont pas pu être importés`. Les lignes sans erreur auront tout de même été importées :

![Boîte de dialogue d'importation d'équipements de chaîne du froid affichant un échec d'import avec les messages d'erreur](images/cce_failed_to_import.png)

Cela se produit généralement lorsque votre fichier d'import contient un actif ayant le même numéro d'équipement qu'un actif existant. Vous verrez le message d'erreur dans la colonne `Message d'erreur`. Là encore, vous pouvez exporter un fichier CSV contenant les messages d'erreur pour comprendre ce qui n'a pas fonctionné.

#### Export

Une liste des actifs existants peut être exportée au format CSV à l'aide du bouton `Exporter CSV`. La flèche à côté du bouton vous permet d'exporter plutôt vers Excel.

![Bouton Exporter CSV, avec sa flèche pour exporter vers Excel](images-fr/export.png)

### Scanner un code QR

Un scanner de codes-barres connecté à Open mSupply est toujours à l'écoute tant que la liste des équipements est ouverte. L'état du scanner est affiché dans la barre d'outils : `Scanner prêt`, ou `Scanner non connecté` si aucun scanner n'est configuré.

![État du scanner](images-fr/equipment_scan.png)

Si aucun scanner n'est connecté, référez-vous à la section [Scanners de code barre](/fr/docs/settings/devices/#scanners-de-codes-barres) de la documentation `Paramètres` et configurez un scanner avant de continuer. Sur un appareil Android équipé d'un appareil photo, il existe également un bouton `Scanner`, qui utilise l'appareil photo pour un scan à chaque appui.

Une fois que vous avez connecté un scanner, scannez un code QR.
Si une correspondance est trouvée lors du scan, vous serez redirigé vers la page de détails de cet équipement de la chaîne du froid. Sinon, il pourra vous être proposé de créer un nouvel actif pour cette étiquette.

<div class="note">Vous pouvez imprimer une étiquette QR code pour un équipement. Voir la section <a href="#imprimer-une-etiquette-d-equipement">Imprimer l'étiquette de l'équipement</a> pour plus de détails</div>

### Créer un nouvel actif

Les actifs de la chaîne du froid peuvent être créés manuellement avec le bouton `Ajouter un équipement`.

![Bouton Ajouter un équipement](images-fr/create_asset_button.png)

En cliquant, ce bouton ouvre la fenêtre `Ajouter un nouvel équipement du froid`.

Avec cette fenêtre, vous pouvez attribuer :

- le dépôt de l'actif (seulement disponible depuis `Gérer` > `Équipement` sur le serveur central Open mSupply)
- la catégorie d'actif
- l'article du catalogue d'actifs sur lequel l'actif sera basé : cela reliera les informations de l'article du catalogue (telles que le fabricant et le modèle) à cet actif nouvellement créé
- le numéro d'actif
- des notes sur l'actif

Si l'actif que vous créez ne fait partie ni du catalogue `OMS PQS` ni du catalogue `Général`, vous pouvez désactiver l'interrupteur `Utiliser le catalogue des équipements` pour créer un actif qui n'est pas basé sur un article du catalogue.

![Fenêtre de création d'un actif](images-fr/create_asset_modal.png)

### Gérer les équipements de la chaîne du froid

Cliquer sur une ligne de la liste affichera les détails de cet actif. Si votre actif appartient à la catégorie `Réfrigérateurs et congélateurs`, vous verrez alors des informations supplémentaires telles que la source d'énergie et le volume de stockage (capacité du réfrigérateur ou du congélateur classée en fonction de la température de l'article).

![Détails de l'équipement](images-fr/asset_detail_view.png)

Il y a 5 onglets disponibles pour gérer l'actif :

![Onglets de la vue détaillée](images-fr/asset_detail_view_tabs.png)

#### Onglet Général

Depuis l'onglet `Général`, vous pouvez :

- modifier le numéro d'équipement et le numéro de série
- attribuer les dates d'installation, de remplacement et de garantie, et indiquer que l'actif doit être remplacé
- attribuer des `Emplacements` de stockage à l'actif, sous la rubrique `Chaîne du froid`
- ajouter des notes et le donneur, sous `Informations supplémentaires`

<div class="tip">Plusieurs emplacements de stockage peuvent être attribués à un seul actif</div>

Vous pouvez également afficher le statut opérationnel actuel, la date de sa dernière mise à jour et la raison.

#### Détails

L'onglet `Détails` affiche les propriétés de l'actif, dans la section `Propriétés de l'équipement`.

![Page de détail d'un équipement montrant les propriétés de l'équipement, dont les dimensions et le dispositif de surveillance de la température](images-fr/equipment_detail.png)

#### Historique des statuts

L'onglet `Historique des statuts` montre l'historique du statut opérationnel de l'actif, ainsi que les éventuelles entrées de [cartographie des températures](/docs/coldchain/equipment/temperature-mapping/). Chaque entrée est affichée sous forme de carte avec l'utilisateur, la raison, les observations et les éventuels documents. Les entrées peuvent être filtrées par date et par événement (`Tout`, `Changement de statut` ou `Cartographie des températures`).

Les statuts opérationnels disponibles sont :

- Fonctionnel
- Fonctionnel mais nécessite réparation
- En panne
- Non-installé
- Non-utilisé
- Irréparable
- Au rebut

![Onglet Historique des statuts](images-fr/status_logs_tab.png)

#### Documents

L'onglet `Documents` affiche les documents qui ont été téléversés pour l'article du catalogue d'actifs auquel appartient l'actif, ainsi que les documents téléversés pour cet actif.

Des documents supplémentaires peuvent être téléversés pour cet actif avec `Importer des documents`. Ils sont listés sous `Documents téléversés`, avec leur date de téléversement et leur taille.

![Onglet des documents de l'actif](images-fr/documents_tab.png)

<!--
TODO: Add link to central server docs when they are created
-->

Les documents téléversés ici seront synchronisés avec le serveur central, mais pas dans le cadre du processus de synchronisation habituel. Les fichiers ne seront envoyés que lorsqu'il n'y a aucune autre information à synchroniser, ce qui signifie que l'ajout de documents n'entraînera pas de retard dans les expéditions ou dans l'arrivée des stocks.

#### Journal

L'onglet `Journal` montre le journal d'activité de cet actif.

Il enregistre toutes les actions de l'utilisateur qui ont été entreprises pour cet actif à l'aide du système Open mSupply.

### Barre d'outils

#### Mettre à jour le statut

Cliquer sur le bouton `Mettre à jour le statut` permet de soumettre un nouveau `rapport de statut opérationnel` pour l'équipement.

![Page de détail d'un équipement montrant le bouton Mettre à jour le statut mis en évidence](images-fr/update_status_button.png)

Ceci ouvre la fenêtre du rapport de statut opérationnel.

![Fenêtre Mettre à jour le statut avec les champs nouveau statut opérationnel, raison et observations](images-fr/status_log_modal.png)

Ici, vous pouvez saisir :

- Un nouveau statut opérationnel
- Une raison pour le nouveau statut opérationnel
- Toutes observations ou notes

Des documents supplémentaires, notamment des photos, peuvent également être téléversés pour ce rapport de statut opérationnel, dans la zone de téléversement en bas de la même fenêtre. Cliquez sur `OK` pour enregistrer le rapport.

![Fenêtre Mettre à jour le statut avec la zone de téléversement de documents mise en évidence](images-fr/status_log_document_upload.png)

Ces documents peuvent être consultés dans l'onglet `Historique des statuts`.

![Document de l'historique des statuts](images-fr/status_log_document.png)

#### Imprimer une étiquette d'équipement

Pour vous aider à identifier les actifs, vous pouvez imprimer une étiquette avec un code QR pour votre actif. Celle-ci peut ensuite être scannée (voir ci-dessus) pour identifier facilement un actif dans votre système.

Cliquez simplement sur le bouton `Imprimer l'étiquette de l'équipement` et une étiquette avec un code QR sera imprimée, si vous avez configuré une imprimante d'étiquettes.

Pour configurer une imprimante d'étiquettes, référez-vous à la section [Impression d'étiquettes](/fr/docs/settings/devices/#impression-d-etiquettes) des pages Paramètres.

L'étiquette indiquera le code et le numéro de série, par exemple :

![Exemple d'étiquette QR](images/sample_qr_label.jpg)
