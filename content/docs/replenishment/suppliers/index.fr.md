+++
title = "Fournisseurs"
description = "Gérer vos fournisseurs"
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 60
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "Consulter et gérer vos fournisseurs"
toc = true
top = false
+++

Dans mSupply, un fournisseur est une entité qui envoie du stock à votre dépôt.

<div class="omsupdate">
Pour le moment, vous pouvez uniquement consulter vos fournisseurs et leurs détails. À l'avenir, vous pourrez créer et modifier vos fournisseurs (à condition d'en avoir l'autorisation !).
</div>

## Consulter les fournisseurs

Pour consulter les fournisseurs de votre dépôt, allez dans `Réapprovisionnement` > `Fournisseurs` dans le panneau de navigation :

![Navigation fournisseurs](images-fr/sup_gotosup.png)

Une liste de vos fournisseurs apparaît, avec le `Code` et le `Nom` de chaque fournisseur. Saisissez du texte dans le filtre `Rechercher` pour trouver un fournisseur par code ou par nom. Le nombre de fournisseurs est affiché en haut à droite de la liste.

![Liste des fournisseurs](images-fr/sup_suplist.png)

## Consulter les détails d'un fournisseur

Pour voir les détails d'un fournisseur, appuyez simplement sur son nom. La page du fournisseur s'ouvre, avec les onglets suivants : `Détails`, `Champs personnalisés`, `Commandes d'achat`, `Offres` et `Contacts`. Les onglets `Commandes d'achat` et `Offres` ne sont pas affichés pour les fournisseurs qui sont d'autres dépôts. L'onglet `Offres` n'est affiché que sur le serveur central, aux utilisateurs autorisés à consulter les appels d'offres et les offres.

L'onglet `Détails` affiche les informations suivantes. Un tiret (–) s'affiche pour un champ sans valeur.

![Détails du fournisseur](images-fr/sup_supdetails.png)

- **Code** : code assigné à ce fournisseur dans mSupply
- **Code de facturation** : généralement la même valeur que le code, mais peut être utile lors du travail avec votre système comptable d'avoir un code différent pour ce fournisseur
- **Commentaire** : commentaire sur ce fournisseur
- **Téléphone** : numéro de téléphone du fournisseur
- **Code HSH** et **Nom HSH** : le code et le nom HSH du fournisseur, s'ils sont renseignés
- **E-mail** : adresse e-mail du fournisseur
- **Date de création** : date à laquelle le fournisseur a été créé dans mSupply
- **Fabricant** : `Oui` si le fournisseur est également un fabricant
- **Donateur** : `Oui` si le fournisseur est également un donateur
- **En attente** : si la valeur est `Oui`, vous ne pourrez pas créer de nouvelles transactions pour ce fournisseur
- **Devise** : la devise utilisée par le fournisseur
- **Marge** et **Facteur de fret** : les conditions commerciales du fournisseur, telles que définies dans mSupply
- **Adresse ligne 1** et **Adresse ligne 2** : adresse du fournisseur
- **Pays** : pays du fournisseur
- **Site web** : site web du fournisseur
