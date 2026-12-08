+++
title = "Appareils"
description = "Configurer les appareils connectés au système"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 2
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La section des paramètres des appareils vous permet de configurer les appareils que vous avez éventuellement connectés au système Open mSupply.

## Voir les paramètres des appareils

Pour accéder aux paramètres des appareils, allez dans `Paramètres` dans la partie inférieure du panneau de navigation :

![Paramètres : navigation](../images/admin_nav_fr.png)

Vous verrez la liste des sections de paramètres :

![Paramètres : sections repliées](images-fr/admin_collapsed.png)

Cliquez sur la section `Appareils` pour commencer. Tout utilisateur connecté peut ouvrir cette section : la permission `Accès à l'administration du serveur` (`Access server administration`) n'est pas nécessaire.

## Impression d'étiquettes

<div class="note">La prise en charge de l'impression d'étiquettes est très limitée pour le moment ! Les imprimantes d'étiquettes ne servent qu'à imprimer des codes QR pour identifier les équipements de la chaîne du froid et des <a href="/fr/docs/dispensary/dispensing/#imprimer-des-etiquettes">étiquettes de prescription simples</a>.</div>

La fonctionnalité d'impression d'étiquettes est actuellement expérimentale. La prise en charge se limite aux imprimantes d'étiquettes utilisant le langage d'impression ZPL.

![Impression d'étiquettes](images-fr/devices_label_printing.png)

#### Impression via le réseau

<div class="note">L'impression via le réseau nécessite soit que votre instance Open mSupply fonctionne en <strong>mode serveur</strong>, soit que l'imprimante réseau, le serveur Open mSupply et le client se trouvent tous sur un même réseau local.</div>

Saisissez l'adresse IP et les autres informations de l'imprimante. Cliquez sur `Sauvegarder` pour enregistrer ces informations. Une fois celles-ci enregistrées, vous pouvez cliquer sur le bouton `Test` pour tenter de vous connecter à l'imprimante et récupérer sa configuration.

<div class="note">Les valeurs de largeur et de hauteur d'étiquette ne sont pas utilisées pour le moment : vous pouvez ignorer ces champs.</div>

#### Impression via USB

Pour imprimer via USB, installez Zebra Browser Print. Rendez-vous sur la [page Browser Print de Zebra](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) et téléchargez la version correspondant à votre système d'exploitation (Windows ou Mac). L'impression USB n'est pas prise en charge sur Android.

Une fois l'installation terminée, consultez la [page de documentation de Zebra](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) et suivez le guide de configuration.

Revenez à la page des paramètres et activez l'interrupteur `Imprimer via USB (ignore les paramètres réseau)` pour activer l'impression USB.

<div class="note">Lorsqu'elle est activée, l'impression USB est utilisée à la place de l'impression réseau.</div>

## Scanners de codes-barres

Cette section vous permet de configurer un scanner de codes-barres à utiliser avec Open mSupply.

![Scanner de codes-barres](images-fr/devices_scanner_not_connected.png)

Chaque mode de lecture de codes-barres a sa propre ligne, avec une pastille indiquant son état (`Désactivé`, `Non connecté`, `Disponible` ou `En cours d'utilisation`) et ses commandes à côté :

- `Saisie manuelle` : vous permet de saisir des codes-barres au clavier, pour tester sans scanner
- `Scanner intégré` : le scanner intégré à certains appareils Android
- `Scanner USB` : un scanner branché en USB et réglé en mode HID. C'est l'option recommandée
- `Scanner clavier` : fonctionne avec tout scanner qui saisit comme un clavier. N'activez l'interrupteur que si vous en avez un
- `Caméra` : scanne un code-barres à la fois avec la caméra de l'appareil, sur les appareils Android

Si vous utilisez l'application Android, vous pouvez scanner des codes-barres avec la caméra de l'appareil et vous n'avez pas besoin d'appairer un scanner ici.

Nous prenons en charge les scanners USB en mode HID et les scanners en mode clavier. Le mode HID est à privilégier : nous l'avons trouvé plus fiable. Le modèle recommandé est le Zebra DS-22.

#### Appairer un scanner USB

Un scanner USB affiche `Non connecté` tant que le système ne sait pas de quel appareil il s'agit, même s'il est branché. Voici comment procéder :

- Dans un navigateur web, cliquez sur `Appairer un scanner` sur la ligne `Scanner USB` et choisissez votre scanner dans la liste affichée par le navigateur. Si la ligne indique `Ce navigateur ne peut pas accéder aux appareils USB`, utilisez un navigateur qui prend en charge les appareils USB (par exemple Chrome ou Edge) ou l'application de bureau Open mSupply
- Dans l'application de bureau Open mSupply, cliquez sur `Appairer par scan` et scannez avec votre scanner le code-barres d'appairage affiché à l'écran (cela peut nécessiter plusieurs tentatives !). Si le scanner n'arrive pas à le lire, cliquez sur `Choisir dans la liste` et sélectionnez plutôt votre scanner

Une fois l'appairage effectué, la ligne `Scanner USB` affiche le nom de votre scanner. Utilisez `Oublier` pour le désappairer.

Cliquez sur `Test scanner` pour ouvrir une page où vous pouvez scanner un code-barres et vérifier qu'il est lu correctement.

Vous pouvez maintenant utiliser le scanner de codes-barres !
