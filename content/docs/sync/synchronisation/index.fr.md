+++
title = "À propos de la synchronisation"
description = "Configurer les paramètres de synchronisation du serveur"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 81
sort_by = "weight"
template = "docs/page.html"

[extra]
lead = "La synchronisation est le terme que nous utilisons pour désigner le processus de transfert de données entre votre serveur et le serveur central. Cette page explique comment consulter l'état actuel et comment lancer manuellement la synchronisation."
toc = true
top = false
+++

## Affichage de l'état de synchronisation

Pour avoir un aperçu rapide de l'état de synchronisation, regardez l'état de synchronisation à l'extrémité droite du pied de page de l'application. Il décrit l'état actuel en toutes lettres, par exemple `Synchronisé` avec le temps écoulé depuis la fin de la dernière synchronisation, ou le nombre d'enregistrements en attente d'envoi :

![État de synchronisation](images-fr/sync_badge_normal_full.png)

<div class="note">Le nombre d'enregistrements en attente n'est affiché que s'il atteint le seuil configuré. Consultez la section des <a href="/docs/manage/global-preferences/">préférences globales</a> pour plus d'informations sur le paramètre `Nombre maximum d'enregistrements synchronisés à afficher`.</div>

L'état change pour vous signaler qu'une intervention est nécessaire :

- `Synchronisation…` : une synchronisation est en cours
- `Aucune connexion` : la dernière synchronisation n'a pas pu joindre le serveur central, ce qui signifie généralement un problème de connexion internet. L'état est grisé et affiche une icône Wi-Fi barrée
- `Avertissement de synchronisation` : aucune synchronisation n'a réussi depuis plus longtemps que le seuil d'avertissement. Un triangle d'avertissement est affiché
- `Erreur de synchronisation` : la dernière synchronisation a échoué, ou aucune synchronisation n'a réussi depuis plus longtemps que le seuil d'erreur. L'état est affiché en rouge, avec un cercle barré
- `Synchronisation en pause`, `Mode maintenance` ou `Synchronisation du serveur central en pause` : la synchronisation a été suspendue par un administrateur, soit sur ce serveur, soit sur le serveur central. Consultez la page [Paramètres](/fr/docs/settings/synchronisation/#suspendre-la-synchronisation) pour plus de détails

Les états d'avertissement, d'erreur, de connexion et de pause indiquent également la date de la dernière synchronisation réussie.

Pour plus de détails sur l'état de synchronisation, cliquez sur le bouton de détails (la double flèche) à droite de l'état de synchronisation dans le pied de page :

![Synchronisation : pied de page](images-fr/sync_nav.png)

La fenêtre affiche le nombre d'enregistrements en attente d'envoi vers les serveurs centraux et l'heure de la dernière synchronisation. Vous pouvez aussi l'ouvrir en appuyant sur CTRL+K (CMD+K sur Mac) pour ouvrir la palette de commandes, puis en choisissant `Détails de synchronisation`.

![Synchronisation : état](images-fr/sync_status.png)

Depuis la version 2.0.0, votre serveur Open mSupply se synchronise en réalité avec deux serveurs centraux ! Les étapes `Envoyer V6` et `Récupérer V6` transfèrent les données vers et depuis le serveur central Open mSupply, dont vous pouvez en savoir plus [ici](../../getting-started/central-server). Les étapes `Envoyer`, `Récupérer (Central)` et `Récupérer (Remote)` se synchronisent avec un serveur central mSupply, et l'étape `Intégrer` ajoute les enregistrements reçus à vos données. Le serveur central Open mSupply lui-même n'a pas d'étapes `Envoyer V6` et `Récupérer V6`, comme illustré ci-dessus.

Le bouton `Paramètres` vous amène à la page `Paramètres`, où vous pouvez consulter les paramètres de synchronisation.

Pour fermer la fenêtre, vous pouvez appuyer sur `Échap` sur votre clavier, cliquer sur `Annuler` ou cliquer sur le bouton de fermeture en haut à droite :

![Synchronisation : fermer la fenêtre](images-fr/sync_status_close.png)

## Synchronisation manuelle

Vous pouvez lancer la synchronisation immédiatement plutôt que d'attendre l'heure programmée (rappelez-vous, l'intervalle de synchronisation est configuré dans la section Paramètres > Synchronisation, voir la page [Paramètres](/docs/settings/synchronisation/) pour plus de détails).

Le moyen le plus rapide consiste à cliquer sur le texte de l'état de synchronisation dans le pied de page, ou à appuyer sur ALT+SHIFT+S (OPT+SHIFT+S sur Mac). L'icône de synchronisation tourne et l'état affiche `Synchronisation…` jusqu'à la fin de la synchronisation.

Vous pouvez aussi lancer la synchronisation depuis la fenêtre de synchronisation, en cliquant sur le bouton `Synchroniser maintenant`. La progression est alors indiquée par les icônes d'étapes, qui changent pour montrer l'étape en cours. Par exemple, dans l'image ci-dessous, vous verrez que l'étape `Envoyer` est active.

![Synchronisation manuelle](images/sync_in_progress.png)

Vous remarquerez les totaux sous les étapes `Envoyer V6` et `Envoyer` : il s'agit du nombre de modifications à _traiter_ par chaque étape.

Les enregistrements seront ensuite envoyés _soit_ vers le serveur central Open mSupply (V6), soit vers le serveur central mSupply, mais ils doivent être traités avant de savoir où aller !

Ainsi, dans l'exemple ci-dessus, 4 enregistrements de synchronisation sont envoyés au total, et non 8.

Si des erreurs surviennent pendant la synchronisation, vous les verrez également sur cet écran.

![Erreur de synchronisation](images/sync_error.png)

Pour afficher des détails supplémentaires, cliquez sur `Plus d'informations` :

![Détail de l'erreur de synchronisation](images/sync_error_detail.png)

## Détails du serveur

En haut à droite de la page `Paramètres` s'affichent l'URL du serveur actuel (`Serveur`), un code QR, ainsi que les versions de l'interface et du serveur (`Version`). Le code contient l'URL du serveur et peut être utilisé pour configurer facilement [mSupply Chaîne du froid](/coldchain/introduction/) lors de la synchronisation avec Open mSupply.

![Paramètres : détails du serveur](images-fr/settings_page.png)

Si vous avez des difficultés à scanner le code, vous pouvez cliquer (ou appuyer, sur une tablette) sur le code pour en afficher une version plus grande.

![Code QR agrandi](images-fr/qr_expanded.png)
