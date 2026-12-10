+++
title = "Application Open mSupply Mobile"
description = "Open mSupply Introduction"
date = 2023-02-24T18:20:00+00:00
updated = 2024-08-20T18:20:00+00:00
draft = false
weight = 40
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Démarrer avec l'application mobile."
toc = true
+++

## Démarrer

L'application mobile exécute le même client web Open mSupply que celui que vous utilisez sur ordinateur et dans un navigateur web : la plupart des écrans sont donc identiques sur une tablette et sur un ordinateur.

Lorsque vous démarrez l'application mobile pour la première fois, vous êtes accueilli par un écran de bienvenue qui vous demande `Comment cet appareil sera-t-il utilisé ?` :

- **Exécuter le serveur sur cet appareil :** L'application exécute localement une version complète du serveur Open mSupply. Ce serveur peut être configuré pour se synchroniser avec un serveur central
- **Se connecter à un serveur du réseau :** L'application mobile se connecte à un serveur sur votre réseau local

![Écran de bienvenue mobile](images-fr/mobile_welcome.png)

Cliquez simplement sur le bouton de l'option que vous préférez. L'application mémorise votre choix : la question ne vous sera donc posée qu'une seule fois. Ne vous inquiétez pas, cela peut être modifié ultérieurement : cliquez sur `Changer de serveur` sur l'écran de connexion pour revenir à l'écran de bienvenue, puis cliquez sur `Changer l'utilisation de cet appareil`.

Vous pouvez également choisir la langue de l'application à l'aide du sélecteur de langue situé sous les boutons.

## Mode Client

Après avoir sélectionné `Se connecter à un serveur du réseau`, l'application recherche sur votre réseau local et liste les serveurs trouvés sous `Serveurs disponibles`. Un serveur fonctionnant sur votre propre appareil est indiqué par `Cette machine`, avec une icône 🏠.

Si aucun serveur n'est trouvé, le message `Nous rencontrons un problème pour trouver un serveur Open mSupply` s'affiche. Vérifiez que le serveur est en marche et sur le même réseau, puis cliquez sur `Rechercher à nouveau`. Vous pouvez aussi cliquer à tout moment sur l'icône d'actualisation à côté de `Serveurs disponibles` pour relancer la recherche.

Si vous connaissez l'adresse du serveur, vous pouvez plutôt la saisir dans le champ `URL du serveur` et cliquer sur `Connexion`.

![Sélection du serveur mobile](images-fr/mobile_server_selection.png)

Cliquez sur le serveur pour le sélectionner. Une fois que vous vous êtes connecté à un serveur, l'application s'y reconnecte automatiquement au prochain démarrage, tant que ce serveur est disponible.
Si vous souhaitez changer de serveur ultérieurement, vous pouvez le faire à partir de l'écran de connexion. Lorsque vous utilisez l'application mobile, l'écran de connexion comporte un lien `Changer de serveur` sous le bouton `Connexion`, comme indiqué. En cliquant dessus, vous revenez à l'écran de sélection du serveur.

![Connexion mobile](images-fr/mobile_login.png)

## Mode Serveur

En mode serveur, vous configurez le serveur pour qu'il fonctionne sur l'appareil mobile et se synchronise avec un serveur central. L'écran d'initialisation est le même que pour les versions ordinateur et web, avec en plus un lien `Changer de serveur` sous le bouton `Initialiser`. Sous Android, il y a aussi un lien `Sauvegarder le journal`, qui vous permet d'enregistrer le journal du serveur pour le support avant la fin de l'initialisation :

![Initialisation mobile](images/mobile_initialisation.png)

Voir l'étape 6 dans la [procédure d'initialisation](/fr/docs/introduction/introduction/#deroulement) pour plus de détails sur les valeurs à saisir ici.

## Accéder au journal des logs

Vous pouvez consulter le journal du serveur dans `Paramètres`, dans la section `Support`. Cette section n'est affichée qu'aux utilisateurs ayant la [permission](/docs/settings/permissions/) `Access server administration`. Elle comporte aussi un bouton `Télécharger la base de données`, qui télécharge une copie de la base de données du serveur pour le support :

![Paramètres mobile](images-fr/mobile_settings.png)

Cliquez sur le bouton `Afficher` à côté de `Journal de serveur` pour ouvrir une fenêtre qui affiche le journal du serveur. S'il y a plus d'un fichier journal, choisissez le fichier à afficher dans la liste déroulante `Journal de serveur`. Si un fichier journal est trop volumineux pour être affiché en entier, seules ses entrées les plus récentes sont affichées :

![Visionneuse du journal mobile](images-fr/mobile_view_log.png)

À partir de là, vous pouvez enregistrer le journal sous la forme d'un fichier texte sur votre appareil : il vous suffit de cliquer sur `Sauvegarder` et de choisir un emplacement pour enregistrer le fichier. Pour copier le journal, afin de le coller dans un message destiné au support, cliquez sur `Copier dans le presse-papier`. Cliquez sur `OK` pour fermer la fenêtre.
