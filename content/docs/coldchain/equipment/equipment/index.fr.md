+++
title = "Equipements"
description = "Gestion des Equipements de la chaîne du froid"
date = 2023-11-08T15:20:00+00:00
updated = 2023-11-08T15:20:00+00:00
draft = false
weight = 10
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Le logiciel de gestion de la chaîne du froid est un registre numérique permettant la création et la gestion des actifs de la chaîne du froid. Il permet aux services de santé de gérer, d'enregistrer les historiques de fonctionnement et de mettre à jour la localisation des équipements de la chaîne du froid.

A partir de **Chaîne du froid** > **Équipement**, l'ensemble des actifs tangibles ou équipements du dépôt actuel sont visibles.

<!--
TODO: Add link to central server docs when they are created
-->

Sur le serveur central Open mSupply, les équipements de la chaîne du froid de **tous** les dépôts sont visibles depuis **Gérer** > **Équipement**, qui ajoute une colonne et un filtre `Dépôt`. **Chaîne du froid** > **Équipement** affiche toujours uniquement le dépôt actuel.

![goto equipment](images-fr/equipment.png)

Ici, vous pouvez consulter tous les équipements de la chaîne du froid disponibles sur votre site.

La liste des équipements est divisée en 11 colonnes:

| Column                     | Description                                                                                             |
| :------------------------- | :------------------------------------------------------------------------------------------------------ |
| **Numéro d'équipement**    | Le numéro d'actif                                                                                       |
| **Catégorie**              | La catégorie d'actif, par exemple `Réfrigérateurs et congélateurs`                                      |
| **Type**                   | Le type d'actif                                                                                         |
| **Fabricant**              | Le fabricant de votre actif                                                                             |
| **Modele**                 | Le numéro de modele de votre actif                                                                      |
| **Statut opérationnel**    | L'état de fonctionnement de votre actif, par exemple `Fonctionnel`                                      |
| **Numéro de série**        | Le numéro de série de l'actif                                                                           |
| **Hors-catalogue**         | Désigne si l'actif a ete créé hors actif catalogue (voir [Catalogue > Assets](/docs/catalogue/assets/)) |
| **Date d'installation**    | La date d'installation de l'actif                                                                       |
| **Date de remplacement dû** | La date à laquelle l'actif doit être remplacé                                                          |
| **Notes**                  | Notes entrées au sujet de l'actif                                                                       |

![Equipment nav](images-fr/equipment_list.png)

#### Paginer les équipements

La liste peut afficher un nombre fixe d'actifs par page. Le nombre total d'actifs est affiché sous la forme `N lignes` en haut à droite de la liste.

Si vous disposez de plus d'actifs que la limite actuelle, vous pouvez accéder aux autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche en bas de la page.

Vous pouvez également sélectionner un nombre différent de lignes à afficher par page depuis les paramètres du tableau (l'icône d'engrenage).

#### Filtrer les équipements

