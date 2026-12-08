+++
title = "Configuration"
description = "Propriétés de configuration du système"
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La section des paramètres de configuration vous permet de configurer des données personnalisées pour le système. Elle n'est disponible que sur le [serveur central Open mSupply](/docs/getting-started/central-server).

## Affichage des paramètres de configuration

Pour afficher les paramètres de configuration, accédez à `Paramètres` dans la section inférieure du panneau de navigation :

![Paramètres : navigation](../images/admin_nav_fr.png)

Si vous êtes sur le serveur central Open mSupply et que vous disposez de la permission `Accès à l'administration du serveur` (`Access server administration`), vous verrez cette liste de sections de paramètres, dont `Configuration` et `Health Supply Hub` :

![Paramètres : sections repliées](images-fr/settings_collapsed_central.png)

Cliquez sur la section `Configuration` pour commencer.

## Configuration du dépôt

#### Initialiser le module GAPS

Pour fonctionner pleinement, le [module GAPS](/docs/coldchain/gaps) nécessite un certain nombre de modifications de configuration et l'ajout d'enregistrements de données dans le système. Pour faciliter ce processus, toutes les étapes de configuration générale nécessaires ont été automatisées pour vous.

Pour ajouter les modifications de configuration GAPS, cliquez simplement sur le bouton `Initialiser` à côté de `Initialiser les propriétés des dépôts pour GAPS`, comme illustré ci-dessous. La ligne `Initialiser les propriétés pour les prévisions basées sur la population` fonctionne de la même manière pour les propriétés de prévision :

![GAPS : non initialisé](images/gaps_unconfigured.png)

Une fois la configuration effectuée, le bouton affiche `Réinitialiser`. Il reste actif, vous pouvez donc le relancer à tout moment :

![GAPS : initialisé](images-fr/gaps_configured.png)

Pour modifier les propriétés du dépôt auquel vous êtes actuellement connecté, cliquez sur le nom de votre dépôt dans le pied de page de l'application pour ouvrir le sélecteur de dépôt, puis cliquez sur `Modifier ce magasin` :

![Modification des propriétés du dépôt](/docs/manage/facilities/images/footer_store_edit.png)

Une nouvelle fenêtre s'ouvre, dans laquelle vous pouvez [consulter et modifier les propriétés de votre dépôt](/fr/docs/manage/facilities/#modifier-les-proprietes-de-votre-depot).

Cette fenêtre contient un certain nombre de champs de propriétés. Si ce n'est pas le cas, il se peut qu'il y ait un problème de configuration : veuillez contacter le support pour qu'il examine la situation.

<div class='tip'>
Pour utiliser les traductions françaises des propriétés GAPS, passez la langue du site en français avant de lancer l'initialisation. Vous pouvez également réinitialiser, ce qui vous permet de changer de langue si ces propriétés sont déjà configurées.
</div>

<div class='note'>
La configuration GAPS est une opération à sens unique qui ne peut pas être annulée ! Assurez-vous de vouloir utiliser le module GAPS avant de lancer l'initialisation.
</div>

#### Propriété Niveau d'approvisionnement

La propriété de niveau d'approvisionnement peut être attribuée à un dépôt pour indiquer sa position dans la hiérarchie de la chaîne d'approvisionnement (par exemple central, régional, établissement, etc.).
Sur cette page, vous pouvez définir le nombre et le nom des niveaux disponibles.

Pour configurer les niveaux d'approvisionnement, cliquez sur le bouton de modification :

