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

La section Surveillance montre les données de surveillance de la chaîne du froid de trois manières:

1. Un graphique montrant un résumé des données de tous les capteurs
2. Une liste de toutes les anomalies enregistrées
3. Une liste de tous les journaux de température

Pour toutes ces options, vous pouvez importer les données d'un fridge tag. Pour plus d'information, voir ci-dessous.

### Observer les données de surveillance

Choisissez `Chaîne du froid` > `MSurveillance` dans le panneau de navigation.

![goto monitoring](images-fr/goto_monitoring.png)

Cette page contient trois onglets, affichés dans l'en-tête de la page, affichant différents apercus des données de controle des températures. L'onglet `Graphique` sera celui affiché par défaut.

### Graphique

![Apercu du graphique](images-fr/chart_view.png)

L'onglet Graphique, `Température par capteur`, montre un graphique avec tous les capteurs configurés. Vous pouvez filtrer les données par:

- Nom du capteur
- Emplacement
- Plage date/heure
- Type d'anomalie
- En attente

Les filtres `Plage date/heure` et `En attente` sont affichés par défaut. Pour ajouter un autre filtre, cliquez sur `Ajouter un filtre` et choisissez-le dans la liste. Pour supprimer tous les filtres, cliquez sur `Réinitialiser`. Le filtre périodique s'appliquera à tous les onglets de la section de surveillance.

<div class="note">Par défaut, les données des dernieres 24 heures sont affichées. Utilisez le filtre <code>Plage date/heure</code> pour observer une période de temps plus longue.</div>

![Filtre](images-fr/chart_filter.png)

Si le capteur a enregistré une breche ou une anomalie - une icone apparaitra sur le tableau. Cliquez sur l'icone pour faire apparaitre l'information sur l'anomalie avec un bouton vous amenant vers la liste de toutes les breches.

![Graphique des anomalies](images-fr/chart_breach.png)

S'affichent également sur le graphique des zones ombrées orange (en haut) et bleue (en bas). Elles représentent les seuils de température standard de 8°C et 2°C.

<div class="note">Si vous avez configuré différentes valeurs de seuil, il est possible que vous voyiez des anomalies en dehors de l'éventail standard.</div>

Si vous sélectionnez une période de temps longue, il est possible que s'affiche le message d'alerte suivant:
![Alerte de graphique de chaîne du froid contenant trop de données](images-fr/chart_view_too_much_data.png)
Pour éviter cela, sélectionnez une période plus courte ou choisissez un nombre de capteurs réduit.
Seuls les premiers 8640 points de donnée s'affichent sur le graphique.

### Anomalies

L'onglet `Anomalies` montre les enregistrements de toutes les breches

![Anomalies](images-fr/breaches_list.png)

La liste est divisée en 9 colonnes:

| Colonne            | Description                                                                                                                    |
| :----------------- | :----------------------------------------------------------------------------------------------------------------------------- |
|                    | Une icône d'avertissement si l'anomalie n'a pas été prise en compte, ou une bulle avec le commentaire une fois prise en compte  |
| **Statut**         | Le statut de la breche peut etre `Pris en compte` ou `Ignoré`                                                                  |
| **Nom du capteur** | Nom du capteur                                                                                                                 |
| **Emplacement**    | Emplacment actuel assigné au capteur                                                                                           |
| **Début**          | Date et heure de début de l'anomalie                                                                                           |
| **Fin**            | Date et heure de début de l'anomalie', si applicable                                                                           |
| **Durée**          | La durée de l'anomalie, si elle s'est terminée. `En cours` s'affiche si la breche n'est pas terminée.                          |
| **Type**           | Le type d'anomalie: ceci est une combinaison de Chaud ou Froid (voir la couleur du text et de l'icone) et Consécutif ou Cumulé |
| **Max / Min**      | La température enregistrée quand l'anomalie a été mise a jour, c'est a dire le debut ou la fin de l'anomalie.                  |

You can filter the data displayed by:

- Sensor name
- Location
- Date/time range
- Breach type
- Unacknowledged

To add a filter to the page, click `Add filter` and choose it from the list. To remove any applied filters, click `Clear all`.

![Filter](images-fr/breach_filter.png)

<div class="note">By default, the `Date/time range` and `Unacknowledged` filters are shown on the breach list view page.
</div>

