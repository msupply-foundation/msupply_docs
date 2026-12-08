+++
title = "Permissions"
description = "Configurer les permissions des utilisateurs"
date = 2023-05-05
updated = 2026-10-27
draft = false
weight = 4
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Configuration des permissions des utilisateurs et lien entre ces permissions et les utilisateurs du serveur central."
toc = true
top = false
+++

## Modifier les paramètres

Les permissions sont configurées pour chaque utilisateur, sur le serveur central. Consultez la documentation du [serveur central](https://docs.msupply.org.nz/admin:managing_users#permissions_tabs) (en anglais) pour savoir comment procéder.

## Paramètres disponibles

Le tableau suivant liste l'onglet, la zone et le nom des permissions du serveur central qui concernent Open mSupply. Les noms sont ceux affichés dans mSupply en français ; lorsqu'une permission n'a pas de libellé français dans mSupply, le libellé anglais est conservé. Dans le tableau, la description explique où cette permission peut être utilisée dans Open mSupply et pourquoi vous pourriez avoir besoin de l'activer.

En plus de ces permissions spécifiques, vous devez vous assurer que l'utilisateur a accès au(x) dépôt(s) dans le(s)quel(s) il travaillera.

| Onglet                   | Zone                        | Permission                                           | Description                                                                                                                                                                  |
| ------------------------ | --------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Permissions              | Admin                       | Accès à l'administration du serveur                  | Donne accès aux pages `Synchronisation` et `Support` et, sur le serveur central, aux pages `Configuration` et `Health Supply Hub` de la section `Paramètres`                  |
|                          | Articles                    | Gérer les emplacements                               | Permet à un utilisateur de gérer les emplacements                                                                                                                             |
|                          |                             | Modifier les articles                                | Permet de modifier les articles, nécessaire pour enregistrer un code-barres                                                                                                  |
|                          |                             | Modifier noms articles, codes, unités                | Permet de gérer les variantes de conditionnement                                                                                                                             |
|                          |                             | Voir stock                                           | Permet de voir les lignes de stock                                                                                                                                           |
|                          |                             | Modifier stock                                       | Permet de modifier les lignes de stock                                                                                                                                       |
|                          |                             | Créer rémballers ou fractionner le stock             | Permet de reconditionner ou de fractionner des lignes de stock                                                                                                               |
|                          |                             | Saisir les ajustements d'inventaire                  | Permet de gérer les ajustements d'inventaire                                                                                                                                 |
|                          | Commande en cours           | Voir les commandes fournisseur                       | Permet de voir les [bons de commande](/docs/replenishment/purchase-orders/)                                                                                                  |
|                          |                             | Modifier commandes fournisseur                       | Permet de créer, modifier et supprimer des bons de commande et leurs lignes                                                                                                  |
|                          |                             | Autoriser les bons de commande                       | Permet de faire passer un bon de commande de `Prêt pour validation` à `Approuvé(e)`, lorsque le dépôt exige l'autorisation des bons de commande                              |
|                          |                             | Finaliser commandes fournisseur                      | Permet de confirmer un bon de commande comme `Finalisé`                                                                                                                      |
|                          | Produits reçus              | Afficher les produits reçus                          | Permet de voir les [livraisons entrantes externes](/docs/replenishment/inbound-shipments/external-inbound-shipments/)                                                        |
|                          |                             | Ajouter/modifier produits reçus                      | Permet de créer, modifier et supprimer des livraisons entrantes externes                                                                                                     |
|                          |                             | Autoriser les biens reçus                            | Permet d'approuver ou de rejeter les lignes des livraisons entrantes externes, lorsque l'autorisation est activée                                                            |
|                          |                             | Finaliser produits reçus                             | Permet de confirmer des livraisons entrantes externes comme `Vérifié`                                                                                                        |
|                          | Spécial                     | Ajouter/modifier les prescripteurs                   | Permet d'ajouter des cliniciens. Dans mSupply, les cliniciens sont appelés prescripteurs                                                                                     |
| Permissions (2)          | Factures                    | Afficher les factures client                         | Permet de voir les livraisons sortantes et les prescriptions. Sert aussi à obtenir les statistiques de la page d'accueil                                                     |
|                          |                             | Créer les factures client                            | Permet de gérer les livraisons sortantes et les prescriptions                                                                                                                |
|                          |                             | Modifier les factures client                         | Permet de gérer les livraisons sortantes et les prescriptions : si la permission de modification ou de création est accordée, l'utilisateur peut modifier                    |
|                          |                             | Annuler les factures finalisées                      | Permet d'annuler les prescriptions `Vérifié`                                                                                                                                 |
|                          |                             | Retourner stock à partir des factures fourn.         | Permet de retourner du stock à partir des livraisons entrantes                                                                                                               |
|                          |                             | Afficher les factures fournisseur                    | Permet de voir les livraisons entrantes. Sert aussi à obtenir les statistiques de la page d'accueil                                                                          |
|                          |                             | Créer les factures fournisseur                       | Permet de gérer les livraisons entrantes                                                                                                                                     |
|                          |                             | Modifier les factures fournisseur                    | Permet de gérer les livraisons entrantes : si la permission de modification ou de création est accordée, l'utilisateur peut modifier                                         |
|                          |                             | Finaliser les factures fournisseurs                  | Permet de confirmer des livraisons entrantes comme `Vérifié`                                                                                                                 |
|                          |                             | Retour de stock à partir des factures client         | Permet de retourner du stock à partir des livraisons sortantes                                                                                                               |
|                          | Rapports                    | Afficher rapports                                    | Nécessaire pour imprimer des pages, car l'impression utilise le système de rapports                                                                                          |
|                          | Noms                        | Modifier noms clients, fournis. & fabricants         | Permet de modifier les propriétés des clients et des fournisseurs                                                                                                            |
|                          |                             | Voir patients                                        | Permet de voir les patients                                                                                                                                                  |
|                          |                             | Ajouter des patients                                 | Permet de gérer les patients                                                                                                                                                 |
|                          |                             | Modifier infos du patient                            | Permet de gérer les patients : si la permission d'ajout ou de modification est accordée, l'utilisateur peut modifier                                                         |
| Permissions (3)          | Admin                       | Afficher le journal                                  | Permet de consulter les journaux, qui s'affichent sous forme d'onglet dans de nombreuses fenêtres                                                                            |
|                          | Réquisitions                | Voir commandes                                       | Permet de voir les réquisitions et les formulaires R&R                                                                                                                       |
|                          |                             | Créer et modifier des commandes                      | Permet de gérer les réquisitions et les formulaires R&R                                                                                                                      |
|                          |                             | Créer factures client à partir de réquisitions       | Permet de créer des livraisons sortantes à partir d'une réquisition                                                                                                          |
|                          | Inventaires                 | Créer inventaire                                     | Permet de créer des inventaires                                                                                                                                              |
|                          |                             | Supprimer inventaire                                 | Permet de supprimer des inventaires                                                                                                                                          |
|                          |                             | Ajouter lignes d'inventaire                          | Permet d'ajouter des lignes d'inventaire                                                                                                                                     |
|                          |                             | Modifier lignes d'inventaire                         | Permet de modifier des lignes d'inventaire                                                                                                                                   |
|                          |                             | Supprimer lignes d'inventaire                        | Permet de supprimer des lignes d'inventaire                                                                                                                                  |
|                          | Vaccins                     | Voir infos du capteur                                | Permet de voir les détails des capteurs                                                                                                                                      |
|                          |                             | Modifier emplac. du capteur                          | Permet de modifier l'emplacement des capteurs                                                                                                                                |
|                          |                             | Modifier l'état des PCV                              | Permet de voir et de modifier l'état de la pastille de contrôle du vaccin (PCV) sur les lignes de stock                                                                      |
|                          | Actifs                      | Afficher les actifs                                  | Permet de voir les équipements                                                                                                                                               |
|                          |                             | Ajouter actifs par datamatrix                        | Permet d'ajouter des équipements en scannant un code datamatrix                                                                                                              |
|                          |                             | Ajouter/modifier les actifs                          | Permet de gérer les équipements                                                                                                                                              |
|                          |                             | Changer le statut d'un actif                         | Permet de changer le statut des équipements (par exemple Fonctionnel, Non utilisé)                                                                                           |
|                          |                             | Configurer les actifs                                | Permet d'importer des articles du catalogue d'équipements                                                                                                                    |
| Permissions Open mSupply | Internal Order              | Peut confirmer une commande interne comme envoyé     | Permet de confirmer des commandes internes comme envoyées                                                                                                                    |
|                          | API Access                  | Accès à l'API de la chaîne de froid                  | Permet d'accéder à l'API de la chaîne du froid                                                                                                                               |
|                          | Open mSupply Central Server | Can modify central data (requires mSupply v7.15.05+) | Permet de modifier les données gérées dans le serveur central Open mSupply (par exemple indicateurs démographiques, programmes de vaccination, [préférences globales](/docs/manage/global-preferences/)) |
|                          |                             | View/edit prescriptions                              | Accorde à la fois les permissions de consultation et de modification des [prescriptions](/docs/dispensary/prescriptions/#permissions), y compris le panneau de la page d'accueil |

## Permissions des programmes

Les programmes patients et les consultations ne sont pas couverts par les cases à cocher ci-dessus. Ils utilisent la liste `Permissions des programmes` de l'onglet `Permissions Open mSupply` de la fenêtre des détails de l'utilisateur, définie par utilisateur et par dépôt. Chaque programme configuré pour Open mSupply (c'est-à-dire chaque liste maîtresse de programme associée à un registre de documents) y figure avec une case à cocher `Voir` et une case à cocher `Modifier`. Consultez la documentation de l'[onglet des permissions Open mSupply](https://docs.msupply.org.nz/admin:managing_users#open_msupply_permissions_tab) du serveur central (en anglais).

| Permission de programme | Description                                                                                                                                                                                                            |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Voir                    | Permet de voir les inscriptions du programme, ses [consultations](/docs/dispensary/encounters/) et ses recherches de contacts, ainsi que les documents du programme dans le dossier du patient                         |
| Modifier                | Permet d'inscrire des patients au programme, de créer et modifier ses consultations et ses recherches de contacts, et d'attribuer des numéros de programme. La permission `Voir` du programme est nécessaire pour voir le résultat |

Les permissions sont accordées pour un programme précis : un utilisateur qui a `Voir` pour un programme ne voit rien d'un autre. Les dossiers des patients eux-mêmes ne nécessitent pas de permission de programme : `Voir patients` et `Ajouter des patients` / `Modifier infos du patient` dans le tableau ci-dessus donnent aussi accès en consultation et en modification aux documents propres au patient. Sur le serveur central, `Can modify central data` permet de voir la liste des programmes sans permission de programme.

<div class="note">L'élément de menu <code>Consultations</code> est affiché dès que la préférence de dépôt <code>Open mSupply: Utiliises le module Programme</code> (<code>Open mSupply: Uses program module</code>) est activée ; ce sont les permissions des programmes qui déterminent ce que l'utilisateur peut y voir et y faire. Consultez <a href="/docs/programs/patient-programs/">Programmes patients</a> pour la préférence de dépôt.</div>

## Visibilité des menus

Les permissions dont un utilisateur dispose dans un dépôt déterminent les éléments de menu disponibles. Si un utilisateur n'a pas la permission de voir une zone, l'élément de menu correspondant n'est pas affiché. Le menu reste ainsi aussi simple que possible pour les utilisateurs, en n'affichant que ce dont ils ont besoin.

Voici la liste des éléments de menu, avec la permission ou la condition nécessaire à leur affichage. Notez que `Aucune` dans la colonne des permissions signifie que l'élément s'affiche pour tous les utilisateurs.

| Élément de menu Open mSupply                     | Permission mSupply (ancienne version) requise                     | Autres conditions                                                       |
| ------------------------------------------------ | ----------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Accueil                                          | Aucune                                                            | –                                                                       |
| **Approvisionnement** → Commandes d'achat        | Permissions > Commande en cours > Voir les commandes fournisseur  | –                                                                       |
| Approvisionnement → Commandes internes           | Permissions (3) > Réquisitions > Voir commandes                   | –                                                                       |
| Approvisionnement → Livraisons entrantes         | Permissions (2) > Factures > Afficher les factures fournisseur    | –                                                                       |
| Approvisionnement → Retours fournisseur          | Permissions (2) > Factures > Afficher les factures fournisseur    | –                                                                       |
| Approvisionnement → Formulaire R&R               | Permissions (3) > Réquisitions > Voir commandes                   | Module Programme activé                                                 |
| Approvisionnement → Fournisseurs                 | Aucune en propre                                                  | Au moins un autre élément d'Approvisionnement est visible               |
| **Gestion des stocks** → Stocks                  | Permissions > Articles > Voir stock                               | –                                                                       |
| Gestion des stocks → Emplacements                | Aucune en propre                                                  | Stocks, Inventaires ou Mouvement de stock est visible                   |
| Gestion des stocks → Inventaires                 | Permissions > Articles > Voir stock                               | –                                                                       |
| Gestion des stocks → Mouvement de stock          | Permissions > Articles > Voir stock                               | –                                                                       |
| **Distribution** → Réquisitions                  | Permissions (3) > Réquisitions > Voir commandes                   | –                                                                       |
| Distribution → Livraisons sortantes              | Permissions (2) > Factures > Afficher les factures client         | –                                                                       |
| Distribution → Retours client                    | Permissions (2) > Factures > Afficher les factures client         | –                                                                       |
| Distribution → Clients                           | Aucune en propre                                                  | Au moins un autre élément de Distribution est visible                   |
| **Dispensaire** → Patients                       | Permissions (2) > Noms > Voir patients                            | Dépôt de type dispensaire                                               |
| Dispensaire → Prescriptions                      | Permissions Open mSupply > View/edit prescriptions                | Dépôt de type dispensaire                                               |
| Dispensaire → Délivrance                         | Permissions (2) > Factures > Afficher les factures client         | Dépôt de type dispensaire                                               |
| Dispensaire → Consultations                      | Aucune                                                            | Dépôt de type dispensaire ; module Programme activé                     |
| Dispensaire → Cliniciens                         | Aucune en propre                                                  | Dépôt de type dispensaire ; Prescriptions, Délivrance ou Consultations est visible |
| **Chaîne du froid** → Équipements dépôt          | Permissions (3) > Actifs > Afficher les actifs                    | Module Vaccin activé                                                    |
| Chaîne du froid → Températures                   | Permissions (3) > Vaccins > Voir infos du capteur                 | Module Vaccin activé                                                    |
| Chaîne du froid → Capteurs                       | Permissions (3) > Vaccins > Voir infos du capteur                 | Module Vaccin activé                                                    |
| **Programmes** → Vaccinations                    | Aucune                                                            | Serveur central ; module Vaccin activé                                  |
| **Catalogue** → Équipements                      | Permissions (3) > Actifs > Afficher les actifs                    | –                                                                       |
| Catalogue → Articles                             | Aucune                                                            | –                                                                       |
| Catalogue → Listes maîtresses                    | Aucune                                                            | –                                                                       |
| **Options** → Dépôts                             | Aucune                                                            | Serveur central                                                         |
| Options → Données démographiques                 | Aucune                                                            | Serveur central ; module Vaccin activé                                  |
| Options → Préférences globales                   | Aucune                                                            | Serveur central                                                         |
| Options → Équipement                             | Permissions (3) > Actifs > Afficher les actifs                    | Serveur central ; module Vaccin activé                                  |
| Options → Campagnes                              | Aucune                                                            | Serveur central                                                         |
| Options → Champs personnalisés                   | Permissions > Admin > Accès à l'administration du serveur         | Serveur central                                                         |
| Options → Sites                                  | Permissions > Admin > Accès à l'administration du serveur         | Serveur central                                                         |
| Options → Rapports                               | Permissions > Admin > Accès à l'administration du serveur         | Serveur central                                                         |
| Options → Message de synchronisation             | Permissions > Admin > Accès à l'administration du serveur         | Serveur central                                                         |
| Options → Plugins                                | Permissions > Admin > Accès à l'administration du serveur         | Serveur central                                                         |
| Options → Documents d'aide                       | Permissions > Admin > Accès à l'administration du serveur         | Serveur central                                                         |
| Options → Importation et exportation             | Permissions > Admin > Accès à l'administration du serveur         | Serveur central autonome                                                |
| Rapports                                         | Permissions (2) > Rapports > Afficher rapports                    | –                                                                       |
| Paramètres                                       | Aucune                                                            | –                                                                       |
| Aide                                             | Aucune                                                            | –                                                                       |
| Pages et sections de plugins                     | Celles que le plugin déclare ; l'utilisateur doit toutes les avoir | –                                                                      |

<div class="note">Un titre de section (en gras ci-dessus) disparaît dès que tous ses éléments sont masqués.</div>
<div class="tip">Dans la version actuelle d'Open mSupply, un utilisateur doit disposer de la permission <b>Afficher rapports</b> pour imprimer des formulaires. Soyez prudent lorsque vous retirez cette permission à des utilisateurs.</div>
