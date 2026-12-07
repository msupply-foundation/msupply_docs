+++
title = "Serveur central Open mSupply"
description = "Fonctionnalités du serveur central Open mSupply"
date = 2022-06-10T11:38:00+00:00
updated = 2022-06-10T11:38:00+00:00
draft = false
weight = 30
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = true
+++

<div class="tip">Voir la section <a href="#configuration-et-synchronisation">Configuration</a> pour apprendre comment démarrer la configuration du serveur central.</div>

Le serveur central Open mSupply est un site spécial qui permet de configurer des sous-ensembles de données centrales. Veuillez consulter la section [Configuration requise](/fr/docs/introduction/requirements/#configuration-requise-pour-open-msupply) pour plus de détails sur la configuration requise pour faire fonctionner Open mSupply, et la section [Serveur central Open mSupply](/fr/docs/introduction/requirements/#serveur-central) pour plus de détails sur la configuration requise spécifiquement pour le serveur central.

## Qu'est-ce que le serveur central Open mSupply ?

Il s'agit essentiellement d'une autre instance Open mSupply. Cependant, les différences par rapport à un site distant classique sont les suivantes :

- Une seule instance du serveur central Open mSupply existe dans le système Open mSupply
- Il sera configuré par notre personnel d'assistance et devra être disponible sur Internet (généralement sous la forme d'un serveur cloud, mais il peut également être hébergé dans le pays)
- Toutes les instances distantes d'Open mSupply communiqueront avec le serveur central Open mSupply, dans le cadre du [processus de synchronisation](/docs/sync/synchronisation/)
- Il permet de configurer des sous-ensembles de données centrales

## À quoi cela ressemble-t-il ?

L'interface du serveur central ressemble beaucoup à celle de n'importe quelle autre instance Open mSupply, mais le pied de page en bas de l'interface est orange et affiche un marqueur `Serveur central` à côté de l'état de la synchronisation. Cela identifie le site comme étant le serveur central :

![Pied de page du serveur central](images-fr/central_server_bar_identifier.png)

Comme pour le serveur central mSupply, il n'existe qu'une seule instance du serveur central Open mSupply dans le système Open mSupply.

## Site distant et serveur central

Certaines opérations ne sont autorisées que sur le serveur central Open mSupply. Si une opération est interdite sur le site distant, vous verrez l'alerte suivante :

![Autorisé uniquement sur le serveur central](images/only_allowed_on_central.png)

Tout au long de cette documentation, vous verrez des sections qui font référence aux fonctionnalités du serveur central Open mSupply. Pour l'indiquer, elles comporteront cette image sur la page, qui correspond au marqueur `Serveur central` du pied de page :