**Berlinger Fridge-tags and breach events**

<div class="note"> Berlinger Fridge-tags record a separate breach event for each 24 hour period. If a breach event lasts longer than 24 hours these are reflected accordingly in Open mSupply as multiple, separate 24 hour breach events rather than one long breach event.  </div>

#### Acknowledging breaches

From this list, you can choose to acknowledge a breach which then will stop the breach showing as a notification at the top of the page.
If a breach has been unacknowledged you will see a warning icon on the left of the row. Hovering over it shows the hint `Press to acknowledge this breach`:

![Breach acknowledge button](images-fr/breach_acknowledge_button.png)

Clicking the icon will show the `Acknowledge breach` window, in which you can enter a comment to acknowledge the breach:

![Breach acknowledge dialog](images-fr/breach_acknowledge.png)

If a breach is ongoing, i.e. it has not ended yet, then you are unable to acknowledge it yet, and the window is disabled:

![Breach acknowledge ongoing](images-fr/breach_acknowledge_ongoing.png)

Once a breach is acknowledged, the warning icon is no longer shown for that breach row. Instead, a speech bubble icon is shown. Hovering over this (on the desktop / web version) or pressing it for a second (on tablets) will show the comment:

![Breach comment](images-fr/breach_comment.png)

### Journal

The log view shows a list of all temperature logs.

![Logs](images-fr/log_list.png)

The list of temperature logs is divided into 5 columns:

| Column          | Description                                                                                                                                                                            |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Date time**   | Date and time of the most recent activity for this sensor                                                                                                                              |
| **Sensor name** | Name of the Sensor                                                                                                                                                                     |
| **Location**    | Current location assigned to the sensor                                                                                                                                                |
| **Temperature** | The most recent temperature reported by the sensor                                                                                                                                     |
| **Breach type** | If the sensor has had a breach, this shows the type of the most recent breach. This is a combination of Hot or Cold (shown by the icon and text colour) and Consecutive or Cumulative. |

You can filter the data displayed by:

- Sensor name
- Location
- Date/time range
- Breach type
- Unacknowledged

To add a filter to the page, click `Add filter` and choose it from the list.

![Filter](images-fr/log_filter.png)

1. The list can display a fixed number of logs per page. The total number of logs is shown as `N rows` at the top right of the list.

2. If you have more logs than the current limit, you can navigate to the other pages by tapping on the page number or using the right or left arrows at the bottom of the page.

3. You can also select a different number of rows to show per page from the table settings (the gear icon).

### Importing Fridge-tags

If you are using Berlinger Fridge-tags, you can import the data directly into Open mSupply. To do this, insert the USB of the Fridge-tag into your computer.
Then click the `Import fridge sensor` button:

![Import fridge tag](images-fr/import_fridge_tag_button.png)

This will open a file browsing window, allowing you to select the `.txt` or `.csv` file of the Fridge-tag data. Simply click on the file and wait for the import to complete.

<div class="note">Currently supported devices are Fridge-tags and Q-Tags from Berlinger.</div>

Here's how the process looks (this is the mac desktop version):

![Import fridge tag](/docs/coldchain/sensors/images/import_fridge_tag.png)

<div class="note">You may need to wait for the text file to be generated after connecting the Fridge-tag to your computer.</div>

The following Berlinger devices are compatible with Open mSupply:

| Device                  | Breach data displayed | Temperature graph plotted |
| :---------------------- | :-------------------- | :------------------------ |
| **Q-tag CLm doc**       | Yes                   | Yes                       |
| **Q-tag CLm doc D**     | Yes                   | Yes                       |
| **Q-tag CLm doc Ice**   | Yes                   | Yes                       |
| **Q-tag CLm doc Ice R** | Yes                   | Yes                       |
| **Q-tag CLm doc L**     | Yes                   | Yes                       |
| **Q-tag CLm doc LR**    | Yes                   | Yes                       |
| **Fridge-tag 2**        | Yes                   | No\*                      |
| **Fridge-tag 2E**       | Yes                   | No\*                      |
| **Fridge-tag 2L**       | Yes                   | Yes                       |
| **Fridge-tag UL**       | Yes                   | Yes                       |

\*Logger device does not capture individual temperature logs
