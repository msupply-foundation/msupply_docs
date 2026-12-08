+++
title = "Scan de codes-barres"
description = "Ajouter du stock à une livraison sortante avec un lecteur de codes-barres."
date = 2023-05-03T18:20:00+00:00
updated = 2026-12-08T18:20:00+00:00
draft = false
weight = 111
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

## Ajouter des articles avec un lecteur de codes-barres

Si vous utilisez l'application de bureau ou l'application Android, vous pouvez scanner des articles pour les ajouter à la livraison sortante. Open mSupply prend en charge plusieurs types de lecteurs :

- **Les lecteurs de codes-barres USB** (application de bureau) : les lecteurs en mode HID et en mode clavier sont pris en charge. Nous recommandons le mode HID, que nous avons trouvé plus fiable. Nous utilisons des lecteurs USB Zebra (DS-22). Tout lecteur de codes-barres portatif devrait fonctionner, mais nous devrons peut-être faire une mise à jour pour prendre en charge d'autres modèles : si vous avez un autre modèle, n'hésitez pas à nous contacter.
- **L'appareil photo Android** (tablettes Android) : voir [Utiliser l'appareil photo Android pour scanner les codes-barres](#utiliser-l-appareil-photo-android-pour-scanner-les-codes-barres) ci-dessous
- **Les lecteurs intégrés des appareils Android Honeywell** : si Open mSupply fonctionne sur un appareil Honeywell équipé d'un lecteur intégré, celui-ci est détecté automatiquement et utilisé à la place de l'appareil photo

Nous vous recommandons de régler le lecteur en mode « scan continu » s'il le permet, afin de pouvoir scanner plusieurs articles à la suite sans redémarrer le lecteur.

<div class="conseil">Un lecteur USB doit être appairé une première fois avant de pouvoir être utilisé. Cela se fait depuis <strong>Paramètres &gt; Appareils</strong>. Voir <a href="/fr/docs/settings/devices/#scanners-de-codes-barres">Paramètres des appareils</a> pour savoir comment appairer un lecteur.</div>

## Utiliser l'appareil photo Android pour scanner les codes-barres

Si vous gérez votre dépôt avec une tablette Android, vous n'avez pas besoin d'un lecteur USB Zebra ni d'aucun autre lecteur. Vous pouvez utiliser l'appareil photo intégré pour scanner le code-barres.

Dans les paramètres de l'application Open mSupply, vérifiez qu'Open mSupply a l'autorisation d'utiliser l'appareil photo.

![Donner à Open mSupply l'autorisation d'utiliser l'appareil photo](images/App_camera_Permission_controller.jpg)

Les lecteurs prennent en charge les codes-barres 1D et 2D, et peuvent extraire les informations d'un code-barres GS1 afin de lire le code GTIN-14, le numéro de lot et la date d'expiration.
Par exemple, les codes-barres peuvent ressembler à ceci :

![Code-barres GS1 128](images/GS1-128.png)
![Code-barres GS1 QR](images/GS1-QR.png)

### Associer un code-barres à du stock

Il peut arriver que votre stock n'ait pas de code-barres alors qu'un code GTIN-14 approprié existe déjà. Dans ce cas, vous pouvez afficher le stock et lui associer le code-barres manquant, soit avec la tablette Android (appareil photo intégré), soit avec l'exécutable Windows (lecteur matériel).

Dans Open mSupply :

- Allez dans la section `Gestion des stocks` et dépliez-la
- Cliquez sur `Stocks`
- Affichez le détail d'une ligne de stock
- Avec un lecteur, scannez simplement le code-barres pendant que la ligne de stock est ouverte. Sur une tablette Android, appuyez sur le bouton `Scanner` à côté du champ `Code-barre` et scannez le code-barres avec l'appareil photo
- Vérifiez que le champ `Code-barre` contient maintenant le code. Si le code-barres contient aussi un numéro de lot ou une date d'expiration, ces champs sont également remplis
- Cliquez sur `Sauvegarder`

![Détail de la ligne de stock, avec le champ Code-barre mis en évidence](images-fr/view_stock_adding_barcode.jpg)

### Livrer du stock à l'aide du code-barres

Pour commencer, ouvrez la livraison sortante. Si son statut est `Créé`, `Alloué` ou `Prélevé`, vous pouvez scanner des articles :

- **Avec un lecteur matériel** (USB ou lecteur Honeywell intégré), vous n'avez rien à lancer : le lecteur est toujours à l'écoute tant que la livraison est ouverte, et l'état `Scanner prêt` s'affiche en haut de l'écran.
- **Avec l'appareil photo Android**, appuyez sur le bouton `Scanner` chaque fois que vous voulez scanner un code-barres.

![Bouton Scanner](images-fr/os_scan_button.png)

### Ajouter des articles

Chaque fois que le lecteur détecte un code-barres, la fenêtre `Ajouter un article` s'affiche. Si le code-barres scanné correspond à un article de votre base de données, cet article est automatiquement sélectionné. S'il n'y a aucune correspondance, la liste déroulante habituelle s'affiche pour vous permettre de sélectionner un article.

De plus, si le code-barres scanné contient des informations de lot et qu'une correspondance existe dans votre base de données, toutes les autres lignes de lot sont désactivées et le focus est placé sur la ligne correspondante.

![Ajouter des articles en les scannant](images-fr/add-item-by-barcode.png)

Après avoir saisi une quantité pour l'article, cliquez sur `Sauvegarder` comme d'habitude.

Si le code-barres scanné ne correspond à aucun article de votre base de données, il est enregistré pour l'article sélectionné dans la fenêtre `Ajouter un article`. Ainsi, la prochaine fois que cet article sera scanné, il sera correctement reconnu.

Un lecteur matériel continue d'accepter des codes-barres tant que la livraison est ouverte : vous pouvez donc continuer à scanner des articles et à saisir leur quantité jusqu'à ce que tous les articles soient ajoutés.
