+++
title = "Surveillance"
description = "Surveillance des températures et outils de rapport"
date = 2023-11-08T15:20:00+00:00
updated = 2023-11-08T15:20:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La section Surveillance affiche les données de surveillance des températures de la chaîne du froid de trois manières différentes :

1. Un graphique qui affiche visuellement les données de température de tous les capteurs
2. Une liste de toutes les excursions enregistrées
3. Une liste de tous les journaux de température

<div class="note">
Les données de température peuvent être importées dans Open mSupply par Bluetooth (par ex. les <a href="https://msupply.foundation/open-msupply/cold-chain/#mSupplySensor" target="_blank">capteurs de température mSupply</a>) ou par USB (par ex. les <a href="https://msupply.foundation/open-msupply/cold-chain/#BerlingerSensor" target="_blank">Fridge-tags / Q-tags Berlinger)</a> – voir <a href="https://docs.msupply.foundation/docs/coldchain/sensors/#connecting-sensors">Connexion des capteurs</a> pour plus d'informations.
</div>

### Observer les données de surveillance

Choisissez `Chaîne du froid` > `Surveillance` dans le panneau de navigation.

![Aller à la surveillance](images-fr/goto_monitoring.png)

Cette page contient trois onglets, affichés dans l'en-tête de la page, qui présentent différentes vues des données de surveillance des températures. L'onglet affiché par défaut est l'onglet `Graphique`.

### Graphique

![Vue du graphique](images-fr/chart_view.png)

L'onglet Graphique, `Température par capteur`, affiche un graphique pour tous les capteurs configurés. Vous pouvez filtrer les données affichées par :

- Nom du capteur
- Emplacement
- Plage date/heure
- Type d'excursion
- En attente

Les filtres `Plage date/heure` et `En attente` sont affichés par défaut. Pour ajouter un autre filtre, cliquez sur `Ajouter un filtre` et choisissez-le dans la liste. Pour supprimer tous les filtres, cliquez sur `Réinitialiser`.

<div class="note">Par défaut, les données des dernières 24 heures sont affichées. Utilisez le filtre <code>Plage date/heure</code> pour observer une période plus longue.
</br></br>
Les filtres conservent également leurs valeurs lorsque vous passez d'un onglet à l'autre.
</br></br>
Le filtre de date et d'heure s'applique à tous les onglets de la section Surveillance.
</div>

![Filtre](images-fr/chart_filter.png)

Si le capteur a enregistré une excursion, une icône est affichée sur le graphique. Cliquer sur l'icône affiche les informations sur l'excursion, avec un bouton qui vous amène à la liste de toutes les excursions :

![Excursion sur le graphique](images-fr/chart_breach.png)

Pour fermer la fenêtre contextuelle, cliquez sur le x en haut à droite.

Le graphique affiche également des zones ombrées orange (en haut) et bleue (en bas). Elles représentent les seuils de température standard de 8°C et 2°C.

<div class="note">Si vous avez configuré des valeurs de seuil différentes, il est possible que vous voyiez des excursions en dehors de la plage standard.</div>

Si vous sélectionnez une période longue, il est possible que s'affiche un message d'alerte comme celui-ci :
![Alerte de graphique de chaîne du froid contenant trop de données](images-fr/chart_view_too_much_data.png)
Pour éviter cela, vous devrez peut-être sélectionner une période plus courte ou filtrer les données pour n'afficher que les capteurs qui vous intéressent.
Seuls les 8640 premiers points de données sont affichés sur le graphique.

### Excursions

L'onglet `Excursions` affiche la liste de toutes les excursions enregistrées.

![Excursions](images-fr/breaches_list.png)

La liste des excursions est divisée en 9 colonnes :

| Colonne                  | Description                                                                                                                       |
| :----------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
|                          | Une icône d'avertissement si l'excursion n'a pas été acceptée, ou une bulle avec le commentaire une fois qu'elle a été acceptée   |
| **Statut**               | Le statut de l'excursion peut être `Accepté` ou `En attente`                                                                      |
| **Nom du capteur**       | Nom du capteur                                                                                                                    |
| **Emplacement**          | Emplacement actuel lié au capteur                                                                                                 |
| **Début de l'excursion** | Date et heure de début de l'excursion                                                                                             |
| **Fin de l'excursion**   | Date et heure de fin de l'excursion, le cas échéant                                                                               |
| **Durée**                | La durée de l'excursion, si elle est terminée. Si l'excursion n'est pas terminée, `En cours` est affiché                          |
| **Type**                 | Le type d'excursion : il s'agit d'une combinaison de Chaud ou Froid (indiqué par l'icône et la couleur du texte) et de Consécutif ou Cumulatif |
| **Max / Min**            | La température enregistrée lors de la mise à jour de l'excursion, c'est-à-dire au début ou à la fin de l'excursion (si elle est terminée) |

Vous pouvez filtrer les données affichées par :

- Nom du capteur
- Emplacement
- Plage date/heure
- Type d'excursion
- En attente

Pour ajouter un filtre à la page, cliquez sur `Ajouter un filtre` et choisissez-le dans la liste. Pour supprimer les filtres appliqués, cliquez sur `Réinitialiser`.

<div class="note">Par défaut, les filtres `Plage date/heure` et `En attente` sont affichés sur la page de la liste des excursions.
</div>

![Filtre](images-fr/breach_filter.png)

**Fridge-tags Berlinger et événements d'excursion**

