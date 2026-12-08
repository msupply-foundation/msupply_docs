+++
title = "Didacticiel"
description = "Didacticiel d'introduction à Open mSupply."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 40
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = true
+++

## Didacticiel : Open mSupply

Ce didacticiel est conçu pour vous guider à travers les bases de l'utilisation d'Open mSupply.

## Se connecter

1. Pour commencer, vous devrez ouvrir votre navigateur Web. Nous aimons Firefox, mais Chrome et sa myriade d'enfants suffiront également.
2. Entrez l'adresse Web (URL) de votre serveur mSupply. Dans notre cas, nous utilisons https://demo-open.msupply.org – notre site Web de test.
3. Après avoir appuyé sur `entrée` sur votre clavier, la page de connexion s'affichera

![Page de connexion](images-fr/log_in.png)

4. Entrez votre nom d'utilisateur et votre mot de passe et appuyez sur `entrée` sur votre clavier, ou cliquez sur le bouton `Connexion`. Pour vérifier ce que vous avez saisi, cliquez sur l'icône en forme d'œil au bout du champ `Mot de passe` pour afficher le mot de passe.

Sous le bouton `Connexion`, il y a deux liens :

- `Utiliser l'ancienne interface` ouvre la version précédente de l'interface d'Open mSupply
- La langue actuelle (par exemple `Français`) vous permet de choisir la langue de la page de connexion et du reste d'Open mSupply

Si tout se passe bien, vous entrerez dans Open mSupply.
MAIS s'il y a eu un problème, vous verrez un message d'erreur, comme celui-ci :

![Erreur de connexion](images-fr/log_in_error.png)

Le champ du mot de passe est vidé après une tentative échouée. Essayez de retaper le nom d'utilisateur et le mot de passe (notez que les deux sont sensibles à la casse).

Si votre compte utilisateur n'a accès qu'à un seul dépôt, ce dépôt est ouvert pour vous lorsque vous vous connectez. Si vous avez accès à plusieurs dépôts, on vous demandera quel dépôt ouvrir (voir ci-dessous), sauf si vous avez choisi de toujours ouvrir un dépôt donné. Vous pouvez changer de dépôt à tout moment après vous être connecté (voir le <a href="#pied-de-page">pied de page</a>).

### Sélection du dépôt

Si votre compte utilisateur a accès à **plus d'un** dépôt **activé**, après vous être connecté avec succès, l'écran `Sélectionner un dépôt` s'affiche :

![Sélection du dépôt](images-fr/store_selection.png)

Cliquez sur un dépôt pour l'ouvrir immédiatement. Vous pouvez aussi utiliser les touches fléchées haut/bas pour mettre un dépôt en surbrillance, puis appuyer sur la touche `Entrée`.

Si vous avez accès à sept dépôts ou plus, il y a aussi un champ `Recherche par nom ou par code` en haut. Tapez une partie du nom ou du code d'un dépôt pour raccourcir la liste, puis cliquez sur le dépôt ou appuyez sur `Entrée`.

Votre dépôt par défaut et le dernier dépôt que vous avez utilisé sont affichés en haut de la liste, au-dessus de `Tous les dépots`, avec un badge pour les identifier :

- `Défaut` Il s'agit du dépôt désigné comme _dépôt par défaut_ pour l'<a href="https://docs.msupply.org.nz/admin:managing_users?s%5B%5D=default%20store#login_rights_tab">utilisateur dans mSupply</a>
- `Dernière utilisation` Le dépôt dans lequel cet utilisateur s'est connecté le plus récemment

#### Toujours utiliser ce dépot

Il s'agit de l'interrupteur en bas de l'écran :

- **Si vous laissez** `Toujours utiliser ce dépot` **désactivé**, le sélecteur de dépôt
  apparaîtra à nouveau lors de votre prochaine connexion, ce qui vous permet de choisir un dépôt à chaque fois

- **Si vous activez** `Toujours utiliser ce dépot` avant de sélectionner un dépôt, votre préférence
  pour ignorer le sélecteur est enregistrée pour **votre nom d'utilisateur**. La prochaine fois que vous vous
  connecterez avec ce même nom d'utilisateur, le sélecteur de dépôt sera ignoré automatiquement et vous
  entrerez directement dans le dépôt choisi ici.

Pour modifier le réglage `Toujours utiliser ce dépot` plus tard, cliquez sur le nom du dépôt dans le <a href="#pied-de-page">pied de page</a>. Le même interrupteur se trouve en bas de la fenêtre `Sélectionner un dépôt`.

