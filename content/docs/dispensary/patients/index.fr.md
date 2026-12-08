+++
title = "Patients"
description = "Introduction aux Patients"
date = 2023-01-27T00:00:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Voir et gérer les patients"
toc = true
top = false
+++

Les patients peuvent être ajoutés et leurs informations modifiées depuis cette page.

### Patients

Pour utiliser les patients, assurez-vous que votre dépôt est en mode `Dispensaire` (voir la documentation sur les [dépôts virtuels](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) pour savoir comment faire).

### Ouvrir le menu Patient

Cliquez sur `Dispensaire` > `Patients` dans le panneau de navigation.

![Menu de navigation Dispensaire affichant l'option Patients](images/dispensary_menu.png)

La liste des patients visibles pour votre dépôt s'affiche.

### Liste des Patients

![Liste des patients affichant les colonnes Identifiant patient, NUIC, Date de création, Prénom, Nom, Genre, Date de naissance et Décédé](images/patient_list_view.png)

1. La liste des patients est divisée en 8 colonnes :

| Colonne                 | Description                           |
| :---------------------- | :------------------------------------ |
| **Identifiant patient** | L'identifiant du patient              |
| **NUIC**                | Code d'identification unique national |
| **Date de création**    | Date de création du patient           |
| **Prénom**              | Prénom                                |
| **Nom**                 | Nom                                   |
| **Genre**               | Genre                                 |
| **Date de naissance**   | Date de naissance du patient          |
| **Décédé**              | Si le patient est décédé              |

2. La liste peut afficher un nombre fixe de patients par page. Le nombre total de patients est affiché sous la forme `N lignes` en haut à droite de la liste.

![Nombre de lignes indiquant le nombre total de patients de la liste](images-fr/list_showing.png)

3. Si vous avez plus de patients que la limite actuelle, vous pouvez naviguer vers les autres pages en appuyant sur le numéro de page ou en utilisant les flèches droite ou gauche (en bas à droite). Les numéros de page ne s'affichent que s'il y a plus d'une page.

![Commandes de navigation entre les pages, avec les numéros de page et les flèches](images-fr/list_pagenumbers.png)

4. Vous pouvez également choisir un nombre différent de lignes à afficher par page dans les paramètres du tableau (l'icône en forme d'engrenage en haut à droite de la liste).

![Paramètres du tableau ouverts depuis l'icône en forme d'engrenage, affichant le choix du nombre de lignes par page](images-fr/rows-per-page-select.png)

### Filtrer les Patients

Vous pouvez filtrer la liste des patients à l'aide de la barre de recherche en haut de la page. Cela peut être utile si vous recherchez un patient précis. Par défaut, la barre de recherche contient les filtres : Prénom, Nom et Identifiant patient.

![Barre de recherche des patients avec les champs Prénom, Nom et Identifiant patient](images/patient_filter.png)

Par exemple, pour filtrer par genre, cliquez sur `Ajouter un filtre`, sélectionnez `Genre`, puis choisissez le genre selon lequel vous souhaitez filtrer.

### Exporter les Patients

La liste des patients peut être exportée vers un fichier séparé par des virgules (csv). Cliquez simplement sur le bouton `Exporter CSV` (à droite, en haut de la page) et le fichier sera téléchargé. La flèche à côté du bouton vous permet d'exporter plutôt vers Excel. La fonction d'exportation téléchargera tous les patients, pas seulement la page actuelle.

### Créer un nouveau patient

Cliquez sur le bouton `Nouveau patient` en haut à droite.

Une fenêtre `Nouveau patient` s'ouvre pour rechercher d'abord le patient, afin de ne pas créer de doublon. Saisissez au choix le `Prénom`, le `Nom`, la `Date de naissance` ou l'`Identifiant patient` : les patients de votre dépôt qui correspondent s'affichent au fur et à mesure de la saisie. Cliquer sur un patient correspondant vous amène à la page de détails du patient.

Si le patient n'est pas dans votre dépôt, cliquez sur `Nouveau patient` en haut de la fenêtre, ou sur `Cliquez ici pour ajouter une entrée` si aucun patient ne correspond. Le formulaire `Nouveau patient` s'ouvre avec les noms que vous avez recherchés déjà renseignés et un code patient déjà généré (cliquez sur `Générer` pour en obtenir un autre). Vous devez saisir le prénom et le nom du patient. Si vous ne souhaitez pas saisir le vrai nom du patient, vous pouvez utiliser un pseudonyme.

![Formulaire Nouveau patient avec les sections Identifiants, Détails du patient, Contact et Statut](images-fr/patient_creation_detail.png)

Pendant que vous remplissez le formulaire, le bas de la fenêtre indique s'il existe déjà des patients portant le même nom. Si c'est le cas, cliquez sur `Vérifier` pour les voir : vous pouvez choisir l'un d'eux à la place, ou cliquer sur `Revenir au formulaire` pour continuer avec le nouveau patient.

Cliquez sur le bouton `Sauvegarder` pour créer le patient.

### Rechercher un patient

Parfois, le dossier du patient que vous recherchez a déjà été créé sur un autre site. Lorsque rien ne correspond dans votre dépôt, la fenêtre de recherche `Nouveau patient` recherche aussi dans les autres dépôts et affiche les correspondances sous `Dans d'autres dépôts`. S'il y a aussi des correspondances dans votre dépôt, cliquez sur `Rechercher dans les autres dépôts` pour y chercher également.

Cliquez sur un patient sous `Dans d'autres dépôts` pour l'ajouter à votre dépôt. Open mSupply récupère les détails du patient (`Chargement du patient…` s'affiche pendant ce temps), puis ouvre le patient. Le patient est maintenant disponible pour la prescription, l'inscription à un programme et la création de rencontres. Vous pouvez mettre à jour les détails du patient et les synchroniser avec le dépôt qui a créé le dossier patient à l'origine.

