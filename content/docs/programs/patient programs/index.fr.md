+++
title = "Programmes pour patients"
description = "Introduction aux programmes pour patients"
date = 2023-01-27
updated = 2023-01-27
draft = false
weight = 60
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Afficher et gérer les programmes des patients"
toc = true
top = false
+++

Vous pouvez gérer les patients par programmes dans Open mSupply. Cela implique certains paramètres spéciaux. Veuillez consulter [Patients](/docs/dispensary/patients) pour plus d’informations sur la façon d’afficher et de créer des patients.

Pour utiliser les programmes pour patients, assurez-vous que votre dépôt est réglé sur le mode `Dispensaire` (voir la documentation sur les [dépôts virtuels](https://docs.msupply.org.nz/other_stuff:virtual_stores#store_type) pour savoir comment procéder).

Vous devrez également activer la préférence de dépôt `Open mSupply: Uses program module`.
Cette préférence est compatible avec Open mSupply `v1.2.0+` et mSupply `v7-07-00-beta9+`.

![Préférence de dépôt](images/program_pref.png)

Vous devrez également activer les autorisations d’utilisateur indiquées ci-dessous sur le serveur central :

<div class="note">Voici un exemple des autorisations requises pour qu’un utilisateur puisse afficher et gérer les fonctionnalités spécifiques d’un programme. Les autorisations requises peuvent varier en fonction de vos configurations.</div>

![Autorisations d’utilisateur](images/program_user_permissions.png)

<div class="note">Le module Programmes pour patients est hautement personnalisable et peut avoir un aspect différent selon vos configurations. Veuillez contacter votre administrateur pour les personnalisations.</div>

### Liste des patients

Lorsque le module Programmes pour patients est activé, la liste des patients comporte une colonne `Inscriptions programme`, qui indique les programmes auxquels chaque patient est inscrit.

![Inscriptions aux programmes](images-fr/patient_enrolment_column.png)

#### Consulter un patient

La page de détails du patient comporte les onglets suivants :

1. **Détails** : cet onglet contient les informations du patient.

Les informations du patient peuvent avoir un aspect différent de la page de détails du patient standard. Cette vue est hautement personnalisable et peut être adaptée à des besoins spécifiques. Veuillez contacter votre administrateur si vous souhaitez personnaliser cette vue. Cliquez sur `Sauvegarder` en bas de la page pour enregistrer vos modifications, ou sur `Fermer` pour revenir à la liste des patients.

![Détails du patient](images-fr/patient_detail_view.png)

L’onglet `Journal` affiche l’historique des modifications apportées au dossier du patient. Chaque ligne indique la `Date`, l’`Heure`, l’`Utilisateur` et l’`Evénement`, et la colonne `Détails` affiche l’ancienne et la nouvelle valeur d’un champ modifié.

![Historique du patient](images-fr/patient_history.png)

2. **Programmes** : cet onglet contient les programmes auxquels le patient est inscrit.

Cliquer sur un programme ouvre l’inscription du patient à ce programme dans une fenêtre. Voir [Programme](/fr/docs/programs/patient-programs/#programme) pour plus d’informations.

Cet onglet des programmes affiche 5 colonnes :

| Colonne                          | Description                                                                         |
| :------------------------------- | :---------------------------------------------------------------------------------- |
| **Programme**                    | Le nom du programme                                                                 |
| **Numéro d'enregistrement**      | L’identifiant du patient dans le programme                                          |
| **Informations supplémentaires** | Affiche des informations propres au programme. Par ex. _LTFU_, perdu de vue (lost to follow up) |
| **Statut programme**             | Le statut du programme                                                              |
| **Date d'enregistrement**        | La date à laquelle le patient a été inscrit au programme                            |

![Programmes](images-fr/patient_program_tab.png)

3. **Consultations** : cet onglet contient les consultations du patient.

Cliquer sur une consultation vous mène aux détails de la consultation. Voir [Consultation](/fr/docs/programs/patient-programs/#consultation) pour plus d’informations.

Cet onglet des consultations affiche 5 colonnes :

| Colonne                          | Description                                                                                                                                    |
| :------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type**                         | Le type de consultation                                                                                                                        |
| **Programme**                    | Le programme auquel la consultation est associée                                                                                               |
| **Date**                         | La date et l’heure du rendez-vous de la consultation                                                                                           |
| **Statut**                       | Le statut de la consultation (voir [Consultation](#consultation))                                                                              |
| **Informations supplémentaires** | Affiche des informations supplémentaires sur la consultation. Par ex. _Encounter Scheduled_ signifie que le rendez-vous pour cette consultation a été fixé. |

![Consultations](images-fr/patient_encounter_tab.png)

4. **Recherche des contacts** : cet onglet contient les informations de recherche des contacts du patient.

<div class="note">La recherche des contacts n’est pas encore disponible dans la nouvelle interface web d’Open mSupply : cet onglet n’y est donc pas affiché. Voir <a href="#recherche-des-contacts">Recherche des contacts</a> ci-dessous.</div>

Cliquer sur un contact vous mène aux détails du contact. Voir [Recherche des contacts](/fr/docs/programs/patient-programs/#recherche-des-contacts) pour plus d’informations.

Cet onglet de recherche des contacts affiche 7 colonnes :

| Colonne              | Description                                       |
| :------------------- | :------------------------------------------------ |
| **Programme**        | Le nom du programme auquel ce contact est associé |
| **Date de création** | La date de création du contact                    |
| **Prénom**           | Le prénom du contact                              |
| **Nom**              | Le nom de famille du contact                      |
| **Genre**            | Le genre du contact                               |
| **Relation**         | La relation du contact avec le patient            |
| **Âge**              | L’âge du contact                                  |

![Recherche des contacts](images/patient_contact_tracing_tab.png)

5. **Vaccinations** : cet onglet contient la liste des programmes de vaccination auxquels le patient est inscrit.

Cliquer sur un programme de vaccination vous mène à la carte de vaccination du patient pour ce programme. Voir [Cartes de vaccination](/fr/docs/programs/patient-programs/#cartes-de-vaccination) pour plus d’informations.

Cet onglet des vaccinations affiche 4 colonnes :

| Colonne                     | Description                                              |
| :-------------------------- | :------------------------------------------------------- |
| **Programme**               | Le nom du programme                                      |
| **Numéro d'enregistrement** | L’identifiant du patient dans le programme               |
| **Statut programme**        | Le statut du programme                                   |
| **Date d'enregistrement**   | La date à laquelle le patient a été inscrit au programme |

![Onglet Vaccinations](images-fr/patient_vaccinations_tab.png)

La page de détails du patient comporte aussi un onglet `Champs personnalisés`, l’onglet `Journal` décrit ci-dessus et, lorsque des assureurs sont configurés, un onglet `Assurance`. Voir [Patients](/docs/dispensary/patients) pour plus d’informations.

### Programme

Les patients peuvent être inscrits à un programme pertinent pour leur état de santé. Un patient peut être inscrit à plusieurs programmes.

#### Inscrire un patient à un programme

Pour inscrire un patient à un programme, cliquez sur le bouton `Ajouter un programme` dans le coin supérieur droit de l’écran. Si le bouton affiche une autre action, cliquez sur la flèche vers le bas à côté du bouton et sélectionnez `Ajouter un programme`. L’action principale du bouton dépend de l’onglet sur lequel vous vous trouvez : par exemple, sur l’onglet `Consultations`, c’est `Ajouter une consultation`.

![Ajouter un programme](images-fr/add_program_button.png)

Une fenêtre `Inscrire à un programme` s’ouvre. Sélectionnez le programme auquel vous souhaitez inscrire le patient, puis cliquez sur `Inscrire`. Les programmes auxquels le patient est déjà inscrit sont grisés et marqués `Inscrit`. Si vous ouvrez la fenêtre depuis l’onglet `Vaccinations`, seuls les programmes de vaccination sont proposés.

![Sélectionner un programme](images-fr/select_program_enrolment.png)

Une autre fenêtre s’ouvre ensuite, portant le nom du programme, pour que vous puissiez saisir les informations propres au programme. Cliquez sur `Sauvegarder` pour inscrire le patient, ou sur `Annuler` pour fermer la fenêtre sans l’inscrire.

<div class="imagetitle">
Dans cet exemple, nous inscrivons le patient au programme de soins VIH. Les champs dépendent du formulaire d’inscription du programme.
</div>

![Inscription au programme](images-fr/hiv_enrolment_form.png)

### Consultation

Une consultation est une visite enregistrée du patient et de son traitement dans le cadre d’un programme spécifique.

#### Afficher la liste des consultations

Allez dans `Dispensaire` > `Consultations` pour afficher la liste des consultations.

![Navigation vers les consultations](images-fr/dispensary_gotoencounters.png)

La liste des consultations est divisée en 6 colonnes :

| Colonne                          | Description                                                                                                                                    |
| :------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type**                         | Le type de consultation                                                                                                                        |
| **Programme**                    | Le programme auquel la consultation est associée                                                                                               |
| **Date**                         | La date et l’heure du rendez-vous de la consultation                                                                                           |
| **Patient**                      | Le patient auquel la consultation est associée                                                                                                 |
| **Statut**                       | Le statut de la consultation                                                                                                                   |
| **Informations supplémentaires** | Affiche des informations supplémentaires sur la consultation. Par ex. _Encounter Scheduled_ signifie que le rendez-vous pour cette consultation a été fixé. |

Cliquez sur `Ajouter un filtre` pour filtrer la liste par `Nom` du patient, `Programme`, `Date de début` ou `Statut`. Cliquer sur une consultation vous mène aux détails de la consultation.

![Liste des consultations](images-fr/encounter_list.png)

#### Ajouter une consultation

Pour ajouter une consultation pour le patient, cliquez sur le bouton `Ajouter une consultation` dans le coin supérieur droit de l’écran. Si le bouton affiche une autre action, cliquez sur la flèche vers le bas à côté du bouton et sélectionnez `Ajouter une consultation`. `Ajouter une consultation` n’est disponible qu’une fois le patient inscrit à un programme.

![Ajouter une consultation](images-fr/add_encounter_button.png)

Une fenêtre `Nouvelle rencontre` s’ouvre pour que vous puissiez sélectionner la `Rencontre` (ce choix varie selon les programmes auxquels le patient est inscrit), la `Date de la consultation`, le `Clinicien` et ajouter des `Notes` pour cette consultation. La date de la consultation est par défaut l’instant présent. Cliquez sur `Créer` pour créer la consultation.

<div class="imagetitle">Dans l’exemple ci-dessous, nous créons une consultation de suivi VIH</div>

![Nouvelle consultation](images-fr/add_encounter.png)

Si la date de la consultation est l’instant présent ou dans le passé, vous êtes redirigé vers la page de la consultation. Si la consultation est prévue plus tard, elle est planifiée et vous restez sur l’onglet `Consultations` de la vue détaillée du patient, où la nouvelle consultation apparaît dans la liste.

Chaque document de consultation a une apparence différente, mais il existe des éléments communs :

- Le haut de chaque consultation contient les détails communs de la consultation : le `Patient`, le `Programme`, la `Date de la consultation` et le `Clinicien`. Vous pouvez modifier ici la date de la consultation et le clinicien. Le bouton `Dossier Médical` ouvre l’inscription du patient au programme de la consultation.

Le statut de la consultation est affiché à la fin du titre de la page. Cliquez sur le statut pour le modifier. Une consultation peut avoir trois statuts :

- **Prévue** : la consultation a été planifiée mais n’a pas encore eu lieu. Une consultation prévue dont le jour est passé s’affiche comme **Manquée**.
- **Réalisée** : la consultation a eu lieu.
- **Annulée** : la consultation a été annulée.

![En-tête de la consultation](images-fr/encounter_header.png)

- Le panneau latéral (ouvert en cliquant sur `Plus` dans le coin supérieur droit) contient des informations supplémentaires : la section `Informations supplémentaires` indique qui a saisi la consultation (`Entré par`) et quand (`Entré(e) le`), et la section `Rencontres précédentes` liste les consultations antérieures du patient de ce type, avec leur statut. Pour supprimer la consultation, cliquez sur `Supprimer` dans la section `Actions` en bas du panneau.

![Panneau latéral de la consultation](images-fr/encounter_side_panel.png)

- Le pied de page en bas de la page contient les boutons d’enregistrement. Pour une consultation prévue ou manquée, cliquez sur `Sauvegarder la consultation comme réalisée` pour enregistrer la consultation et la marquer comme réalisée. Une fenêtre `Planifier la prochaine visite` s’ouvre alors, préremplie avec le même type de consultation et une date suggérée : cliquez sur `Enregistrer` pour créer la consultation suivante, ou sur `Pas maintenant` pour passer cette étape. Dès que vous avez modifié quelque chose, un bouton `Enregistrer la progression` apparaît aussi : il enregistre la consultation sans modifier son statut. Pour une consultation réalisée ou annulée, cliquez sur `Sauvegarder`. Cliquez sur `Fermer` pour quitter la consultation.

<div class="imagetitle">Dans cet exemple, nous affichons une consultation de suivi VIH</div>

![Détails de la consultation](images-fr/encounter_detail_view.png)

<div class="note">
  Les consultations des programmes de vaccination affichent aussi la carte de vaccination du patient pour ce programme, sous le formulaire de consultation. Voir <a href='#consultations-de-vaccination'>Consultations de vaccination</a> pour plus d’informations.
</div>

### Recherche des contacts

<div class="note">
  La recherche des contacts n’est pas encore disponible dans la nouvelle interface web d’Open mSupply : il n’y a ni onglet <code>Recherche des contacts</code>, ni option <code>Ajouter un contact</code>, ni écran de contact. En attendant, vous pouvez utiliser la recherche des contacts dans l’ancienne interface, en cliquant sur <code>Utiliser l'ancienne interface</code> sur la page de connexion. Les étapes et captures d’écran de cette section montrent l’ancienne interface.
</div>

La recherche des contacts est le processus d’identification des personnes qui ont pu être exposées à une maladie par l’intermédiaire du patient. Le contact peut ensuite être contacté, enregistré et inscrit à un programme correspondant si nécessaire.

#### Ajouter un contact

Pour ajouter un contact pour un patient, cliquez sur le bouton `Ajouter un contact` dans le coin supérieur droit de l’écran. Cliquez sur la flèche vers le bas à côté du bouton et sélectionnez `Ajouter un contact` si le bouton n’affiche pas `Ajouter un contact`.

![Ajouter un contact](images/add_contact_button.png)

Une fenêtre s’ouvre, vous invitant à sélectionner le type de contact que vous voulez ajouter. À l’heure actuelle, seul le dépistage VIH des partenaires (HIV Partner Testing) est disponible. Cliquez sur `OK` pour continuer.

![Type de contact](images/contact_tracing_modal.png)

#### Modifier un contact

Vous pouvez ici modifier les différentes sections relatives à un contact.

![Modifier un contact](images/contact_trace.png)

#### Associer un contact à un patient

Une fois qu’un contact a été ajouté à mSupply, il peut être associé au patient qui est entré en contact avec lui. Pour cela, cliquez sur le bouton `Associer au patient` en haut à droite de l’écran.

![Associer au patient](images/link_to_patient_button.png)

Une fenêtre de recherche s’ouvre, dans laquelle vous pouvez rechercher le patient souhaité par son prénom, son nom ou son identifiant patient. Une fois le patient trouvé, cliquez sur le patient pour l’associer au contact.

![Rechercher le patient](images/link_to_patient.png)

Si un patient est déjà associé au contact, mais que vous voulez changer de patient parce que vous avez associé le mauvais patient, cliquez sur le bouton `Dissocier le patient` en haut à droite de l’écran.

![Dissocier le patient](images/unlink_patient.png)

### Cartes de vaccination

Si le patient est inscrit à un programme de vaccination, vous pouvez suivre sa progression dans le programme en affichant sa carte de vaccination.

Depuis l’onglet `Vaccinations` de la vue détaillée du patient, sélectionnez le programme de vaccination dont vous voulez afficher la carte de vaccination.

![Onglet Vaccinations](images-fr/patient_vaccinations_tab.png)

Vous êtes redirigé vers la carte de vaccination du patient pour ce programme. Le haut de la carte indique l’`Âge` du patient, sa `Date de naissance` et le nombre de `Doses administrées` (par exemple, _2 sur 6_). Si des doses sont en retard, ou peuvent être administrées aujourd’hui, un message en indique le nombre.

![Carte de vaccination](images-fr/vax_card_view.png)

La carte de vaccination comprend les colonnes suivantes :

| Colonne                                       | Description                                                                                                                               |
| :-------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **Âge**                                       | L’âge minimum que le patient doit avoir pour recevoir la dose, en semaines ou en mois, ou le libellé d’âge propre à la dose s’il en a un |
| **Dose**                                      | Le nom de la dose                                                                                                                         |
| **Statut**                                    | Le statut de la vaccination (voir ci-dessous)                                                                                             |
| **Date suggérée**                             | La date recommandée la plus proche pour administrer la dose (selon l’âge du patient et l’intervalle minimum depuis sa dernière dose)     |
| **Date donnée**                               | La date de la vaccination enregistrée                                                                                                     |
| **Lot**                                       | Le lot de l’article de vaccin administré au patient                                                                                       |
| **Facilité**                                  | L’établissement où la vaccination a été administrée                                                                                       |
| **Raison de la non administration du vaccin** | La raison pour laquelle la vaccination n’a pas été administrée, pour une dose enregistrée comme `Non administré(e)`                       |

**Statuts de vaccination :**

- **Donné** : le patient a reçu la vaccination
- **Non administré(e)** : le patient n’a pas reçu la vaccination (par ex. refus, aucun stock disponible)
- **À administrer** : le patient peut recevoir cette dose. Si une dose antérieure du schéma doit d’abord être enregistrée, le statut affiche aussi `Après` suivi de cette dose, par exemple _Après DPT 2_
- **En retard** : le patient a dépassé l’âge maximum recommandé pour cette dose. Le statut affiche aussi `Au-delà de l'âge requis`, et la dose peut encore être administrée en rattrapage

Une dose qui n’est pas encore due affiche `Pas encore dû` (si la date de naissance du patient est enregistrée).

La carte de vaccination de la vue patient est en lecture seule : ses lignes ne s’ouvrent pas. Pour afficher les détails d’une vaccination précise, ouvrez une consultation du programme de vaccination et cliquez sur la ligne de cette dose dans la carte qui s’y trouve (voir [Consultations de vaccination](#consultations-de-vaccination)). Une nouvelle fenêtre s’ouvre alors avec toutes les informations de la vaccination.

![Détails d’une vaccination](images-fr/vaccination_edit.png)

Notez que seule la dose enregistrée le plus récemment d’un schéma de vaccination peut être modifiée. Une dose enregistrée antérieurement, comme celle ci-dessus, s’ouvre en lecture seule, avec uniquement un bouton `Annuler`. Voir [Modifier des enregistrements de vaccination](#modifier-des-enregistrements-de-vaccination) pour plus d’informations.

#### Consultations de vaccination

Les consultations des programmes de vaccination affichent la même carte de vaccination que dans la vue patient ci-dessus, sous le formulaire de consultation. Cependant, de nouvelles doses peuvent aussi être administrées depuis la carte de la consultation.

![Carte de vaccination dans une consultation](images-fr/encounter_vax_card.png)

#### Ajouter des enregistrements de vaccination

<div class='warning'>
  Les enregistrements de vaccination des patients provenant d’autres établissements peuvent ne pas être à jour. Assurez-vous d’avoir effectué une synchronisation récente, et vérifiez toujours d’abord la carte de vaccination papier du patient. En cas de doute, nous vous recommandons d’appeler l’autre établissement pour valider les doses administrées.
</div>

Pour ajouter un nouvel enregistrement de vaccination, cliquez sur la ligne de la carte de vaccination de la consultation qui correspond à la dose que vous voulez administrer. Une dose peut être ouverte s’il s’agit de la première dose de son schéma de vaccination, ou si la dose précédente de ce schéma a été enregistrée (comme `Donné` ou `Non administré(e)`). Les lignes des doses suivantes ne peuvent pas être ouvertes.

Si le schéma de vaccination permet de sauter des doses, vous pouvez aussi ouvrir une dose ultérieure. Dans ce cas, `Vaccin non-administré` n’est pas proposé, et lorsque vous choisissez `Vaccin administré`, un avertissement vous indique que les doses précédentes seront marquées comme `Non administré(e)`.

Cliquer sur la ligne de la dose ouvre une nouvelle fenêtre dans laquelle vous pouvez saisir les détails de la vaccination. Le titre de la fenêtre indique le schéma de vaccination et la dose (par exemple, _DPT_ et _DPT 3_), et la ligne en dessous indique quand la dose est due. Pour une nouvelle dose, la fenêtre vous rappelle aussi que les enregistrements de vaccination provenant d’autres dépôts peuvent ne pas être à jour.

![Fenêtre de vaccination](images-fr/encounter_new_vaccination.png)

Passons en revue chaque section.

- `Vaccin administré`/`Vaccin non-administré` : selon que vous sélectionnez `Vaccin administré` ou `Vaccin non-administré`, d’autres champs apparaissent.

- `Date` : par défaut la date du jour, mais elle peut être modifiée pour ajouter des enregistrements de vaccination historiques si nécessaire. Une dose ne peut pas être enregistrée dans le futur.

- `Facilité` : prérempli avec l’établissement connecté. Il peut être modifié si la vaccination a été administrée dans un autre établissement. Pour saisir un établissement qui ne figure pas dans la liste, sélectionnez `Autre` et tapez le nom de l’établissement dans le champ `Entrer le nom du site`.

![Fenêtre de vaccination – autre établissement](images-fr/vaccination_other_facility.png)

- `Clinicien` : disponible uniquement si des cliniciens sont configurés pour votre dépôt. Il est prérempli avec le clinicien de la consultation, s’il a été sélectionné, et peut être modifié si la vaccination a été administrée par un autre clinicien. Ce champ n’est pas disponible pour les vaccinations enregistrées dans un autre établissement.

- `Article de vaccin` et lot : si vous sélectionnez `Vaccin administré`, vous pouvez sélectionner l’`Article de vaccin` et le lot du vaccin administré. Si le schéma de vaccination ne comporte qu’un seul article, celui-ci est prérempli. Les lots de l’article sont listés avec leur `Lot`, leur `Date d'expiration` et le nombre de doses disponibles (`Doses (total)`) : cliquez sur un lot pour le sélectionner. Un lot n’est présélectionné que s’il est le seul lot en stock.

![Vaccination – sélection du lot](images-fr/vaccination_given_batch_select.png)

Notez que si vous avez sélectionné un autre établissement, vous ne pourrez pas sélectionner de lot. Aucune transaction de stock ne sera enregistrée.

![Vaccination – administrée dans un autre établissement](images-fr/vaccination_given_other_facility.png)
Si vous avez sélectionné une `Date` dans le passé, un interrupteur `Retirer une dose du stock pour cette vaccination passée` apparaît.

![Fenêtre de vaccination – vaccination passée](images-fr/past_vaccination_switch.png)

L’interrupteur est activé par défaut. Laissez-le activé si vous voulez enregistrer une transaction de stock pour cette vaccination (voir plus bas), et sélectionnez le lot dans la liste sous l’article. Désactivez-le si vous ne voulez pas enregistrer de transaction de stock : la liste des lots est alors masquée.

![Fenêtre de vaccination – vaccination passée avec transaction](images-fr/past_vaccination_switch_on.png)

- `Raison` : si vous sélectionnez plutôt `Vaccin non-administré`, vous pouvez sélectionner la raison pour laquelle le vaccin n’a pas été administré (`Refusé`, `En rupture` ou `Aucune raison`).

![Fenêtre de vaccination – raison de la non-administration](images-fr/vaccination_not_given_reason.png)

- `Commentaire` : un champ de commentaire facultatif est aussi disponible pour toute observation ou note sur la vaccination.

Lorsque vous êtes satisfait de vos modifications, cliquez sur le bouton `Enregistrer` pour enregistrer la vaccination. Si vous voulez abandonner vos modifications, cliquez sur le bouton `Annuler`. Avant l’enregistrement, il peut vous être demandé de confirmer, par exemple si la date est antérieure à la date suggérée pour la dose, ou si aucun lot n’est sélectionné (auquel cas aucune transaction de stock n’est créée).

![Fenêtre de vaccination – enregistrement](images-fr/save_vaccination.png)

Si un article de vaccin et un lot ont été sélectionnés, le système crée et finalise automatiquement une [prescription](/docs/dispensary/dispensing). Une prescription est créée pour chaque enregistrement de vaccination afin de suivre l’utilisation du stock.

Notez que la prescription est toujours créée à la date du jour, quelle que soit la date que vous avez sélectionnée pour la vaccination.

Vous pouvez afficher la prescription créée en cliquant de nouveau sur la ligne de la dose dans la carte de vaccination de la consultation. Si une prescription a été créée, un lien `Afficher l'ordonnance` apparaît dans l’encadré d’information en haut de la fenêtre.

![Fenêtre de vaccination – afficher la prescription](images-fr/vaccination_view_prescription.png)

#### Modifier des enregistrements de vaccination

Les enregistrements de vaccination doivent être saisis au moment de la vaccination : il ne devrait donc pas être nécessaire de les modifier. Cependant, vous pourriez avoir besoin de modifier une vaccination si :

- Vous devez corriger une erreur
- Une vaccination a d’abord été enregistrée comme `Non administré(e)` (par ex. en rupture de stock) mais est maintenant administrée

Pour cela, cliquez sur la ligne de la carte de vaccination de la consultation qui correspond à la dose que vous voulez modifier, pour ouvrir la fenêtre de modification. Seule la dose enregistrée le plus récemment d’un schéma de vaccination peut être modifiée : les doses enregistrées antérieurement s’ouvrent en lecture seule.

![Fenêtre de vaccination – modification](images-fr/edit_vaccination.png)

Tous les champs sont modifiables. Le bouton `Sauvegarder` apparaît dès que vous avez modifié quelque chose. Quelques points à noter :

- Modifier la date ne modifie pas la date de la prescription
- Si vous passez de `Donné` à `Non administré(e)`, et qu’une prescription avait été créée à partir de la vaccination, un interrupteur `Inverser la transaction de stock existante` apparaît. Il est désactivé par défaut.
  - Si vous l’activez, un [retour client](/docs/distribution/customer-returns) est créé pour l’article de vaccin administré précédemment (notez que la prescription continue d’exister : les prescriptions finalisées ne peuvent pas être supprimées)

![Fenêtre de vaccination – inverser la transaction](images-fr/vaccination_revert_transaction.png)

- Si vous modifiez le lot, et qu’une prescription avait été créée à partir de la vaccination, un interrupteur `Mettre à jour les transactions de stock` apparaît. Il est désactivé par défaut. Si vous l’activez :
  - Un [retour client](/docs/distribution/customer-returns) est créé pour l’article de vaccin administré précédemment
  - Une [prescription](/docs/dispensary/dispensing) est créée pour le nouvel article de vaccin ou le nouveau lot
  - Notez que la prescription précédente continue d’exister : les prescriptions finalisées ne peuvent pas être supprimées

![Fenêtre de vaccination – mettre à jour les transactions](images-fr/vaccination_update_transactions.png)

Notez que les vaccinations marquées comme `Donné` dans un autre dépôt ne sont pas modifiables pour vous, à l’exception du champ `Commentaire`. Le bouton `Sauvegarder` apparaît dès que vous modifiez le commentaire, et il n’y a pas de lien `Afficher l'ordonnance` :

![Vaccination – administrée dans un autre établissement synchronisé](images-fr/vaccination_given_other_sync_facility.png)
