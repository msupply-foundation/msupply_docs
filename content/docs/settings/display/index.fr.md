+++
title = "Paramètres d'affichage"
description = "Personnalisez l'apparence de l'application"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 3
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La section des paramètres d'affichage vous permet de personnaliser l'apparence de l'application. Certaines modifications ne concernent que vous, d'autres s'appliquent à tous les utilisateurs du site.

Explorons ce qui est possible...

## Voir les paramètres d'affichage

Pour accéder aux paramètres d'affichage, allez dans `Paramètres` dans la partie inférieure du panneau de navigation :

![Paramètres : navigation](../images/admin_nav_fr.png)

Vous verrez la liste des sections de paramètres :

![Paramètres : sections repliées](images-fr/admin_collapsed.png)

Les `Paramètres d'affichage` se trouvent en haut. Cliquez dessus pour afficher les options :

![Paramètres d'affichage](images-fr/display_settings.png)

Les options `Utiliser un thème personnalisé` et `Utiliser un logo personnalisé` ne sont affichées qu'aux utilisateurs disposant de la permission `Accès à l'administration du serveur` (`Access server administration`).

## La langue

Pour changer de langue, cliquez sur la langue actuelle à côté de `Langues` et choisissez dans la liste. Les langues qui s'écrivent de droite à gauche sont marquées `RTL`. La langue sélectionnée ne concerne que vous : chaque utilisateur peut choisir la langue dans laquelle il souhaite afficher l'application.

![Langue](images-fr/change_language.png)

La langue sélectionnée sera utilisée pour tout ce que vous faites sur l'application. Si vous rechargez la page, ouvrez un nouvel onglet ou revenez sur l'application plus tard, cette langue sera utilisée. Cependant, si vous utilisez l'application dans un autre navigateur (par exemple Firefox après avoir changé la langue dans Chrome), vous devrez sélectionner à nouveau la langue.

## Logo personnalisé

Il est possible d'utiliser un logo personnalisé pour l'application. Le nouveau logo sera affiché pour tous les utilisateurs du site, soyez donc prudent ! Le logo s'affiche dans la navigation de gauche et sur l'écran de connexion. Par exemple :

![Logo personnalisé sur l'écran de connexion](images/custom_logo_login.png)

![Logo personnalisé dans la navigation](images/custom_logo_nav.png)

Le logo doit être au format `svg`. Pour le mettre à jour, il suffit de :

- activer le logo personnalisé en cliquant sur l'interrupteur `Utiliser un logo personnalisé`
- copier le texte du fichier .svg et le coller dans la zone de texte
- cliquer sur `Sauvegarder`

Pour revenir au logo standard, désactivez l'interrupteur. Le changement prend effet immédiatement, sans avoir à sauvegarder.

![Modifier le logo personnalisé](images-fr/edit_logo.png)

## Thème personnalisé

Vous pouvez également configurer une apparence personnalisée pour votre site en utilisant un thème personnalisé. Il s'agit d'une fonctionnalité de configuration avancée, et les modifications que vous effectuez ici s'affichent pour tous les utilisateurs du site, soyez donc prudent !
Pour mettre à jour le thème :

- activez le thème personnalisé en cliquant sur l'interrupteur `Utiliser un thème personnalisé`
- la zone de texte affiche le thème enregistré ou, s'il n'y en a pas, un thème de départ d'une ligne qui définit la couleur `brand`
- modifiez le thème et cliquez sur `Sauvegarder` pour voir le résultat

![Modifier le thème personnalisé](images-fr/edit_theme.png)

Le thème définit les couleurs de l'application. Donnez à un paramètre comme `brand` une couleur hexadécimale, par exemple `{ "brand": "#0b6e99" }` : tout ce que vous omettez conserve sa valeur standard, et des blocs `light` et `dark` distincts peuvent définir les couleurs de chaque mode. Survolez l'icône d'information à côté de `Utiliser un thème personnalisé` pour un rappel. Pour revenir au thème standard, désactivez l'interrupteur.

## Mode sombre

Activez l'interrupteur `Mode sombre` pour afficher le site sur un fond sombre. Comme la langue, ce réglage ne concerne que vous, sur l'appareil que vous utilisez.
