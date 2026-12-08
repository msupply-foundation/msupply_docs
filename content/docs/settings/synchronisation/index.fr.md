+++
title = "Synchronisation"
description = "Configurer les paramètres de synchronisation du serveur"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 6
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "La synchronisation est le terme que nous utilisons pour désigner le processus de transfert de données entre votre serveur et le serveur central. Cette page explique comment consulter et gérer les paramètres, consulter l'état actuel et lancer manuellement la synchronisation."
toc = true
top = false
+++

## Voir les paramètres de synchronisation

Pour accéder aux paramètres de synchronisation, allez dans `Paramètres` dans la partie inférieure du panneau de navigation :

![Paramètres : navigation](../images/admin_nav_fr.png)

Vous verrez la section `Synchronisation` sous les paramètres d'affichage. Cliquez dessus pour afficher les options.

<div class="note">Vous devez disposer de la permission <code>Accès à l'administration du serveur</code> (<code>Access server administration</code>), comme indiqué sur la page <a href="../permissions/">Permissions</a></div>

![Paramètres : synchronisation](images-fr/administration.png)

## Modifier les paramètres

Soyez très prudent lors de la mise à jour de ces paramètres ! Ils contrôlent la façon dont le serveur se connecte au serveur central et n'ont généralement pas besoin d'être modifiés. Si vous apportez des modifications sans consulter l'administrateur du serveur central, il est très probable que vous interrompiez la synchronisation.

Les paramètres de connexion sont `URL Serveur central`, `Nom du site de synchronisation`, `Mot de passe du site de synchronisation` et `Intervalle de synchronisation (secondes)`, qui définit la fréquence de la synchronisation. Le champ `Mot de passe du site de synchronisation` est toujours vide à l'ouverture de la section : vous devrez donc le saisir à nouveau à chaque sauvegarde. Cliquez sur `Sauvegarder` pour enregistrer vos modifications : le serveur vérifie qu'il peut se connecter au serveur central avec les nouvelles informations avant de les enregistrer.

Cliquez sur `Afficher les options avancées` pour voir le paramètre `Taille du lot de synchronisation` : le nombre d'enregistrements envoyés dans chaque requête de synchronisation. Laissez-le vide pour utiliser la valeur par défaut du serveur. Des valeurs plus faibles peuvent être utiles sur les connexions à faible bande passante.

## Suspendre la synchronisation

Activez l'interrupteur `Suspendre la synchronisation` pour arrêter la synchronisation, qu'elle soit programmée ou lancée manuellement. L'interrupteur prend effet immédiatement, sans avoir à cliquer sur `Sauvegarder`. Tant que la synchronisation est suspendue, l'état de synchronisation dans le pied de page affiche `Synchronisation en pause`. Désactivez l'interrupteur pour reprendre la synchronisation.

Sur le serveur central Open mSupply, trois interrupteurs supplémentaires sont disponibles :

- `Mode maintenance` : suspend à la fois la synchronisation de ce serveur, l'API de synchronisation et les processeurs, et déconnecte tous les utilisateurs qui ne sont pas administrateurs du serveur. Il sert à intégrer une synchronisation volumineuse depuis l'ancien serveur central mSupply. Il ne peut pas être désactivé tant que des enregistrements sont encore en attente d'intégration
- `Suspendre l'API de synchronisation` : refuse la synchronisation des sites distants pendant la maintenance du serveur central. Les sites distants indiquent que la synchronisation du serveur central est en pause, et reprennent d'eux-mêmes dès que cet interrupteur est désactivé
- `Suspendre les processeurs` : arrête les transferts et les autres traitements en arrière-plan sur ce serveur. Les tâches qui arrivent pendant la pause sont traitées à la reprise des processeurs

Survolez l'icône d'information à côté de chaque interrupteur pour plus de détails.
