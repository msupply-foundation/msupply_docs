+++
title = "Capteurs"
description = "Gestion des capteurs de température"
date = 2023-11-08T15:20:00+00:00
updated = 2023-11-08T15:20:00+00:00
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

### Connexion des capteurs

Open mSupply prend en charge plusieurs types de capteurs de température.

Les méthodes de connexion pour chacun sont décrites ci-dessous.

#### Capteurs de température mSupply

mSupply Foundation fabrique ses propres [capteurs de température mSupply](https://msupply.foundation/open-msupply/cold-chain/#mSupplySensor).

Ces capteurs peuvent être connectés à Open mSupply via l'intégration avec l'application [mSupply Cold Chain](/coldchain/introduction/).

Pour configurer l'intégration, vous devrez configurer un nouvel utilisateur mSupply.

L'utilisateur est un utilisateur mSupply standard, avec la configuration suivante :

- Le dépôt par défaut assigné à l'utilisateur est celui auquel les données de température seront associées.
- Le dépôt devra faire partie du site avec lequel Open mSupply se synchronise. Consultez la section [Paramètres](/fr/docs/settings/synchronisation/#voir-les-parametres-de-synchronisation) pour voir avec quel site Open Supply se synchronise, puis l'écran [Synchronisation](https://docs.msupply.org.nz/synchronisation:sync_sites#viewing_sync_sites) pour vérifier que votre site inclut le bon dépôt.
- L'utilisateur doit avoir la permission Open Supply de `Accès API chaîne du froid` (voir ci-dessous)

![Permission API chaîne du froid](images/coldchain_permission.png)

À partir de là, suivez les étapes de la documentation de l'application mSupply Cold Chain pour [Intégration avec mSupply Desktop](/coldchain/desktop-integration/#msupply-desktop-setup-steps) en utilisant les nouveaux détails d'identification utilisateur mSupply créés ci-dessus à la place des détails d'identification du dépôt.

#### Fridge-tags et Q-tags

<div class="warning">Lors de l'importation de Fridge-tags sur une tablette, Android 12 ou ultérieur est requis</div>

Si vous utilisez des Fridge-tags Berlinger, vous pouvez importer les données directement dans Open mSupply. Pour ce faire, branchez la clé USB du Fridge-tag dans votre ordinateur.
Cliquez ensuite sur le bouton `Importer les données des capteurs` de la page `Surveillance` :

![Importer fridge tag](images-fr/import_fridge_tag.png)

Cela ouvrira une fenêtre de navigation de fichiers, vous permettant de sélectionner le fichier `.txt` ou `.csv` des données Fridge-tag. Cliquez simplement sur le fichier et attendez que l'importation se termine.

Voici comment se déroule le processus (il s'agit de la version de bureau mac) :

![Importer fridge tag : sélectionner fichier](images/import_fridge_tag_1_select.png)

Vous devriez ensuite voir un message de confirmation sous les filtres indiquant que l'importation a réussi :

![Importer fridge tag : succès](images/import_fridge_tag_2_success.png)

Si le capteur n'a pas encore été ajouté à votre système, la fenêtre `Nouveau capteur ajouté` vous demande si vous souhaitez lui attribuer un emplacement maintenant :

![Importer fridge tag : nouveau capteur](images/import_fridge_tag_3_new_sensor.png)

Cliquez sur `OK` pour ouvrir la fenêtre `Détails du capteur`. Sélectionnez un emplacement pour le capteur et cliquez sur `OK`

![Importer fridge tag : détail capteur](images-fr/import_fridge_tag_4_sensor_detail.png)

et enfin, confirmez les modifications :

![Importer fridge tag : confirmer](images-fr/import_fridge_tag_5_confirm.png)

<div class="note">Il se peut que vous deviez attendre que le fichier texte soit généré après avoir connecté le Fridge-tag à votre ordinateur.</div>

##### Dispositifs Berlinger compatibles

Les dispositifs Berlinger suivants sont compatibles avec Open mSupply :

| Dispositifs             | Données d'excursion affichées | Graphique de température affiché |
| :---------------------- | :---------------------------- | :------------------------------- |
| **Q-tag CLm doc**       | Oui                           | Oui                              |
| **Q-tag CLm doc D**     | Oui                           | Oui                              |
| **Q-tag CLm doc Ice**   | Oui                           | Oui                              |
| **Q-tag CLm doc Ice R** | Oui                           | Oui                              |
| **Q-tag CLm doc L**     | Oui                           | Oui                              |
| **Q-tag CLm doc LR**    | Oui                           | Oui                              |
| **Fridge-tag 2**        | Oui                           | Non\*                            |
| **Fridge-tag 2E**       | Oui                           | Non\*                            |
| **Fridge-tag 2L**       | Oui                           | Oui                              |
| **Fridge-tag UL**       | Oui                           | Oui                              |

\*Le dispositif enregistreur ne capture pas les journaux de température individuels

### Visualisation des capteurs

Choisissez `Chaîne du froid` > `Capteurs` dans le panneau de navigation.

![aller aux capteurs](images-fr/goto_sensors.png)

Vous verrez s'afficher une liste de capteurs (si vous n'en voyez aucun, vous n'avez peut-être pas encore importé de données ou intégré l'application mSupply Cold Chain !).

Depuis cet écran, vous pouvez voir une liste de capteurs et vous pouvez modifier un capteur.

### Liste des capteurs

![Liste des capteurs](images-fr/sensor_list.png)

1. La liste des capteurs est divisée en 10 colonnes :

| Colonne                | Description                                                                                      |
| :--------------------- | :----------------------------------------------------------------------------------------------- |
| **Nom**                | Nom du capteur                                                                                   |
| **Statut**             | Indique si le capteur est `Actif` ou `Inactif`                                                   |
| **ECF**                | Numéro d'inventaire de l'équipement de chaîne du froid auquel le capteur est associé             |
| **Emplacement**        | `Emplacement` de stockage de stock actuel du capteur                                             |
| **Numéro de série**    | Un identifiant unique pour le capteur                                                            |
| **Niveau de batterie** | Lecture de batterie la plus récente, en pourcentage                                              |
| **Dernier relevé**     | La température la plus récente rapportée par le capteur                                          |
| **Date heure**         | Date et heure de l'activité la plus récente pour ce capteur                                      |
| **Type de capteur**    | Le type de capteur, par exemple `mSupply` ou `Berlinger`                                         |
| **Type d'excursion**   | Si le capteur a connu une excursion, indique le type de l'excursion la plus récente              |

Par défaut, seuls les capteurs actifs sont affichés. Désactivez l'interrupteur `Actif uniquement` dans la barre d'outils pour voir également les capteurs inactifs. Vous pouvez filtrer la liste par `Numéro de série` et `Emplacement`, et par `Type de capteur` depuis `Ajouter un filtre`.

1. La liste peut afficher un nombre fixe de capteurs par page. Le nombre total de capteurs est affiché sous la forme `N lignes` en haut à droite de la liste.

2. Si vous avez plus de capteurs que la limite actuelle, vous pouvez naviguer vers les autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche en bas de la page.

3. Vous pouvez également sélectionner un nombre différent de lignes à afficher par page depuis les paramètres du tableau (l'icône d'engrenage).

### Modification d'un capteur

Cliquer sur une ligne de la liste ouvre la fenêtre `Détails du capteur` de ce capteur

![Détails du capteur](images-fr/sensor_details.png)

Sur cet écran, vous pouvez

- Modifier le nom du capteur
- Lier le capteur à un `Emplacement` de stockage de stock
- Indiquer si le capteur est actif ou inactif avec l'interrupteur `Actif`

Cliquez sur `OK` pour enregistrer vos modifications, puis confirmez-les.

<div class="note">Les noms des capteurs de température mSupply doivent être modifiés dans l'application mSupply Cold Chain</div>

Les autres détails du capteur, tels que le niveau de batterie et la dernière température enregistrée, sont également affichés sur cet écran.