[![central server only](images-fr/central_server.png '🔗 Available on central server only ')](/docs/getting-started/central-server/#remote-site-vs-central-server)

En cliquant sur l'image, vous accéderez à cette page.

## Configuration et synchronisation

Open mSupply est configuré comme un autre site sur le serveur central mSupply avec [quelques réglages supplémentaires](https://docs.msupply.org.nz/synchronisation:sync_sites#open_msupply_central_server_settings).

Pour configurer votre site Open mSupply afin qu'il utilise un serveur central, vous avez plusieurs possibilités.

#### Utiliser un serveur central Open mSupply et un serveur distant séparés

- Dans mSupply, créez un nouveau site auquel vous attribuerez un dépôt (il peut s'agir d'un dépôt fictif)
- Cochez la case (comme indiqué dans le lien « quelques réglages supplémentaires » ci-dessus)
- Saisissez l'URL du serveur de votre nouveau serveur central Open mSupply. Elle sera différente de celle du serveur Open mSupply habituel et de celle du serveur mSupply !

<div class="warning">Le serveur central Open mSupply peut être configuré et se synchroniser correctement même si cette URL est fausse. Ce champ n'est utilisé que par les sites distants, pour savoir où trouver le serveur central Open mSupply.</div>

#### Configurer un site Open mSupply existant en tant que serveur central

- Dans mSupply, modifiez le site Open mSupply, puis
- Cochez la case (comme indiqué dans le lien « quelques réglages supplémentaires » ci-dessus)
- Saisissez l'URL actuelle d'Open mSupply en tant qu'URL du serveur central

Lorsque le site Open mSupply passe par le cycle de synchronisation, il interroge le serveur central mSupply et demande l'URL où réside le serveur central Open mSupply, puis il utilise cette URL pour se synchroniser avec le site central Open mSupply.

La synchronisation avec le serveur central Open mSupply s'effectue via l'API V6 et nécessite quelques étapes supplémentaires, comme le montrent les étapes push et pull V6 dans le suivi des étapes de synchronisation. Pour afficher ce suivi des étapes, cliquez sur la flèche à droite de l'état de la synchronisation dans le pied de page (`Détails de synchronisation`).

![Étapes de synchronisation V6](images/sync_steps_v6.png)

### Configuration requise

- Depuis la version v2.7.0, tous les dépôts du serveur central Open mSupply doivent fonctionner en mode dispensaire. Cela garantit que tous les types d'enregistrements se synchronisent correctement.

## Versions du serveur central

### v2.x

Open mSupply `v2.0.00` a introduit le serveur central. Pour les versions 2.x d'Open mSupply, les sites distants se synchronisent à la fois avec le serveur central mSupply _et_ avec le serveur central Open mSupply.

Pour les besoins des rapports, tous les sites ont leurs données standard stockées sur le serveur central mSupply, où elles sont disponibles pour les rapports. Les nouvelles fonctionnalités ne se trouvent que sur le serveur central Open mSupply. Les nouvelles données comprennent les suivantes :

**Configurées sur le serveur central Open mSupply**

- Variantes de conditionnement des articles
- Catalogue des équipements
- Raisons du statut des équipements
- Indicateurs démographiques

**Synchronisées avec le serveur central Open mSupply**

- Équipements
- Fichiers
- Journaux des équipements
- Propriétés des dépôts
- Programmes d'immunisation et schémas vaccinaux

### v3.x

Open mSupply `v3.0.00` introduit une nouvelle méthode de synchronisation (appelée en interne v7), dans laquelle un site distant se synchronise uniquement avec le serveur central Open mSupply. Il ne se connecte plus du tout directement à l'ancien serveur central mSupply. Pour les besoins des rapports, toutes les données des sites sont alors disponibles sur le serveur central Open mSupply.

Avant qu'un site puisse passer à v7, toutes les données de dépôt qu'il contient doivent être déplacées du serveur central mSupply vers le serveur central Open mSupply. Cela est lancé par un réglage sur le serveur central mSupply (migrer toutes les données de dépôt). **Contactez l'assistance pour vous aider.**

Cocher ce réglage ne fait passer aucun site à la synchronisation v7 à lui seul. Le réglage mSupply déplace les données, et un site ne passe à la synchronisation v7 qu'une fois que tous les dépôts qu'il contient ont fini d'être déplacés. Lorsque c'est le cas, un site distant exécutant v3.0+ effectue la transition automatiquement lors de sa prochaine synchronisation – il n'y a rien à changer sur la machine distante, et aucun réglage à modifier à la main.

<div class="warning">N'installez pas v3 sur un nouveau site distant avant que ses dépôts aient été migrés</div>

Un site distant exécutant `v3.0` ou une version ultérieure demande à passer à la synchronisation v7 à la fin de chaque cycle de synchronisation. Tant que les données de ses dépôts n'ont pas fini d'être migrées, le serveur central mSupply refuse la demande, et le site considère cela comme une synchronisation échouée. Ce que vous voyez dépend de si le site s'est déjà synchronisé avec succès :

| Situation                                     | Ce qui se passe                                                                                                                                                                                                   |
| :-------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Un site existant mis à jour vers v3**       | Continue de fonctionner normalement – il continue d'envoyer (push) et de recevoir (pull) comme avant. Il signale une erreur de synchronisation à chaque cycle jusqu'à ce que le passage à v7 aboutisse, ce qui est normal et se résout de lui-même. |
| **Un tout nouveau site installé en v3**       | **Ne peut pas terminer son initialisation.** Il reçoit des données (pull) mais n'en envoie jamais (push), et n'est jamais mis en service. Il reste dans cet état jusqu'à ce que son dépôt ait été migré.          |
