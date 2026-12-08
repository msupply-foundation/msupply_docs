+++
title = "Vaccinations"
description = "Programmes de vaccination"
date = 2022-05-17T16:20:00+00:00
updated = 2022-05-17T16:20:00+00:00
draft = false
weight = 61
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

## Configuration

Les programmes de vaccination de base sont configurés sur le serveur central mSupply.

Pour la fonctionnalité GAPS, il vous suffit de configurer une nouvelle liste maîtresse et de la marquer comme programme de vaccination.

![OG immunisation program](images/og_immunisation_program.png)

Pour les [programmes patients](/docs/programs/patient-programs/) de vaccination, contactez votre administrateur pour la mise en place.

Une fois le programme de vaccination de base créé, il peut être configuré plus en détail sur le [Serveur Central Open mSupply](/docs/getting-started/central-server). Voir la section <a href="#autorisations-et-restrictions">Autorisations et restrictions</a> pour plus de détails.

## Consulter les programmes de vaccination

Choisissez `Programmes` > `Vaccinations` dans le panneau de navigation.

![goto: immunizations](images-fr/goto_immunizations.png)

Une liste de programmes de vaccination vous sera présentée :

![immunizations list](images-fr/immunizations.png)

La liste des programmes de vaccination est divisée en 2 colonnes :

| Colonne                         | Description                                                           |
| :------------------------------ | :-------------------------------------------------------------------- |
| **Nom du Programme**            | Le nom du programme de vaccination                                    |
| **Calendriers de vaccination**  | Les calendriers de vaccination qui font partie de ce programme        |

Pour trouver un programme par son nom, cliquez sur `Ajouter un filtre` et choisissez `Nom du Programme`.

## Consulter les détails d'un programme de vaccination

Pour voir un programme de vaccination plus en détail, cliquez dessus. Cela vous amènera à la page de détails de ce programme.

![immunizations: detail](images-fr/immunizations_detail.png)

Pour revenir à la liste des programmes de vaccination, cliquez sur `Vaccinations` dans le fil d'Ariane en haut de la page.

### Calendriers de vaccination

La vue détaillée du programme de vaccination vous présente la liste des calendriers de vaccination qui font partie du programme.

La liste des calendriers de vaccination est divisée en 3 colonnes :

| Colonne                 | Description                                              |
| :---------------------- | :------------------------------------------------------- |
| **Nom**                 | Le nom du calendrier de vaccination                      |
| **Cible démographique** | La population qui doit recevoir le calendrier de vaccination |
| **Doses (total)**       | Le nombre de doses comprises dans le calendrier          |

### Ajouter un nouveau calendrier de vaccination

Pour ajouter un nouveau calendrier de vaccination, cliquez sur le bouton `Ajouter un calendrier de vaccination` en haut à droite.

![vaccine course: add button](images-fr/vaccine_course_add_button.png)

Cela ouvrira la fenêtre `Ajouter une fiche vaccin`, dans laquelle vous pourrez saisir les détails du nouveau calendrier de vaccination. La fenêtre comporte deux onglets : `Détails du schéma` et `Taux par dépôt`.

![vaccine course: create modal](images-fr/vaccine_course_add.png)

Dans l'onglet `Détails du schéma`, les champs sont regroupés en sections :