<div class="note">La préférence est enregistrée <b>par nom d'utilisateur</b> sur l'appareil/le navigateur que vous utilisez. Si deux
personnes utilisent le même ordinateur avec des noms d'utilisateur différents, le choix de chacune est
mémorisé indépendamment – le fait qu'une personne active l'interrupteur n'affecte pas l'autre.</div>

## Naviguer dans Open mSupply

Le menu principal se trouve sur le côté gauche de l'écran. Sur un grand écran, il est ouvert par défaut et affiche le nom de chaque élément du menu. Sur un écran plus petit, il est fermé par défaut et n'affiche que les icônes. Sur un écran très étroit, le menu est masqué et vous l'ouvrez avec le bouton de menu dans l'en-tête de la page.

Pour ouvrir ou fermer le menu, cliquez sur le bouton fléché en haut à droite du menu, à côté du logo (affiché sous la forme `«` lorsque le menu est ouvert). Le menu reste ouvert ou fermé, même après avoir rechargé la page, jusqu'à ce que vous le changiez à nouveau. Cliquer sur le logo vous amène à la page `Accueil`.

Si le menu est fermé, survoler (ou toucher) une icône du menu affiche le nom de cet élément, ou la liste des pages de cette section, afin que vous puissiez en choisir une sans ouvrir tout le menu.

![Navigation principale](images-fr/main_nav.png)

Le menu est divisé en deux groupes. Le groupe du haut contient les domaines que vous utilisez au quotidien, comme `Accueil`, `Approvisionnement`, `Gestion des stocks`, `Distribution`, `Dispensaire`, `Chaîne du froid`, `Programmes` et `Rapports`. Le groupe du bas contient `Catalogue`, `Options`, `Paramètres` et `Aide`. Les éléments que vous voyez dépendent de vos permissions et de la configuration de votre dépôt. La synchronisation ne figure pas dans le menu : elle est affichée dans le <a href="#pied-de-page">pied de page</a>.

Sur certains écrans, vous verrez que l'en-tête affiche un titre, tel que `Commandes internes` dans l'exemple ci-dessus. Cliquer sur une commande spécifique modifie ensuite ce titre en `Commandes internes / [le numéro de commande]`. Vous pouvez cliquer sur la partie `Commandes internes` pour revenir à la liste – ou utiliser la navigation principale à gauche.

### Raccourcis clavier

Des raccourcis clavier sont utilisés tout au long d'Open mSupply. Plutôt que de tous les mémoriser, pour commencer, il vous suffit de vous souvenir de la combinaison `control (ctrl)`+`k` (Windows et Linux) ou `cmd (⌘)`+`k` (Mac)

Cela fera apparaître la fenêtre de commandes, quelle que soit la page sur laquelle vous vous trouvez :

![Fenêtre de commandes](images-fr/cmd_k.png)

Elle liste les commandes qui vous sont disponibles, comme `Aller à : Afficher stock` pour ouvrir cette page. Lorsqu'une commande a aussi un raccourci clavier, le raccourci est affiché entre parenthèses après son nom. Par exemple, appuyer sur `Alt+D` (ou `Option+D` sur un Mac) sur votre clavier vous amènera à la page `Accueil` (sauf si vous êtes en train de saisir du texte dans un champ !).

Vous pouvez cliquer sur un élément de la liste avec votre souris, ou commencer à taper pour rechercher parmi les commandes disponibles. La recherche trouve aussi les correspondances approchées. Dans l'exemple ci-dessous, taper `sto` liste `Aller à : Afficher stock` et `Allez à : Mouvement de stock` :

![Fenêtre de commandes filtrée](images-fr/cmd_k_filtered.png)

Vous pouvez ensuite utiliser les touches fléchées du clavier pour vous déplacer vers le haut et vers le bas de la liste et appuyer sur `Entrée` sur la ligne en surbrillance.

Il existe également divers endroits où des raccourcis clavier spécifiques sont disponibles. Un exemple est le contrôle à onglets utilisé à la fois dans les inventaires et les livraisons entrantes. Ici, vous pouvez utiliser `control`+`1` pour accéder au premier onglet (Quantités) ou `control`+`2` pour le second onglet (Tarification), etc. Si vous appuyez sur `+` sur votre clavier, vous pouvez ajouter un nouveau lot.

