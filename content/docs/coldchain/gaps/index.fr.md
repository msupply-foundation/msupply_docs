+++
title = "GAPS"
description = "Système de planification de l'analyse des écarts"
date = 2023-11-08T15:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 15
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

## Système de planification de l'analyse des écarts (GAPS)

Le système de planification de l'analyse des écarts (GAPS, pour *Gap Analysis Planning System*) est un outil conçu pour aider les équipes du PEV à déterminer si leur parc d'équipements de la chaîne du froid (ECF) est suffisant pour répondre à la demande prévue.

Le module GAPS permet aux équipes du PEV de :

- [Évaluer la capacité des ECF du pays](#evaluer-la-capacite-des-ecf)
- [Prévoir la demande de capacité des ECF pour les 5 prochaines années](#prevoir-la-demande-de-capacite-des-ecf)
- [Comparer la capacité actuelle des ECF à la demande prévue](#comparer-la-capacite-des-ecf-a-la-demande-prevue)
- [Identifier les établissements qui nécessiteront une intervention en raison de l'augmentation de la demande](#identifier-les-etablissements-necessitant-une-intervention)

## Évaluer la capacité des ECF

La capacité des ECF du pays peut être évaluée en :

1. [Enregistrant tous les ECF](#1-enregistrer-les-ecf) de tous les établissements dans le module CCEI.
2. [Obtenant des mises à jour récentes du statut opérationnel](#2-mettre-a-jour-le-statut-operationnel-des-ecf) de chaque ECF
3. [Examinant les données agrégées](#3-examiner-les-donnees-agregees-des-ecf)

### 1. Enregistrer les ECF

Les ECF de chaque établissement du pays peuvent être enregistrés en suivant la documentation du [module CCEI](/docs/coldchain/equipment/).

Chaque ECF enregistré fournit des données sur sa capacité de stockage à froid en volume :

![Détail d'un équipement de la chaîne du froid indiquant la capacité de stockage à +5 °C, -20 °C et -70 °C en litres](images-fr/cce_storage_capacity.png)

L'agrégation de ces volumes de stockage à froid de tous les ECF de tous les établissements donne donc la `capacité installée des ECF` du pays (voir [Capacité installée des ECF](#capacite-installee-des-ecf)).

### 2. Mettre à jour le statut opérationnel des ECF

La `capacité opérationnelle des ECF` est le pourcentage de la `capacité installée des ECF` qui fonctionne actuellement comme prévu.

Pour déterminer avec précision la `capacité opérationnelle des ECF`, il est nécessaire d'obtenir des données récentes sur le statut opérationnel de chaque ECF du pays.

![Liste des équipements avec le filtre Statut opérationnel proposant des options telles que Fonctionnel, Fonctionnel mais nécessite réparation et En panne](images-fr/cce_functional_status.png)
Ces données peuvent être obtenues de deux façons :

1. Manuellement : l'utilisateur de chaque établissement soumet un [rapport de statut opérationnel](/fr/docs/coldchain/equipment/equipment/#mettre-a-jour-le-statut) pour chacun de ses ECF
2. Automatiquement : chaque ECF communique directement son propre statut opérationnel (\*_fonctionnalité future_)

Depuis la version 2.7, seule l'option manuelle est disponible.

Par conséquent, pour obtenir une `capacité opérationnelle des ECF` précise, il est **essentiel de mettre en place une procédure opérationnelle standard (POS) solide** pour que les établissements signalent régulièrement le statut opérationnel de leurs ECF en soumettant un [rapport de statut opérationnel](/fr/docs/coldchain/equipment/equipment/#mettre-a-jour-le-statut) (par exemple, chaque semaine)

### 3. Examiner les données agrégées des ECF

#### Capacité installée des ECF

La `capacité installée des ECF` est l'agrégation des données recueillies à l'étape [1. Enregistrer les ECF](#1-enregistrer-les-ecf) et peut être consultée dans le [tableau de bord mSupply](/dashboard/presentation).

Le tableau de bord peut être filtré selon des critères tels que le niveau d'approvisionnement (Primaire, Infranational, Distribution la plus basse, etc.) ou la plage de température (+5 °C, -20 °C, -70 °C)

![Vue d'ensemble de la capacité des ECF avec la colonne Capacité installée mise en évidence, par niveau d'approvisionnement](images/cce_installed_volume_capacity.png)

#### Capacité opérationnelle des ECF

La `capacité opérationnelle des ECF` est l'agrégation des données recueillies à l'étape [2. Mettre à jour le statut opérationnel des ECF](#2-mettre-a-jour-le-statut-operationnel-des-ecf) et peut être consultée dans le [tableau de bord mSupply](/dashboard/presentation).

Le tableau de bord peut être filtré selon des critères tels que le niveau d'approvisionnement (Primaire, Infranational, Distribution la plus basse, etc.) ou la plage de température (+5 °C, -20 °C, -70 °C)

![Vue d'ensemble de la capacité des ECF indiquant la capacité opérationnelle en litres et en pourcentage par niveau d'approvisionnement et plage de température](images/cce_functioning_capacity.png)

## Prévoir la demande de capacité des ECF

La demande prévue de capacité des ECF du pays peut être déterminée en :

1. [Enregistrant les volumes de conditionnement de chaque type de vaccin](#1-enregistrer-les-volumes-de-conditionnement-des-vaccins)
2. [Saisissant les données de population de chaque établissement](#2-saisir-les-donnees-de-population-des-etablissements)
3. [Définissant le programme national de vaccination](#3-definir-le-programme-national-de-vaccination)
4. [Examinant la prévision calculée](#4-examiner-la-demande-prevue)

### 1. Enregistrer les volumes de conditionnement des vaccins

Pour calculer la capacité d'ECF nécessaire au stockage des vaccins, il faut savoir combien d'espace chaque dose occupe dans les ECF.

Le volume nécessaire pour stocker chaque type de vaccin peut être enregistré dans le [catalogue des articles](/docs/catalogue/items/#general).

Les volumes des conditionnements primaire, secondaire et tertiaire peuvent être enregistrés, de sorte que le niveau de conditionnement approprié à chaque établissement soit utilisé pour calculer ses besoins en volume de stockage.

![Détail d'une variante d'article pour le vaccin DTC indiquant les niveaux de conditionnement avec le volume par unité en litres](images-fr/item_variant_volume.png)

De plus, le catalogue des articles indique quels diluants sont groupés avec les vaccins, et ces données servent également à calculer le volume total de stockage nécessaire pour les vaccins.

![Détail d'une variante d'article pour le vaccin rougeole-rubéole indiquant les niveaux de conditionnement et le diluant avec lequel il est groupé](images-fr/item_variant_bundled_item.png)

<div class="note">Open mSupply intègre par défaut la <a target="_blank" href=https://extranet.who.int/prequal/vaccines/prequalified-vaccines>liste des vaccins préqualifiés PQS de l'OMS</a>, avec leurs volumes de conditionnement et leurs ratios de groupement avec les diluants. </div>

### 2. Saisir les données de population des établissements

Pour calculer combien de doses de vaccins seront nécessaires au cours d'une année donnée, il faut savoir combien de personnes sont desservies par chaque établissement et quel pourcentage de ces personnes devra être vacciné cette année-là.

Pour cela, il faut :

- [Un instantané de la population actuelle](#instantane-de-la-population)
- [La définition d'indicateurs démographiques](#indicateurs-demographiques)
- [Une estimation du taux de croissance démographique](#taux-de-croissance-demographique)

#### Instantané de la population

Chaque établissement peut soumettre un instantané de ses propres données de `Population desservie` dans la section [Propriétés du dépôt](/fr/docs/manage/facilities/#modifier-les-proprietes-de-votre-depot).

Ces données de population sont ensuite agrégées au niveau central pour constituer un instantané de la population nationale.

![Propriétés du dépôt Hillside Health Centre avec le champ Population desservie mis en évidence](images-fr/store_population_served.png)

<div class="note">Pour que les calculs de demande restent pertinents, les données de <span style="font-family: monospace;color: #e05434; background-color: #fafafa;">Population desservie</span> doivent être renouvelées périodiquement, par exemple chaque année.
<br>
<br>
Cela nécessite la mise en place d'une POS solide pour que les établissements tiennent leurs données de population à jour. </div>

#### Indicateurs démographiques

Les `indicateurs démographiques` servent à déterminer quel pourcentage de l'instantané de population devra être vacciné. Par exemple, quel pourcentage de l'instantané de population correspond aux nouveau-nés.

Les `indicateurs démographiques` sont définis au niveau central dans la section [Données démographiques](/fr/docs/manage/demographics/#ajouter-un-nouvel-indicateur).

![Page Données démographiques avec le pourcentage de chaque indicateur démographique mis en évidence](images-fr/demographics_population_indicators.png)

#### Taux de croissance démographique

Pour établir des prévisions au-delà de l'année en cours, il est nécessaire d'estimer la croissance démographique annuelle.

La `croissance démographique` peut être indiquée pour les 5 prochaines années dans la section [Données démographiques](/fr/docs/manage/demographics/#pourcentage-de-croissance-annuelle). Le taux de croissance de chaque année se saisit dans l'en-tête de sa colonne (`Année 1` à `Année 5`), et la population prévue pour cette année s'affiche en dessous.

![Page Données démographiques avec les taux de croissance mis en évidence dans les en-têtes des colonnes Année 1 à Année 5, et la population prévue pour chaque année](images-fr/demographics_population_growth.png)

### 3. Définir le programme national de vaccination

Pour calculer avec précision la demande prévue, il est nécessaire de définir le programme national de vaccination que la population est censée suivre.

Pour cela, il faut :

- [Définir quels calendriers de vaccination font partie du programme national de vaccination](#definir-les-calendriers-de-vaccination)
- [Définir les détails de chaque calendrier de vaccination](#definir-les-variables-des-calendriers-de-vaccination)

#### Définir les calendriers de vaccination

Les différents calendriers de vaccination qui font partie du programme national de vaccination sont définis au niveau central dans la section [Programmes > Vaccinations](/docs/programs/immunisations/#vaccine-courses).

![Programme de vaccination affichant la liste des calendriers de vaccination avec leur cible démographique et leur nombre de doses](images-fr/program_vaccine_courses.png)

#### Définir les variables des calendriers de vaccination

Les variables de chaque calendrier de vaccination doivent être définies pour obtenir une prévision de la demande précise.

Les variables à définir comprennent :

- La [cible démographique](#indicateurs-demographiques)
- Le taux de couverture
- Le taux de déperdition
- Le nombre de doses nécessaires pour compléter le calendrier de vaccination

Ces variables se définissent dans l'onglet `Détails du schéma` de la fenêtre du calendrier de vaccination, et la case `Inclure dans les calculs des besoins (GAPS)` doit être cochée pour que le calendrier soit pris en compte dans la prévision. Les taux de couverture et de déperdition peuvent aussi être définis pour chaque dépôt dans l'onglet `Taux par dépôt`.

![Fenêtre de modification d'un calendrier de vaccination, sur l'onglet Détails du schéma, affichant la cible démographique, le taux de couverture, le taux de déperdition et le schéma des doses](images-fr/program_vaccine_courses_detail.png)

### 4. Examiner la demande prévue

La `demande prévue d'ECF` totale de chaque niveau d'approvisionnement (par exemple Primaire, Infranational, Distribution la plus basse et Points de prestation de services) est déterminée en calculant la demande prévue de chaque calendrier de vaccination, puis en additionnant les résultats.

La demande prévue de chaque calendrier de vaccination est calculée en appliquant un algorithme aux données recueillies dans les sections précédentes.

L'algorithme appliqué est : `Population cible` x `Nombre de doses` x `Taux de couverture` x `Facteur de perte`

Plus de détails sur la façon dont chacun des composants de l'algorithme est obtenu sont disponibles sur notre dépôt GitHub <a href="https://github.com/msupply-foundation/open-msupply-forecasting-plugins?tab=readme-ov-file#forecasting-calculation" target="_blank">ici</a>.

Les valeurs obtenues (en litres) peuvent être consultées dans le [tableau de bord mSupply](/dashboard/presentation).

![Tableau de prévision de capacité affichant la demande attendue et l'excédent par niveau d'approvisionnement pour 2024-2028](images/forecast_expected_demand_sl.png)

## Comparer la capacité des ECF à la demande prévue

La [capacité installée des ECF](#capacite-installee-des-ecf) et la [demande prévue d'ECF](#4-examiner-la-demande-prevue) peuvent être examinées dans le [tableau de bord mSupply](/dashboard/presentation).

L'`excédent / déficit d'ECF` (en litres) est affiché pour chaque niveau d'approvisionnement pour l'année en cours.
De plus, une prévision est fournie pour les 5 prochaines années afin de tenir compte de la croissance démographique.

- Les niveaux d'approvisionnement avec un `excédent d'ECF` suffisant sont affichés en vert.
- Les niveaux d'approvisionnement avec un `excédent d'ECF` faible sont affichés en jaune
- Les niveaux d'approvisionnement avec un `excédent d'ECF` d'un niveau critique sont affichés en rouge

La prévision sur 5 ans permet d'identifier des tendances qui aident à déterminer si une intervention sera nécessaire dans un avenir proche.

![Tableau de prévision de capacité avec l'excédent mis en évidence par niveau d'approvisionnement](images/forecast_surplus_sl.png)

## Identifier les établissements nécessitant une intervention

En plus de la comparaison agrégée par niveau d'approvisionnement, il est possible d'effectuer une comparaison au niveau de chaque établissement.

Cela permet d'identifier les établissements qui nécessitent une attention particulière.

![Tableau de prévision de capacité affichant la demande et l'excédent par établissement pour 2024-2028](images/forecast_facilities.png)

L'`excédent / déficit d'ECF` (en litres) est affiché pour chaque établissement pour l'année en cours.
De plus, une prévision est fournie pour les 5 prochaines années afin de tenir compte de la croissance démographique.

- Les établissements avec un `excédent d'ECF` suffisant sont affichés en vert.
- Les établissements avec un `excédent d'ECF` faible sont affichés en jaune
- Les établissements avec un `excédent d'ECF` d'un niveau critique sont affichés en rouge

La prévision sur 5 ans permet d'identifier des tendances qui aident à déterminer si une intervention sera nécessaire dans un avenir proche.

![Tableau de prévision de capacité avec l'excédent mis en évidence par établissement](images/forecast_surplus_facilities.png)