<div class="note"> Les Fridge-tags Berlinger enregistrent un événement d'excursion distinct pour chaque période de 24 heures. Si un événement d'excursion dure plus de 24 heures, il apparaît en conséquence dans Open mSupply sous la forme de plusieurs événements d'excursion distincts de 24 heures plutôt que d'un seul long événement.  </div>

#### Accepter les excursions

Depuis cette liste, vous pouvez choisir d'accepter une excursion, ce qui l'empêchera de s'afficher comme notification en haut de la page.
Si une excursion n'a pas été acceptée, une icône d'avertissement est affichée à gauche de la ligne. Le survol de cette icône affiche l'indication `Cliquez pour accepter cette excursion` :

![Bouton pour accepter une excursion](images-fr/breach_acknowledge_button.png)

Cliquer sur l'icône affiche la fenêtre `Accepter l'excursion`, dans laquelle vous pouvez saisir un commentaire pour accepter l'excursion :

![Fenêtre pour accepter une excursion](images-fr/breach_acknowledge.png)

Si une excursion est en cours, c'est-à-dire qu'elle n'est pas encore terminée, vous ne pouvez pas encore l'accepter et la fenêtre est désactivée :

![Excursion en cours ne pouvant pas être acceptée](images-fr/breach_acknowledge_ongoing.png)

Une fois l'excursion acceptée, l'icône d'avertissement n'est plus affichée sur la ligne de cette excursion. Une icône de bulle est affichée à la place. Le survol de cette icône (sur la version de bureau / web) ou un appui d'une seconde (sur tablette) affiche le commentaire :

![Commentaire de l'excursion](images-fr/breach_comment.png)

### Journal

L'onglet `Journal` affiche la liste de tous les journaux de température.

![Journaux](images-fr/log_list.png)

La liste des journaux de température est divisée en 5 colonnes :

| Colonne              | Description                                                                                                                                                                                   |
| :------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Date heure**       | Date et heure de l'activité la plus récente de ce capteur                                                                                                                                     |
| **Nom du capteur**   | Nom du capteur                                                                                                                                                                                |
| **Emplacement**      | Emplacement actuel lié au capteur                                                                                                                                                             |
| **Température**      | La température la plus récente transmise par le capteur                                                                                                                                       |
| **Type d'excursion** | Si le capteur a connu une excursion, indique le type de l'excursion la plus récente. Il s'agit d'une combinaison de Chaud ou Froid (indiqué par l'icône et la couleur du texte) et de Consécutif ou Cumulatif. |

Vous pouvez filtrer les données affichées par :

- Nom du capteur
- Emplacement
- Plage date/heure
- Type d'excursion
- En attente

Pour ajouter un filtre à la page, cliquez sur `Ajouter un filtre` et choisissez-le dans la liste.

![Filtre](images-fr/log_filter.png)

1. La liste peut afficher un nombre fixe de journaux par page. Le nombre total de journaux est affiché sous la forme `N lignes` en haut à droite de la liste.

2. Si vous disposez de plus de journaux que la limite actuelle, vous pouvez accéder aux autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche en bas de la page.

3. Vous pouvez également sélectionner un nombre différent de lignes à afficher par page depuis les paramètres du tableau (l'icône d'engrenage).

### Importer des Fridge-tags

Si vous utilisez des Fridge-tags Berlinger, vous pouvez importer les données directement dans Open mSupply. Pour cela, branchez la clé USB du Fridge-tag sur votre ordinateur.
Cliquez ensuite sur le bouton `Importer les données des capteurs` :

![Bouton Importer les données des capteurs](images-fr/import_fridge_tag_button.png)

Une fenêtre de navigation de fichiers s'ouvre, vous permettant de sélectionner le fichier `.txt` ou `.csv` des données du Fridge-tag. Cliquez simplement sur le fichier et attendez la fin de l'import.

<div class="note">Les appareils actuellement pris en charge sont les Fridge-tags et les Q-Tags de Berlinger.</div>

Si l'opération a réussi, un message s'affiche sous les filtres, par exemple `Succès ! 120 journaux et 2 excursions importées.` Si l'import échoue, le message en indique la raison :

![Import de Fridge-tag réussi](images/import_fridge_tag_success.png)

et si un nouveau capteur a été ajouté, la fenêtre `Nouveau capteur ajouté` vous demande si vous souhaitez lui attribuer un emplacement maintenant. Cliquez sur `OK` pour ouvrir les détails du capteur dans la page `Capteurs` :

![Nouveau capteur ajouté lors de l'import d'un Fridge-tag](images/import_fridge_tag_sensor_added.png)

<div class="note">Vous devrez peut-être attendre que le fichier texte soit généré après avoir connecté le Fridge-tag à votre ordinateur.</div>

Les appareils Berlinger suivants sont compatibles avec Open mSupply :

| Appareil                | Données d'excursion affichées | Graphique de température tracé |
| :---------------------- | :---------------------------- | :----------------------------- |
| **Q-tag CLm doc**       | Oui                           | Oui                            |
| **Q-tag CLm doc D**     | Oui                           | Oui                            |
| **Q-tag CLm doc Ice**   | Oui                           | Oui                            |
| **Q-tag CLm doc Ice R** | Oui                           | Oui                            |
| **Q-tag CLm doc L**     | Oui                           | Oui                            |
| **Q-tag CLm doc LR**    | Oui                           | Oui                            |
| **Fridge-tag 2**        | Oui                           | Non\*                          |
| **Fridge-tag 2E**       | Oui                           | Non\*                          |
| **Fridge-tag 2L**       | Oui                           | Oui                            |
| **Fridge-tag UL**       | Oui                           | Oui                            |

\*L'enregistreur ne capture pas les relevés de température individuels