- **Fiche vaccin** : le `Nom de la fiche vaccin` et les `Articles vaccinaux`. Ces deux champs sont obligatoires.
- **Prévisions** : la `Cible démographique`, le `Taux de couverture`, le `Taux de déperdition`, les `Doses moyennes par personne et par an` et `Inclure dans les calculs des besoins (GAPS)`. Les taux de couverture et de déperdition sont obligatoires.
- **Calendrier des doses** : la case à cocher `Les doses peuvent être passées` et le tableau des doses (voir [Doses](#doses) ci-dessous).

`Doses moyennes par personne et par an` est le nombre moyen de doses qu'une personne de la population cible reçoit en un an ; il sert à prévoir la quantité à commander. Laissez ce champ vide pour compter chaque année toutes les doses du calendrier, ce qui convient à une population entièrement renouvelée chaque année, comme les naissances.

#### Taux par dépôt

Par défaut, les taux de couverture et de déperdition d'un calendrier de vaccination s'appliquent à tous les dépôts qui l'administrent. Si vos dépôts ont des taux différents, vous pouvez toutefois remplacer les valeurs par défaut dépôt par dépôt.

Pour commencer, cliquez sur l'onglet `Taux par dépôt` en haut de la fenêtre du calendrier de vaccination :

![vaccine course: configure per-store button](images-fr/vaccine_course_configure_per_store_button.png)

Un tableau s'affiche, dans lequel vous pouvez définir un taux de déperdition et un taux de couverture pour chaque dépôt. Saisissez du texte dans le champ `Filtrer par nom de dépôt` pour trouver un dépôt. Tout dépôt laissé vide utilisera le taux global défini sur le calendrier de vaccination lui-même.

![vaccine course: per-store rates table](images-fr/vaccine_course_configure_per_store_table.png)

Les taux sont enregistrés avec le reste du calendrier de vaccination lorsque vous cliquez sur `Sauvegarder`.

#### Doses

Pour ajouter des doses au calendrier de vaccination, cliquez sur le bouton `(+) Dose`. Cela ajoute une nouvelle ligne au tableau `Calendrier des doses`, où vous pouvez saisir les détails de la dose, notamment le moment où elle peut être administrée.

![vaccine course: dose edit table](images-fr/vaccine_course_dose_edit.png)

Le tableau du calendrier des doses est divisé en 7 colonnes :

| Colonne                                    | Description                                                                                                                                  |
| :----------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dose #**                                 | Le numéro de la dose dans le calendrier                                                                                                      |
| **Libellé**                                | Le libellé de la dose, qui apparaît sur la [carte de vaccination](/fr/docs/programs/patient-programs/#cartes-de-vaccination)                         |
| **Depuis l'âge de**                        | Âge minimum recommandé pour recevoir la dose (en années et en mois)                                                                          |
| **Jusqu'à l'âge de**                       | Âge maximum recommandé pour recevoir la dose (en années et en mois)                                                                          |
| **Libellé d'âge personnalisé**             | Libellé d'âge personnalisé à afficher sur la carte de vaccination. S'il n'est pas défini, la valeur par défaut est `Depuis l'âge de` (par ex. `6 ans`) |
| **Délai min avant dose suivante (jours)**  | Nombre minimum de jours avant que le patient ne reçoive la dose suivante                                                                     |
| **Supprimer**                              | Cliquez sur l'icône de corbeille pour supprimer cette dose                                                                                   |

<div class="note">
  Si vous utilisez des libellés d'âge personnalisés, assurez-vous que le libellé est le même pour toutes les doses du programme de vaccination ayant le même <code>Depuis l'âge de</code>. Par exemple, si vous voulez remplacer « 0 mois » par « Naissance », toutes les doses de tous les calendriers de vaccination dont le <code>Depuis l'âge de</code> est de 0 mois devront avoir le libellé d'âge personnalisé « Naissance ». Cela garantit le bon regroupement des doses sur la carte de vaccination.
</div>

Une fois que vous êtes satisfait des détails du calendrier de vaccination, cliquez sur `Sauvegarder` pour enregistrer le nouveau calendrier de vaccination.

Cliquez sur `Annuler` à tout moment pour fermer la fenêtre et abandonner vos modifications.

<div class="note">Les articles ajoutés dans le champ <strong>Articles vaccinaux</strong> sont des articles alternatifs pouvant être dispensés. Cela ne signifie pas que chaque article sélectionné est dispensé pour une dose. Par exemple, si deux fabricants différents fournissent un même vaccin, vous pouvez ajouter les deux comme articles vaccinaux. Cela ne doublera pas le nombre de doses !</div>

### Modifier un calendrier de vaccination

Pour consulter ou modifier les détails d'un calendrier de vaccination, cliquez sur sa ligne dans la liste. Cela ouvre la fenêtre `Modifier un calendrier vaccinal`, dans laquelle vous pouvez consulter ou modifier tous les détails. Le bouton `Sauvegarder` est disponible dès que vous avez fait une modification.

![vaccine course: edit modal](images-fr/vaccine_course_detail.png)

#### Passer des doses

Pour certains calendriers de vaccination, chaque dose compte et l'ordre dans lequel elles sont administrées est important.

En pratique, ce n'est cependant pas toujours possible. Par exemple : si un patient manque sa dose de naissance (VPOb0), il ne devrait pas avoir à la rattraper plus tard ; il peut simplement passer à la dose suivante (VPOb1) lors de sa prochaine visite. Pour permettre ce type de souplesse pour un calendrier de vaccination, cochez la case `Les doses peuvent être passées` au-dessus du tableau `Calendrier des doses`.

Voici comment fonctionne le passage de doses :

- Lorsque vous administrez une dose qui n'est pas la suivante dans la séquence, une fenêtre d'avertissement s'affiche pour confirmer votre choix
- Toutes les doses passées sont automatiquement marquées comme **Non administré(e)**
- Comme d'habitude, seule la dose enregistrée le plus récemment (qu'elle soit **Donné** ou **Non administré(e)**) peut être modifiée

### Supprimer un calendrier de vaccination

Vous pouvez supprimer des calendriers de vaccination à partir de la liste.

Sélectionnez le calendrier de vaccination que vous souhaitez supprimer en cochant la case à l'extrémité gauche de la ligne. Vous pouvez sélectionner plusieurs calendriers de vaccination à supprimer en même temps. Vous pouvez même tous les sélectionner à l'aide de la case à cocher principale dans l'en-tête du tableau.

![vaccine courses: select to delete](images-fr/master-checkbox-immunisations.png)

Un pied de page s'affiche en bas de l'écran lorsqu'un calendrier de vaccination est sélectionné. Il indique le nombre de calendriers de vaccination sélectionnés (par exemple `3 Sélectionné`), un bouton `Supprimer` et un bouton `Désélectionner`. Cliquez sur `Supprimer`.

Il vous sera demandé de confirmer que vous souhaitez supprimer les calendriers de vaccination sélectionnés. Appuyez sur `Annuler` pour empêcher la suppression, ou sur `OK` pour confirmer.

![vaccine courses: confirm delete](images-fr/vaccine_courses_confirm_delete.png)

La fenêtre se ferme et la liste des calendriers de vaccination est actualisée. Un calendrier de vaccination en cours d'utilisation ne peut pas être supprimé : si l'un des calendriers sélectionnés ne peut pas être supprimé, un message `Ne peut pas faire ça !` vous en informe.

## Autorisations et restrictions

Les programmes de vaccination ne peuvent être gérés que sur le [Serveur Central Open mSupply](/docs/getting-started/central-server) et nécessitent la préférence du dépôt [`mobile: Utilise le module de vaccin`](https://docs.msupply.org.nz/cold_chain_equipment:mobile?s[]=vaccine#enable_the_vaccine_module_for_the_mobile_store).

![mSupply Store Preference Vaccine Module](images/vaccine_module.png)

Pour configurer des programmes de vaccination ou des calendriers de vaccination, vous devez disposer de l'autorisation `Peut modifier les données centrales` activée dans l'[onglet Autorisations Open mSupply](https://docs.msupply.org.nz/admin:managing_users?s[]=permission#open_msupply_permissions_tab) de votre dépôt central.

![Can Modify Central Data Permission](images/can_modify_central.png)