Les filtres `Statut opérationnel`, `Catégorie`, `Numéro d'équipement` et `Numéro de série` sont affichés par défaut. D'autres filtres (`Type`, `Hors catalogue`, `Date d'installation`, `Date de remplacement dû` et `Notes`) peuvent être ajoutés avec le bouton `Ajouter un filtre`. Plusieurs filtres peuvent être combinés, et `Réinitialiser` les supprime tous.

![Filtrer les actifs](images-fr/equipment_filter.png)

#### Supprimer des actifs

Sélectionnez les actifs à l'aide des cases à cocher, puis cliquez sur `Supprimer` dans le pied de page. Une confirmation vous sera demandée. `Désélectionner` désélectionne tous les actifs.

![Supprimer](images/delete_rows.png)

### Importer et exporter

#### Import

Les actifs de la chaîne du froid peuvent être importés à partir d'un fichier de valeurs séparées par des virgules (csv) à l'aide du bouton `Importer`

![Page Équipements montrant le bouton Importer mis en évidence](images-fr/equipment_import_button.png)

Cette action ouvre une fenêtre d'import.

![Boîte de dialogue d'importation d'équipements de chaîne du froid avec zone de dépôt de fichier et lien Télécharger un modèle](images-fr/equipment_import_modal.png)

Un exemple de modèle CSV est disponible en téléchargement ici :

![Boîte de dialogue d'importation d'équipements de chaîne du froid avec zone de dépôt de fichier et lien Télécharger un modèle](images-fr/equipment_import_modal.png)

Lors de l’importation d’actifs depuis un dépôt, ils seront attribués à ce dépôt.

<!--
TODO: Add link to central server docs when they are created
-->

Lors de l'importation d'actifs sur le serveur central, un champ supplémentaire « dépôt » sera requis pour attribuer les actifs à leurs dépôt respectifs.

Les informations devront être saisies dans le format fourni par le modèle csv pour qu'Open mSupply puisse traiter et télécharger ces données.

| Colonne                    | Description                                                    | Exemple       | Obligatoire            |
| :------------------------- | :------------------------------------------------------------- | :------------ | :--------------------- |
| **Numéro de série**        | Le numéro d'actif attribué par l'organisation de l'utilisateur | 1             | \*                     |
| **Code Article Catalogue** | Le code du catalogue d'actifs - le type d'actif à importer     | E003/002      | \*                     |
| **Dépôt**                  | Le code du dépôt auquel l'actif' doit être affecté             | CMS           | \* (seulement central) |
| **Notes**                  | Note générales sur l'équipement                                | Bureau du PEV |                        |
| **Numéro de série**        | Le numéro de série de cet actif particulier                    | 123456789ABC  |                        |
| **Date d'insytallation**   | Date d'installation de l'actif dans le dépôt                   | 2024-01-14    |                        |

Un fichier csv peut être téléchargé une fois créé dans le format exemple. Une fois le fichier choisi, la fenêtre passe à l'étape `Vérification`, et `Importer` crée les équipements.

![Boîte de dialogue d'importation avec le bouton Parcourir les fichiers mis en évidence](images-fr/equipment_import_upload.png)

#### Export

Une liste d'actifs peut être exportée au format CSV à l'aide du bouton `Exporter CSV`.

![Bouton Exporter](images/export.png)

### Scanner un code QR

Un scanner de codes-barres connecté à Open mSupply est toujours à l'écoute tant que la liste des équipements est ouverte. L'état du scanner est affiché dans la barre d'outils : `Scanner prêt`, ou `Scanner non connecté` si aucun scanner n'est configuré.

![État du scanner](images-fr/equipment_scan.png)

Si aucun scanner n'est connecté, référez-vous à la section [Scanners de code barre](/docs/settings/devices/#barcode-scanners) de la documentation `Paramètres` et configurez un scanner avant de continuer. Sur un appareil Android équipé d'un appareil photo, il existe également un bouton `Scanner`, qui utilise l'appareil photo pour un scan à chaque appui.

Une fois que vous avez connecté un scanner, scannez un code QR.
Si une correspondance est trouvée lors de la numérisation, vous serez redirigé vers la page de détails de cet élément d'équipement de la chaîne du froid. Sinon, il pourra vous être proposé de créer un nouvel actif pour cette étiquette.

<div class="note">Vous pouvez imprimer une étiquette QR code pour un équipement. Voir la section <a href="#imprimer-une-etiquette-d-equipement">Imprimer l'étiquette de l'équipement</a> pour plus de détails</div>

### Créer un nouvel actif

Les actifs de la chaîne du froid peuvent être créés manuellement avec le bouton `Ajouter un équipement`.
![Bouton Ajouter un équipement](images-fr/create_asset_button.png)

En cliquant, ce bouton ouvre la fenêtre `Ajouter un nouvel équipement du froid`.

Avec cette fenêtre, vous pouvez allouer:

- le dépôt pour l'actif (seulement disponible depuis **Gérer** > **Équipement** sur le serveur central Open mSupply)
- la catégorie d'actif
- l'article du catalogue d'actif auquel l'actif fait référence: Cela reliera les informations de l'élément du catalogue (telles que le fabricant et le modèle) à cet actif nouvellement créé.
- le numéro d'actif
- les notes sur cet équipement

Si l'actif que vous créez ne fait partie ni du catalogue `OMS PQS` ni du catalogue `Général`, vous pouvez désactiver l'interrupteur `Utiliser le catalogue des équipements` pour créer un actif qui n'est pas basé sur un élément du catalogue.

![Créer un modele d'actif](images-fr/create_asset_modal.png)

### Gérer les équipements de la chaîne du froid

Cliquer sur une ligne de la liste affichera les détails de cet actif. Si votre actif appartient à la catégorie « Réfrigérateurs et congélateurs », vous verrez alors des informations supplémentaires telles que la source d'énergie et le volume de stockage (capacité du réfrigérateur ou du congélateur classée en fonction de la température de l'article).

![Détails de l'équipement](images-fr/asset_detail_view.png)

Il y a 4 onglets disponibles pour gérer l'actif :

![Onlets vue détaillée](images-fr/asset_detail_view_tabs.png)

#### Onglet Résumé

Depuis l'onglet `Résumé`, vous pouvez:

- éditer le numéro d'équipement et le numéro de série
- allouer les dates d'installation, de remplacement et de garantie, et indiquer que l'actif doit être remplacé
- attribuer des `Emplacements` à l'actif, sous la rubrique `Chaîne du froid`
- ajouter des notes et le donateur, sous `Informations supplémentaires`

<div class="Astuce">Plusieurs emplacements peuvent être attribués à un seul actif</div>

Vous pouvez également afficher le statut fonctionnel actuel, la date de sa dernière mise à jour et la raison.

#### Historique des statuts

L'onglet `Historique des statuts` montre l'historique du statut fonctionnel de l'actif, ainsi que les éventuelles entrées de [cartographie des températures](/docs/coldchain/equipment/temperature_mapping/). Chaque entrée est affichée sous forme de carte avec l'utilisateur, la raison, les observations et les éventuels documents. Les entrées peuvent être filtrées par date et par événement (`Tout`, `Changement de statut` ou `Cartographie des températures`).

![Onglet Journal des états](images-fr/status_logs_tab.png)

#### Documents

L'onglet `Documents` affiche les documents qui ont été téléchargés pour l'élément du catalogue d'actifs auquel appartient l'actif, ainsi que les documents téléchargés pour cet actif.

Des documents supplémentaires peuvent être téléchargés pour cet actif avec `Importer des documents`. Ils sont listés sous `Documents téléversés`, avec leur date de téléversement et leur taille.

![Onglet des documents des actifs](images-fr/documents_tab.png)

<!--
TODO: Add link to central server docs when they are created
-->

Les documents téléchargés ici seront synchronisés avec le serveur central, mais pas dans le cadre du processus de synchronisation habituel. Les fichiers ne seront envoyés que lorsqu'il n'y a aucune autre information à synchroniser, ce qui signifie que l'ajout de documents n'entraînera pas de retard dans les expéditions ou dans l'arrivée des stocks.

#### Journal

L'onglet `Journal` montre le journal d'activité de cet actif particulier.

Ceci enregistre toutes les actions de l'utilisateur qui ont été entreprises pour cet actif à l'aide du système Open mSupply.

### Bar d'action

#### Mettre à jour le statut

Cliquer sur le bouton `Mettre à jour le statut` permet de soumettre un nouveau `rapport de statut fonctionnel` pour l'équipement.

![Page de détail d'un équipement montrant le bouton Mettre à jour le statut mis en évidence](images-fr/update_status_button.png)

Ceci ouvre la fenêtre du rapport de statut fonctionnel.

![Fenêtre Mettre à jour le statut avec les champs nouveau statut fonctionnel, raison et observations](images-fr/status_log_modal.png)

Ici, vous pouvez saisir :

- Un nouveau statut fonctionnel
- Une raison pour le nouveau statut fonctionnel
- Toutes observations ou notes

Des documents supplémentaires, notamment des photos, peuvent également être téléchargés pour ce rapport de statut fonctionnel, dans la zone de téléversement en bas de la même fenêtre. Cliquez sur `OK` pour enregistrer le rapport.

![Fenêtre Mettre à jour le statut avec la zone de téléversement de documents mise en évidence](images-fr/status_log_document_upload.png)

Ces documents peuvent etre consultés dans l'onglet `Historique des statuts`.

![Document de l'historique des statuts](images-fr/status_log_document.png)

#### Imprimer une étiquette d'équipement

Pour vous aider à identifier les actifs, vous pouvez imprimer une étiquette de code QR pour votre actif. Celui-ci peut ensuite être analysé (voir ci-dessus) pour identifier facilement un actif dans votre système.

Cliquez simplement sur le bouton `Imprimer l'étiquette de l'équipement` et une étiquette avec un code QR sera imprimée, si vous avez configuré une imprimante d'étiquettes.

Pour configurer une imprimante d'étiquette, référez-vous a la section [Impression d'étiquette](/docs/administration/devices/#label-printing) des pages Administrateur.

L'étiquette indiquera le code et le numéro de série, par exemple :

![Echantillon QR](images/sample_qr_label.jpg)