### Modifier un patient

Pour modifier un patient, cliquez sur le nom du patient dans la liste des patients.

S'il y a plus de données dans votre vue Patient, c'est probablement parce que les Programmes Patient sont configurés. Vous pouvez en savoir plus dans la documentation [Programmes Patient](/docs/programs/patient-programs/).

## Assurance

Des polices d'assurance peuvent être ajoutées à un patient. Vous pouvez modifier les informations d'assurance et les utiliser pour les paiements.

<div class="tip">L'onglet Assurance n'est disponible que si vous avez configuré <a href="https://docs.msupply.org.nz/dispensing:patient_insurance#insurance_providers">les fournisseurs d'assurance dans mSupply</a></div>

### Liste des Assurances

Sélectionnez un patient et cliquez sur l'onglet `Assurance`. Ici, vous pouvez voir la liste des polices d'assurance disponibles pour un patient.

![Onglet Assurance affichant la liste des polices d'assurance d'un patient](images/insurance_list_view.png)

### Ajouter une assurance à un patient

1. Cliquez sur le bouton `Ajouter assurance` en haut à droite.

   ![Bouton Ajouter assurance en haut à droite de l'onglet Assurance](images/insurance_add_button.png)

2. Une nouvelle fenêtre apparaîtra pour saisir les détails de l'assurance du patient. Remplissez tous les champs du formulaire pour activer le bouton d'enregistrement.

   ![Fenêtre des détails de l'assurance vide, avec les champs du formulaire à remplir](images/insurance_empty_modal.png)

<div class="note">Les polices seront considérées comme expirées à partir du début du jour spécifié dans le champ <b>Date de validité</b></div>

3. Si vous oubliez de remplir une section du formulaire, le système vous alertera et les détails ne seront pas enregistrés.

   ![Alerte d'erreur affichée lorsque le formulaire d'assurance est envoyé avec des champs obligatoires manquants](images/insurance_failed_to_save.png)

### Modifier les informations d'assurance

1. Pour modifier une assurance existante, assurez-vous d'être sur l'onglet assurance d'un patient. Cliquez sur l'une des assurances disponibles.

   ![Clic sur une ligne de la liste des assurances du patient pour l'ouvrir et la modifier](images/insurance_row_select.png)

2. Une fenêtre familière apparaîtra, vous permettant de modifier les détails de l'assurance du patient.

   ![Fenêtre des détails de l'assurance pré-remplie avec les informations de la police existante](images/insurance_filled_modal.png)

3. Mettez à jour les informations d'assurance selon vos besoins.

4. Une fois les mises à jour terminées, cliquez sur le bouton `Sauvegarder`. Si la modification est réussie, un message de confirmation s'affichera et vos changements seront immédiatement pris en compte.
