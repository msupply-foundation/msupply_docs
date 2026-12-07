+++
title = "Cartographie des chambres froides"
description = "Enregistrer les évaluations de cartographie des températures des chambres froides positives et négatives."
date = 2026-05-14
updated = 2026-05-14
draft = false
weight = 20
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = false
top = false
+++

La cartographie des chambres froides (aussi appelée **cartographie des températures**) consiste à évaluer et à documenter la répartition des températures à l'intérieur d'une chambre froide positive ou négative. La cartographie vérifie qu'une unité de stockage à froid maintient des températures acceptables dans tout son volume intérieur, et elle contribue de façon importante à garantir l'intégrité de la chaîne du froid pour les vaccins et les autres médicaments sensibles à la température.

Dans Open mSupply, vous pouvez enregistrer la date et les remarques de chaque exercice de cartographie des températures réalisé sur un équipement de type chambre froide positive ou négative. Le système conserve à la fois la date de la première cartographie et la date de la cartographie la plus récente de chaque équipement.

<div class="note">
La cartographie des températures n'est disponible que pour les équipements de la chaîne du froid de la catégorie <strong>Chambres froides positives et négatives</strong>. Elle n'est pas disponible pour les autres catégories d'équipements, comme les réfrigérateurs, les congélateurs ou les conteneurs isothermes.
</div>

## Consulter les dates de cartographie

Les dates de la première cartographie et de la cartographie la plus récente d'un équipement sont affichées dans la **vue détaillée de l'équipement**.

Pour consulter les dates de cartographie d'un équipement :

1. Allez dans `Chaîne du froid` > `Équipement` dans le panneau de navigation.
2. Cliquez sur l'équipement de type chambre froide positive ou négative que vous souhaitez consulter.
3. Ouvrez l'onglet `Détails`. Les dates de cartographie se trouvent dans la section `Propriétés de l'équipement`.

![Vue détaillée d'un équipement de la chaîne du froid affichant les champs Initial mapping date et Most recent mapping date](images-fr/cm_mapping_dates.png)

| Champ                        | Description                                                                          |
| :--------------------------- | :----------------------------------------------------------------------------------- |
| **Initial mapping date**     | La date de la toute première cartographie des températures enregistrée pour cet équipement |
| **Most recent mapping date** | La date de la cartographie des températures enregistrée le plus récemment            |

Ces dates sont calculées automatiquement à partir de tous les enregistrements de cartographie de l'équipement. Vous n'avez pas besoin de les mettre à jour manuellement.

## Enregistrer une cartographie des températures

Lorsqu'un exercice de cartographie des températures a été réalisé sur une chambre froide positive ou négative, enregistrez-le dans Open mSupply comme suit :

1. Allez dans `Chaîne du froid` > `Équipement` dans le panneau de navigation.
2. Trouvez l'équipement de type chambre froide positive ou négative et cliquez dessus pour ouvrir la vue détaillée.
3. Cliquez sur la flèche du bouton **Mettre à jour le statut** et choisissez **Cartographie des températures**.

![Vue détaillée de l'équipement avec l'option Cartographie des températures mise en évidence dans le menu Mettre à jour le statut](images-fr/cm_temperature_mapping_button.png)

La fenêtre **Cartographie des températures** s'ouvre.

![Fenêtre Cartographie des températures affichant les champs Date et Remarques](images-fr/cm_mapping_dialog.png)

4. Dans le champ **Date**, saisissez la date à laquelle la cartographie des températures a été réalisée. Par défaut, c'est la date du jour.

<div class="note">
Seules des dates passées ou la date du jour peuvent être sélectionnées. Les dates futures ne peuvent pas être enregistrées.
</div>

5. Dans le champ **Remarques**, saisissez les notes ou constatations utiles issues de l'exercice de cartographie : par exemple, les variations de température observées, les réglages apportés à l'équipement ou un résumé des résultats.

6. Cliquez sur **OK** pour enregistrer la cartographie.

Après l'enregistrement :

- Une nouvelle entrée de journal de cartographie de type **Cartographie des températures** est créée pour l'équipement.
- Les champs **Initial mapping date** et **Most recent mapping date** de l'équipement sont mis à jour automatiquement si la nouvelle date est antérieure à la date de première cartographie actuelle ou postérieure à la date de cartographie la plus récente actuelle.

## Historique des cartographies

Tous les enregistrements de cartographie des températures d'un équipement sont conservés sous forme d'entrées du journal de l'équipement. Pour consulter l'historique complet des cartographies :

1. Ouvrez la vue détaillée de l'équipement de type chambre froide positive ou négative.
2. Allez dans l'onglet **Historique des statuts**.
3. Réglez le filtre **Evénement** sur **Cartographie des températures** pour n'afficher que les enregistrements de cartographie.

![Onglet Historique des statuts filtré pour afficher les entrées Cartographie des températures](images-fr/cm_mapping_history.png)

Chaque entrée s'affiche sous forme de carte, intitulée avec la date à laquelle la cartographie a été réalisée et marquée **Cartographie des températures**. Elle indique :

| Champ           | Description                                                     |
| :-------------- | :-------------------------------------------------------------- |
| **Utilisateur** | L'utilisateur qui a enregistré la cartographie dans Open mSupply |
| **Raison**      | La raison, si une raison a été indiquée                         |
| **Remarques**   | Les notes saisies lors de l'enregistrement de la cartographie   |

## Importer les dates de cartographie

Si vous disposez d'enregistrements de cartographie antérieurs à votre utilisation d'Open mSupply, vous pouvez importer les dates de première cartographie et de cartographie la plus récente lors d'un [import en masse d'équipements de la chaîne du froid](/docs/coldchain/equipment/equipment/#import).

Lorsque des dates de cartographie figurent dans un fichier d'import, Open mSupply crée automatiquement en arrière-plan les entrées de journal de cartographie correspondantes, afin que ces dates fassent partie de l'historique de cartographie de l'équipement. Ainsi, les champs **Initial mapping date** et **Most recent mapping date** restent exacts, même lorsque les données sont chargées par import plutôt que par la fenêtre **Cartographie des températures**.

<div class="tip">
Pour en savoir plus sur le format du fichier d'import et les colonnes obligatoires, consultez <a href="/docs/coldchain/equipment/equipment/#import">Importer des équipements de la chaîne du froid</a>.
</div>
