+++
title = "Lecture de codes-barres"
description = "Ajouter du stock à une livraison entrante avec un lecteur de codes-barres."
date = 2026-06-08
updated = 2026-06-08
draft = false
weight = 6
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

## Ajouter des articles avec un lecteur de codes-barres

Lorsque vous recevez du stock, vous pouvez scanner le code-barres de chaque produit pour l'ajouter à la livraison entrante au lieu de rechercher l'article à la main. C'est souvent plus rapide et cela aide à éviter les erreurs, car l'article, le lot, la date d'expiration et la taille de conditionnement peuvent être lus directement à partir du code-barres.

Vous pouvez scanner avec un lecteur USB (application de bureau), l'appareil photo d'une tablette Android, ou le lecteur intégré d'un appareil Android Honeywell. Open mSupply lit les codes-barres 1D et 2D, et peut analyser un code-barres GS1 pour en extraire le code GTIN-14, le numéro de lot et la date d'expiration.

<div class="tip">Le matériel de lecture doit être configuré avant de pouvoir être utilisé. Consultez <a href="/docs/settings/devices/#barcode-scanners">Paramètres des appareils</a> pour savoir comment détecter et connecter un lecteur USB, et la page <a href="/docs/distribution/outbound-shipments/barcode-scanning/">Lecture de codes-barres des livraisons sortantes</a> pour savoir comment utiliser l'appareil photo Android et à quoi ressemblent les codes-barres GS1.</div>

## Scanner du stock dans une livraison entrante

Pour commencer, ouvrez la livraison entrante. Tant que la livraison peut encore être modifiée, un lecteur matériel connecté (un lecteur USB ou un appareil Honeywell) est en permanence à l'écoute, et `Scanner prêt` est affiché à la fin des champs de l'en-tête : il suffit de scanner un produit. Il n'y a rien à démarrer ni à arrêter.

Sur une tablette Android, utilisez le bouton `Scanner` en haut à droite de l'écran pour scanner avec l'appareil photo. Chaque appui scanne un code-barres.

Sur un téléphone ou un autre petit écran, le bouton `Scanner` est le principal moyen d'ajouter des articles : la modification ligne par ligne n'est pas disponible.

### Scanner un produit

Chaque fois qu'un code-barres est détecté, la fenêtre `Scanner un article` s'ouvre, pré-remplie avec les informations que le lecteur a pu lire :

- **Article** - si le code-barres scanné correspond à un article de votre base de données, l'article est sélectionné automatiquement. S'il n'y a pas de correspondance, la recherche d'article habituelle s'affiche pour que vous puissiez choisir le bon article.
- **Lot**, **Date d'expiration** et **Date de fabrication** - remplis à partir du code-barres s'il s'agit d'un code-barres GS1 qui les contient
- **Unités / Cond.** - repris de l'association du code-barres s'il en existe une, sinon de la taille de conditionnement par défaut de l'article. Lorsqu'une taille de conditionnement est déjà liée à ce code-barres, elle ne peut pas être modifiée ici.
- **Quantité** (libellé `Sélectionner la quantité`) - saisissez le nombre de conditionnements reçus

Un message en haut de la fenêtre vous indique ce qui a été trouvé :

- Si le code-barres est déjà lié à un article, vous verrez si le lot scanné correspond à une ligne existante de la livraison (et combien de conditionnements y figurent déjà) ou si une nouvelle ligne sera créée
- Si un GTIN a été lu mais n'est encore lié à aucun article, un avertissement s'affiche. Sélectionnez le bon article et le code-barres sera enregistré pour celui-ci, de sorte que la **prochaine** fois que vous scannerez ce produit, il sera reconnu automatiquement

Lorsque les détails vous conviennent, cliquez sur `OK` pour enregistrer la ligne. Si le lot scanné existe déjà sur la livraison, la quantité saisie est **ajoutée** à cette ligne ; sinon, une nouvelle ligne est créée.

### Scanner plusieurs produits à la suite

Si votre lecteur prend en charge la lecture continue, comme l'appareil Honeywell, vous pouvez scanner un produit après l'autre sans fermer la fenêtre. Lorsque vous scannez un nouveau produit alors que la fenêtre `Scanner un article` est encore ouverte, Open mSupply enregistre automatiquement la ligne en cours et réinitialise la fenêtre, prête pour le scan suivant.

Pour que cela fonctionne, la ligne en cours doit avoir un article sélectionné et une quantité supérieure à zéro. S'il manque l'un ou l'autre, un message d'erreur s'affiche et le nouveau scan est ignoré jusqu'à ce que vous complétiez la ligne.

### Associer un code-barres à du stock

Si vous scannez un produit dont le code GTIN-14 n'est pas encore connu d'Open mSupply, sélectionnez simplement l'article correspondant dans la fenêtre `Scanner un article`. Le code-barres (et sa taille de conditionnement) est alors enregistré pour cet article, de sorte que les scans suivants du même produit sont reconnus automatiquement. Au fil du temps, cela constitue votre catalogue de codes-barres sans travail supplémentaire.