![Niveau d'approvisionnement : bouton Modifier](images-fr/supply_level.png)

Une fenêtre s'ouvre, dans laquelle vous pouvez gérer les niveaux d'approvisionnement. Saisissez un nom dans la zone en bas et cliquez sur le bouton d'ajout (+) pour ajouter un niveau. Si un niveau d'approvisionnement est déjà attribué à un dépôt, il est marqué `(en cours d'utilisation)` et son bouton de suppression est désactivé. Cliquez sur `Sauvegarder` pour enregistrer vos modifications, ou sur `Annuler` pour les abandonner.

![Niveau d'approvisionnement : fenêtre](images-fr/supply_level_configuration.png)

Pour attribuer un niveau d'approvisionnement à un dépôt, vous pouvez :

- Aller dans <a href="/docs/manage/facilities/">Options > Dépôts</a> et modifier un dépôt
- Cliquer sur le nom de votre dépôt dans le pied de page de l'application, puis sur `Modifier ce magasin`, pour modifier le dépôt auquel vous êtes connecté

Sélectionnez ensuite le niveau d'approvisionnement approprié dans la liste déroulante :

![Niveau d'approvisionnement : propriétés du dépôt](images-fr/supply_level_store_properties.png)

Cliquez sur le bouton `Sauvegarder` pour enregistrer vos modifications.
Si la propriété Niveau d'approvisionnement n'est pas disponible, la modification des propriétés (étape 1 ci-dessus) créera la propriété nécessaire. N'oubliez pas de synchroniser votre site distant après la modification !

<div class="tip">Si vous utilisez le plugin Congo, le niveau d'approvisionnement sélectionné sera synchronisé avec la propriété catégorie 5 du dépôt</div>

## Préférences du dépôt

Open mSupply utilise certaines des [préférences de dépôt](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) du serveur central mSupply.

Voici la liste des préférences actuellement utilisées. Les noms sont ceux affichés dans mSupply en français ; lorsqu'une préférence n'a pas de libellé français dans mSupply, le libellé anglais est conservé :

| Préférence                                                                      | Utilisée par                                                                                                          |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Peut lier manuellement une réquisition à une facture fournisseur                               | [Livraisons entrantes](/docs/replenishment/inbound-shipments/)                                                        |
| Modifier la quantité prescrite sur une ordonnance                                        | [Délivrance](/docs/dispensary/dispensing/)                                                                            |
| Période des articles en voie d'expirer                                                           | Utilisée pour certains [rapports](/docs/getting-started/reports/)                                                     |
| Include requisitions from this store in suppliers' remote authorisation process | Utilisée dans les [commandes internes](/docs/replenishment/internal-orders/) si le module d'autorisation à distance est utilisé |
| Garder les lignes de réquisitions avec une quantité demandée de 0 lors de la finalisation                 | [Réquisitions](/docs/distribution/requisitions/)                                                                      |
| Période de référence consom. mensuelle                                            | Utilisée pour certains [rapports](/docs/getting-started/reports/)                                                     |
| Délai de livraison en mois                                                                | Utilisée pour certains [rapports](/docs/getting-started/reports/)                                                     |
| Open mSupply: Utiliises le module Programme                                               | Si vous utilisez les [programmes patients](/docs/programs/patient-programs/)                                          |
| Configurer emballage en unité pour tous les articles visibles de ce dépôt.                             | Active la fonctionnalité de conditionnement à l'unité lors de la réception de stock                                   |
| Show extra fields in requisition                                                | Affiche des champs supplémentaires pour les commandes internes et les réquisitions                                    |
| Stocktake frequency                                                             | Utilisée pour certains [rapports](/docs/getting-started/reports/)                                                     |
| Dépôt: Capable d'émettre en devises étrangères                                        | Si vous utilisez plusieurs devises, ce paramètre est utilisé à plusieurs endroits                                     |
| Seuil du sur-stockage                                                         | Utilisée pour certains [rapports](/docs/getting-started/reports/)                                                     |
| Seuil du sous-stockage                                                        | Utilisée pour certains [rapports](/docs/getting-started/reports/)                                                     |
| Utiliser la consomation & le stock des clients dans les commandes internes                      | [Commandes internes](/docs/replenishment/internal-orders/)                                                            |
| Utiliser autorisation distante pour les réponses aux réquisitions                              | Si vous utilisez l'autorisation pour les [réquisitions](/docs/distribution/requisitions/)                             |
| mobile: Utilise le module de vaccin                                                     | [Chaîne du froid](/fr/docs/coldchain/introduction/#configuration)                                                        |
