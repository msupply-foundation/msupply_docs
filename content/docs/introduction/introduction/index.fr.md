+++
title = "Mieux connaître Open mSupply"
description = "Introduction à Open mSupply."
date = 2024-10-17
updated = 2026-12-08
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Bienvenue sur Open mSupply pour ordinateur, web et Android !"
toc = true
top = true
+++

## Historique

Open mSupply s'appuie sur plus de 20 années d'expérience de mSupply, au cours desquelles il est devenu le système d'information de gestion logistique (SIGL) le plus utilisé dans les pays à revenu faible et intermédiaire.

## Quelles plateformes pour Open mSupply ?

Open mSupply fonctionne sur ordinateur de bureau (Windows, Linux et Mac), en tant qu'application web dans votre navigateur, ou également en tant qu'application Android (pour tablettes, pas pour téléphones portables à ce stade).

## Où puis-je le télécharger ?

Nous proposons un certain nombre de téléchargements sur notre [page des versions](https://github.com/openmsupply/open-msupply/releases) hébergée dans notre dépôt GitHub.
La dernière version est affichée en haut de la liste des versions – nous recommandons généralement d'utiliser la version la plus récente dans la mesure du possible.

Dans chaque version, il y a une section `Assets` qui contient les fichiers dont vous avez besoin pour installer Open mSupply.

### Windows

Il existe des programmes d'installation créés pour chaque version, fournissant :

- **Serveur** : prend en charge SQLite ou PostgreSQL et fonctionne comme un service Windows. Le nom du programme d'installation du serveur est `Open_mSupply_Server_[version].exe`
- **Bureau** : une application Windows qui vous permet de vous connecter à un serveur en cours d'exécution. Le nom du programme d'installation est `Open_mSupply_Desktop_[version].exe`
- **Autonome** : combine les deux éléments ci-dessus ; exécute un serveur en tant que service Windows et dispose d'une application Windows qui s'y connecte. Le nom du programme d'installation est `Open_mSupply_Standalone_[version].exe`
- **Démo** : une installation de serveur préconfigurée qui ne nécessite pas de serveur central pour fonctionner. Le nom du programme d'installation est `Open_mSupply_Demo_[version].exe`

### Android

La version Android est distribuée sous forme de fichier `.apk` que vous pouvez installer. Ce fichier porte le nom `open-msupply-[version]-release.apk`

### MacOS

Pour la version de bureau Mac, nous fournissons un fichier `.dmg` qui porte le nom `Open_mSupply_[version].dmg`.

## Open mSupply en bref

En résumé, Open mSupply gère votre inventaire, enregistre chaque entrée et sortie de produits, et fournit ainsi un solde actualisé de votre stock disponible pour chaque article.

Mais Open mSupply fait bien plus que cela. Les fonctionnalités incluent :

- Gestion de l'inventaire
  - Voir facilement le stock disponible par lot
  - Gérer les emplacements de rayons pour votre dépôt/entrepôt
  - Attribuer des emplacements au stock entrant, ou modifier les emplacements lorsque vous réorganisez le stock dans votre entrepôt
  - Effectuer des inventaires et indiquer les raisons des ajustements d'inventaire
  - Reconditionner du stock
- Recevoir et exécuter les commandes des clients (les établissements que vous approvisionnez)
- Commander auprès de votre dépôt fournisseur
  - Quantifier les besoins à partir de formules simples ou complexes
  - Suivre l'état de la commande au fur et à mesure que votre dépôt fournisseur la traite et l'expédie !
  - Faire entrer les produits en stock à l'arrivée de la commande
- Être alerté des niveaux de stock bas depuis la page d'accueil
- Effectuer une délivrance simple
  - Gérer les dossiers patients
  - Créer une prescription pour un patient
- Gérer la chaîne du froid
  - Consulter les relevés des capteurs de température
  - Téléverser les données des enregistreurs de température USB
  - Être alerté en cas d'excursions ou de dépassements de température
  - Associer des appareils de surveillance de la température au stock grâce aux emplacements de stock
- Étendre les fonctionnalités du système de base grâce aux plugins front-end. Ils permettent de développer sur mesure des tâches simples telles que l'ajout de champs à des enregistrements, champs qui peuvent ensuite être affichés dans les listes et les formulaires de modification. Pour plus de détails, consultez le [readme des plugins](https://github.com/msupply-foundation/open-msupply/blob/main/client/packages/plugins/README.md).

## Les spécificités d'Open mSupply

Il existe de nombreux systèmes de gestion d'inventaire. Open mSupply possède des fonctionnalités uniques qui le rendent idéal pour les chaînes d'approvisionnement de santé dans les contextes à faibles ressources :

- **Hors ligne avant tout** : Open mSupply est conçu dès le départ pour fonctionner sans internet. Nos 20 ans d'expérience nous ont montré que même les connexions internet les plus fiables peuvent parfois tomber en panne ou être saturées. Open mSupply vous permet de travailler sans avoir à vous soucier de la qualité de la connexion internet à chaque seconde. Bien sûr, lorsque vous devez passer des commandes ou recevoir des mises à jour d'autres établissements, vous avez alors besoin d'internet pendant quelques minutes.
- **Évolutif** : nous avons conçu Open mSupply pour gérer des milliards de transactions par an, mais aussi pour fonctionner sur une tablette Android ! Vous pouvez mettre en place Open mSupply dans un seul établissement, en sachant que si vous décidez plus tard de le déployer sur des milliers de sites, Open mSupply restera l'outil adapté.

Pour avoir un aperçu de toute l'étendue des fonctionnalités d'Open mSupply, consultez la documentation de l'ancien logiciel mSupply sur [https://www.msupply.org.nz](https://www.msupply.org.nz) – elle fait presque 1000 pages si vous l'imprimez en entier (alors n'essayez peut-être pas ☺️)

### Terminologie

Le tableau suivant décrit certains des termes couramment utilisés dans Open mSupply, et guide également les utilisateurs de l'ancien logiciel mSupply sur les améliorations de terminologie que nous avons apportées.

| Terme Open mSupply  | Terme mSupply (ancien logiciel) | Définition                                                                      |
| :-----------------: | :-----------------------------: | :------------------------------------------------------------------------------ |
| Livraison sortante  |         Facture client          | La création d'une livraison de produits à un client donné (établissement)       |
| Livraison entrante  |       Facture fournisseur       | La réception d'une livraison de produits d'un fournisseur donné                 |
|     Réquisition     |       Réquisitions client       | Une commande de produits effectuée par un client donné (établissement)          |
| Commandes internes  |    Réquisitions fournisseur     | Une demande de stock faite à un fournisseur donné (établissement)               |
| Retour fournisseur  |       Crédit fournisseur        | Le renvoi de produits fournis à un fournisseur donné (établissement)            |
|    Retour client    |          Crédit client          | La réception d'un retour de produits de la part d'un client donné (établissement) |

Autres termes utilisés dans Open mSupply (et dans le mSupply d'origine) :

| Terme        | Définition                                                                                                                                                                                                                                                                                                                                       |
| ------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Articles     | Produits gérés dans mSupply (y compris les médicaments, les consommables, les équipements, les articles de laboratoire/radiologie et les biens plus importants tels que les véhicules et le mobilier).                                                                                                                                           |
| Dépôts       | Services au sein d'un établissement qui peuvent ou non gérer leur inventaire indépendamment d'une entité plus grande. Par exemple, un hôpital peut avoir deux dépôts : une pharmacie pour les patients hospitalisés et une pharmacie pour les patients ambulatoires.                                                                             |
| Emplacements | Endroit précis d'un dépôt où les articles sont rangés. Par exemple, un grand entrepôt central peut avoir de nombreux emplacements (p. ex. A.02.04, B.01.03), tandis que les petits dépôts peuvent en avoir moins (p. ex. Salle 1, Salle 2). Les articles peuvent aussi être rangés sans emplacement attribué (c'est-à-dire simplement par ordre alphabétique). |
| Fournisseurs | Les fournisseurs sont les établissements auprès desquels un dépôt commande ou reçoit du stock. Ils peuvent être externes (p. ex. laboratoires pharmaceutiques privés ou grossistes) ou internes (p. ex. centrale d'achat de médicaments, entrepôts provinciaux).                                                                                  |
| Donateurs    | Entités externes qui financent du stock donné (p. ex. UNICEF, USAID). Aucun donateur n'est saisi lorsque le gouvernement ou la centrale d'achat paie dans le cadre d'une transaction financière normale. Lorsque le donateur est enregistré, vous pouvez suivre les articles donnés tout au long de la chaîne d'approvisionnement et produire des rapports de transactions et des inventaires par donateur. |
| Clients      | Destinataires des articles, à l'exclusion des patients. Cela comprend les centres de santé, les hôpitaux, les services hospitaliers, les cliniques et pharmacies privées, les services de proximité et toute autre entité à laquelle un dépôt mSupply délivre du stock.                                                                         |

## Démarrer

Notez que nous sommes également en train de tester le processus de migration et l'intégration d'Open mSupply dans un système mSupply existant. Pour le moment, nous vous recommandons donc de nous contacter avant toute mise à niveau.

### Installation

#### Notes préalables

1. Il est nécessaire d'avoir un système mSupply existant comprenant un serveur mSupply classique avec les modules de serveur web et de serveur de synchronisation. Pour en savoir plus sur la configuration matérielle requise pour un serveur mSupply classique, consultez [cette page](https://docs.msupply.org.nz/setting_up_msupply:requirements#requirements)

#### Déroulement :

1. Tout dépôt Open mSupply doit être créé sur le serveur central mSupply classique, comme détaillé dans [Créer de nouveaux dépôts](https://docs.msupply.org.nz/other_stuff:virtual_stores#creating_new_stores). Veuillez noter que [transformer un client existant en dépôt](https://docs.msupply.org.nz/other_stuff:virtual_stores#transition_a_customer_to_a_virtual_store) n'est pas pris en charge pour l'instant pour les sites Open mSupply.
2. Les utilisateurs doivent être créés et configurés pour le ou les dépôts sur le serveur central mSupply classique, comme détaillé dans [Gérer les utilisateurs](https://docs.msupply.org.nz/admin:managing_users)
3. Le site Open mSupply doit être créé sur le serveur central mSupply classique, comme détaillé dans [Créer de nouveaux sites de synchronisation](https://docs.msupply.org.nz/synchronisation:sync_sites#creating_new_sync_sites)
4. Le ou les dépôts doivent être ajoutés au site Open mSupply sur le serveur central mSupply classique, comme détaillé dans [Ajouter des dépôts](https://docs.msupply.org.nz/synchronisation:sync_sites#adding_stores)
5. Déployez Open mSupply sur votre appareil à partir du [dépôt GitHub d'Open mSupply](https://github.com/msupply-foundation/open-msupply). Consultez le support TMF pour vous assurer que vous déployez la bonne version
6. Lancez Open mSupply sur l'appareil. Un écran semblable à celui ci-dessous devrait apparaître.
   - URL Serveur central : il s'agit de l'URL de votre serveur central mSupply. Consultez le support TMF pour vous assurer que vous avez la bonne URL
   - Nom du site de synchronisation : tel que saisi dans [Créer de nouveaux sites de synchronisation](https://docs.msupply.org.nz/synchronisation:sync_sites#creating_new_sync_sites)
   - Mot de passe du site de synchronisation : tel que saisi dans [Créer de nouveaux sites de synchronisation](https://docs.msupply.org.nz/synchronisation:sync_sites#creating_new_sync_sites)

![Initialisation](images/initialisation.png)
