+++
title = "Champs personnalisés"
description = "Choisir où chaque champ personnalisé apparaît sur vos enregistrements"
date = 2026-09-08T09:00:00+00:00
updated = 2026-12-08T09:00:00+00:00
draft = false
weight = 5
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les **champs personnalisés** sont les informations supplémentaires que votre organisation suit pour un enregistrement et pour lesquelles Open mSupply n'a pas de champ standard : un code d'achat sur un article, un district sur un client, une source de financement sur une livraison.

La page `Champs personnalisés` de la section `Gérer` est l'endroit où vous décidez **où chaque champ personnalisé apparaît** : masqué, dans l'onglet `Champs personnalisés` de l'enregistrement, ou mis en avant en haut de l'enregistrement lui-même.

<div class="note">La page <code>Champs personnalisés</code> n'est disponible que sur le <a href="../../getting-started/central-server/">serveur central Open mSupply</a>, et uniquement pour les utilisateurs disposant de la permission <code>Access server administration</code> (voir la page <a href="../../settings/permissions/">Permissions</a>). Elle n'est pas affichée sur les sites distants, et les champs qu'elle configure s'appliquent à l'ensemble du système plutôt qu'à un seul magasin.</div>

## D'où viennent les champs personnalisés

Les champs personnalisés sont définis dans mSupply et sont synchronisés vers le serveur central Open mSupply. Cette page ne modifie que _l'endroit où un champ est affiché_ : vous ne pouvez pas l'utiliser pour gérer les champs (pour l'instant !).

Pour ajouter, renommer ou modifier un champ personnalisé, ou pour modifier la liste des choix proposés par un champ `Option`, faites-le dans mSupply. La modification atteint le serveur central Open mSupply lors de la synchronisation suivante, puis tous les autres sites lors de la synchronisation d'après.

Les champs mSupply suivants deviennent des champs personnalisés dans Open mSupply :

| Enregistrement | Champ mSupply                                                                            | Apparaît comme                                                    | Type        |
| :------------- | :--------------------------------------------------------------------------------------- | :---------------------------------------------------------------- | :---------- |
| Article        | Catégories d'article 1, 2 et 3                                                           | `Category`, `Category 2`, `Category 3`                            | Option      |
| Article        | Champs utilisateur d'article 1 à 7                                                       | `User field 1` … `User field 7`                                   | Voir ci-dessous |
| Nom            | Catégories de nom 1 à 6                                                                  | `Category 1` … `Category 6`                                       | Option      |
| Nom            | Champs personnalisés de nom 1 à 3                                                        | `Custom 1`, `Custom 2`, `Custom 3`                                | Texte       |
| Livraison      | [Catégories de transaction](https://docs.msupply.org.nz/other_stuff:transaction_categories) | `Category` sur chaque livraison, retour et dispensation        | Option      |
| Ordonnance     | Catégories Prescriptions (2) – _Patient type_                                            | `Patient type`                                                    | Option      |

Remarques sur le tableau ci-dessus :

- Les champs d'**article** ont les types que mSupply leur donne : les champs utilisateur 1, 2, 3 et 6 sont de type `Texte`, le champ utilisateur 5 est de type `Nombre`, et les champs utilisateur 4 et 7 sont de type `Booléen` (une case à cocher).
- **Nom** désigne les clients, les fournisseurs et les patients. Ils partagent les mêmes neuf définitions dans mSupply, mais chacun est configuré **séparément** pour chacun des trois : voir [Un champ est configuré une fois par type d'enregistrement](#un-champ-est-configure-une-fois-par-type-d-enregistrement).
- **Si vous avez renommé un champ dans mSupply**, c'est ce nom qu'Open mSupply affiche. `User field 1` n'apparaît sous le nom « User field 1 » que tant qu'il n'a pas été nommé dans mSupply.
- La **catégorie d'article 1** et la **catégorie de nom 1** sont hiérarchiques dans mSupply, et Open mSupply conserve cette structure : lorsque vous choisissez une valeur, les choix sont affichés sous forme d'arborescence
- Les **catégories de transaction** de mSupply pour lesquelles Open mSupply n'a pas d'écran (fabrications et appels d'offres) ne sont pas reprises

<div class="note">Un <a href="../../getting-started/central-server/">serveur central Open mSupply autonome</a>, c'est-à-dire sans système mSupply derrière lui, n'a aucun champ personnalisé : cette page affichera donc <code>Aucun champ personnalisé défini</code> dans chaque onglet.</div>

## Types de champs

Chaque champ personnalisé a un type, qui détermine comment il est affiché, comment il est saisi et comment vous pouvez filtrer une liste en fonction de ce champ.

| Type        | Sur un enregistrement                                   | Filtrer une liste par ce champ                                                                       |
| :---------- | :------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| **Texte**   | Une zone de texte                                       | Contient le texte que vous saisissez                                                                 |
| **Entier**  | Un nombre entier                                        | Une plage `De` / `A`                                                                                 |
| **Nombre**  | Un nombre, décimales autorisées                         | Une plage `De` / `A`                                                                                 |
| **Date**    | Un sélecteur de date                                    | Une plage de dates `De` / `A`                                                                        |
| **Booléen** | Une case à cocher                                       | `Oui` / `Non`                                                                                        |
| **Option**  | Une liste déroulante des choix configurés dans mSupply  | Choisissez une ou plusieurs options. Choisir une option parente sélectionne aussi tout ce qui se trouve en dessous |

## Consulter la configuration des champs personnalisés

Choisissez `Gérer` > `Champs personnalisés` dans le panneau de navigation.

La page comporte un onglet par type d'enregistrement, dans cet ordre :

- Articles
- Clients
- Fournisseurs
- Patients
- Livraison entrante
- Livraison sortante
- Dispensation
- Ordonnances
- Commandes d'achat
- Retour fournisseur
- Retour client
- Appels d'offres

Chaque onglet liste tous les champs personnalisés configurés pour ce type d'enregistrement, dans l'ordre dans lequel les champs sont affichés sur l'enregistrement.

![Champs personnalisés – onglet Articles](images-fr/items-tab.png)

Les colonnes suivantes sont affichées :

| Colonne     | Description                                                                                                                                                                                              |
| :---------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nom**     | Le nom du champ, tel que défini dans mSupply. Lecture seule                                                                                                                                              |
| **Type**    | Le type du champ (voir [Types de champs](#types-de-champs)). Lecture seule                                                                                                                               |
| **Visible** | Cochez pour afficher le champ sur ce type d'enregistrement                                                                                                                                               |
| **Éminent** | Cochez pour mettre le champ en avant en haut de l'enregistrement, à côté de ses autres informations clés. Affiché uniquement dans les onglets des livraisons, des retours, de la dispensation et des ordonnances : voir [Options d'affichage](#options-d-affichage) |

Les modifications ne sont appliquées que lorsque vous cliquez sur `Sauvegarder` en haut à droite. Chaque onglet est enregistré séparément : si vous changez d'onglet ou quittez la page avec des modifications non enregistrées, il vous est demandé si vous souhaitez les abandonner.

Si un onglet affiche `Aucun champ personnalisé défini`, aucun champ personnalisé n'a été configuré dans mSupply pour ce type d'enregistrement. Les champs que vous avez masqués apparaissent toujours dans cette liste : un onglet vide signifie donc toujours « rien n'est configuré », et non « tout est masqué ».

## Options d'affichage

Les cases `Visible` et `Éminent` se combinent pour déterminer _si_ et _où_ un champ est affiché :

| Réglage                          | Où le champ apparaît                                                                                                   |
| :------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| `Visible` décoché                | **Nulle part** : ni sur l'enregistrement, ni comme colonne de liste, ni comme filtre de liste                          |
| `Visible` coché                  | Dans l'onglet `Champs personnalisés` de l'enregistrement, et comme colonne et filtre de la liste                       |
| `Visible` et `Éminent` cochés    | En haut de l'enregistrement, à côté de ses autres informations clés, et _sans_ être répété dans l'onglet `Champs personnalisés` |

## Où les champs personnalisés apparaissent ensuite

Une fois qu'un champ est visible, il apparaît sur la liste de ce type d'enregistrement _et_ sur sa vue détaillée. La possibilité de le **modifier** dépend de l'enregistrement : les articles, les clients et les fournisseurs sont gérés dans mSupply, leurs champs personnalisés sont donc affichés mais ne sont pas modifiables dans Open mSupply.

| Type d'enregistrement                                          | Sur l'enregistrement                                                                                                                                                                                                  | Modifiable                                                  |
| :------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------- |
| [Articles](../../catalogue/items/)                             | Onglet `Champs personnalisés`                                                                                                                                                                                         | Non : les articles sont gérés dans mSupply                  |
| [Clients](../../distribution/customers/)                       | Dans les détails du client                                                                                                                                                                                            | Non                                                         |
| [Fournisseurs](../../replenishment/suppliers/)                 | Onglet `Champs personnalisés`                                                                                                                                                                                         | Non                                                         |
| [Patients](../../dispensary/patients/)                         | Onglet `Champs personnalisés`                                                                                                                                                                                         | Oui, avec la permission de modification des patients        |
| [Livraisons entrantes](../../replenishment/inbound-shipments/) | Onglet `Champs personnalisés`, plus les champs éminents dans l'en-tête                                                                                                                                                | Oui, tant que la livraison est encore modifiable            |
| [Livraisons sortantes](../../distribution/outbound-shipments/) | Onglet `Champs personnalisés`, plus les champs éminents dans l'en-tête                                                                                                                                                | Oui, tant que la livraison est encore modifiable            |
| [Dispensation](../../dispensary/dispensing/)                   | Onglet `Champs personnalisés`, plus les champs éminents dans l'en-tête                                                                                                                                                | Oui, tant que la dispensation est encore modifiable         |
| [Retours fournisseur](../../replenishment/supplier-returns/)   | Onglet `Champs personnalisés`, plus les champs éminents dans l'en-tête                                                                                                                                                | Oui, tant que le retour est encore modifiable               |
| [Retours client](../../distribution/customer-returns/)         | Onglet `Champs personnalisés`, plus les champs éminents dans l'en-tête                                                                                                                                                | Oui, tant que le retour est encore modifiable               |
| [Ordonnances](/docs/dispensary/prescriptions/)                 | Onglet `Champs personnalisés`, plus les champs éminents dans l'en-tête. Quatre champs par défaut (`Weight`, `Patient unit`, `Category`, `Occupation`) sont toujours présents et éminents, sauf si vous les modifiez ici | Oui, tant que l'ordonnance a le statut `Nouveau`            |

## Bon à savoir

**Masquer un champ ne supprime jamais rien.** Les valeurs déjà enregistrées pour un champ masqué restent dans la base de données et ne sont simplement plus affichées. Cochez à nouveau `Visible` et le champ comme ses valeurs réapparaissent exactement comme avant.

### Un champ est configuré une fois par type d'enregistrement

Les clients, les fournisseurs et les patients partagent les mêmes champs personnalisés dans mSupply, mais Open mSupply les configure **indépendamment**. `Custom 1` peut être à la fois visible pour les clients, éminent pour les patients et masqué pour les fournisseurs. Modifier un onglet n'affecte jamais un autre onglet : si un champ que vous attendiez est absent, vérifiez l'onglet de ce type d'enregistrement précis.