![Onglets d'une livraison entrante](images-fr/is_edit_keyboard_shortcuts.png)

#### Découvrir les raccourcis au fil de l'eau

Vous n'avez pas besoin d'ouvrir la fenêtre des raccourcis pour savoir quels raccourcis s'appliquent à l'écran sur lequel vous vous trouvez. Maintenez enfoncée la touche `Control (Ctrl)` ou `Alt` (`Option (⌥)` sur un Mac) et un petit badge apparaît à côté de chaque bouton qui a un raccourci clavier, indiquant la combinaison de touches qui l'active – par exemple `Alt+N` pour ajouter un nouvel enregistrement, `Alt+S` pour enregistrer ou `Escape` pour annuler.

Relâchez la touche et les badges disparaissent. C'est un moyen rapide d'apprendre les raccourcis des boutons que vous avez sous les yeux.

![Indicateurs de raccourcis clavier](images-fr/shortcut-indicators.png)

#### Se déplacer dans les tableaux avec le clavier

Les listes et les tableaux d'Open mSupply peuvent être parcourus sans la souris :

- Utilisez les touches fléchées `↓` et `↑` pour déplacer la surbrillance vers le bas et vers le haut des lignes. La ligne en surbrillance est affichée avec un fond ombré.
- Appuyez sur `Entrée` pour ouvrir la ligne en surbrillance – comme si vous cliquiez dessus.

## Pied de page

Le bas de l'écran contient des informations utiles et s'affiche sur chaque écran. À gauche se trouvent le dépôt actuel et l'utilisateur actuel. À droite se trouve l'état de la synchronisation, par exemple le nombre d'enregistrements en attente de synchronisation. Cliquez sur l'état de la synchronisation pour lancer une synchronisation immédiatement, ou cliquez sur la flèche tout à droite (`Détails de synchronisation`) pour voir les détails de la synchronisation. Sur un serveur central, le pied de page est orange et affiche aussi un marqueur `Serveur central` (voir [Serveur central Open mSupply](/docs/getting-started/central-server/)).

![Pied de page](images-fr/footer.png)

Certains utilisateurs ont accès à plus d'un dépôt. Pour changer le dépôt actuellement sélectionné, cliquez simplement sur le nom du dépôt dans le pied de page. Cela ouvre la fenêtre `Sélectionner un dépôt` :

![Fenêtre de sélection du dépôt affichant la liste des dépôts disponibles](images-fr/store_switcher.png)

Le dépôt actuel se trouve en haut de la liste, marqué `Actuel`. Cliquez sur un autre dépôt pour l'ouvrir, ou cliquez sur `Annuler` pour fermer la fenêtre sans changer de dépôt. Le nom du dépôt dans le pied de page sera mis à jour et, à partir de maintenant, toutes les actions seront effectuées dans le dépôt nouvellement sélectionné. Vous pouvez aussi activer ou désactiver l'interrupteur `Toujours utiliser ce dépot` ici (voir [Sélection du dépôt](#selection-du-depot)).

Vous pouvez consulter les informations de votre utilisateur en cliquant sur votre nom d'utilisateur :

![Bouton de l'utilisateur](images-fr/admin_button.png)

Cela affiche votre nom, votre nom d'utilisateur et votre adresse e-mail. Vous pouvez aussi vous déconnecter d'ici en cliquant sur `Se déconnecter`. Une confirmation vous sera demandée avant que vous ne soyez déconnecté.

![Fenêtre de l'utilisateur](images-fr/user_modal.png)

Pour sélectionner une autre langue, allez dans `Paramètres` dans le menu principal, ouvrez la section `Paramètres d'affichage` et cliquez sur la langue actuelle à côté de `Langues`. Choisissez une langue dans la liste. Le changement s'applique immédiatement, sans avoir besoin d'enregistrer. Les langues qui se lisent de droite à gauche sont marquées `RTL`. Vous pouvez aussi choisir la langue sur la page de connexion.

![Sélection de la langue](images-fr/footer_select_language.png)

Vous pouvez aussi [consulter et modifier les propriétés de votre dépôt](/fr/docs/manage/facilities/#modifier-les-proprietes-de-votre-depot) depuis la fenêtre `Sélectionner un dépôt`. Cliquez sur le nom du dépôt dans le pied de page, puis cliquez sur `Modifier ce magasin` en haut de la fenêtre :

![Pied de page : modifier le dépôt](images-fr/footer_store_edit.png)

## Aide !

Si vous rencontrez des difficultés lors de l'utilisation du site, cliquez sur l'élément de menu `Aide`, en bas du menu principal.

![Aide](images-fr/help_nav.png)

Utilisez la page [Aide](/docs/help/help) pour accéder au guide d'utilisation d'Open mSupply (où vous vous trouvez actuellement !). La page Aide vous permet également de nous faire part de vos commentaires ou de nous envoyer vos demandes d'assistance.
