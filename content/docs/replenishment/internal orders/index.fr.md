+++
title = "Commandes Internes"
description = "Demander du stock à vos fournisseurs."
date = 2022-03-19
updated = 2022-03-19
draft = false
weight = 42
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

Les Commandes Internes portent plusieurs autres noms selon les pays ou les systèmes :

- Réquisitions
- Commandes
- Rapport & Réquisition
- R&R

Les Commandes Internes permettent aux utilisateurs de demander du nouveau stock auprès d'un autre dépôt.

## Consulter les Commandes Internes

Pour commander du stock auprès de votre fournisseur :

1. Accédez au menu `Réapprovisionnement`
2. Appuyez sur `Commandes Internes`

![Commande Interne : navigation](images-fr/intord_access.png)

Vous verrez la liste de toutes les Commandes Internes existantes :

![Commande Interne : liste](images-fr/intord_list.png)

Vous pouvez filtrer la liste des Commandes Internes par nom, numéro de réquisition, statut ou date de création. Cliquez sur `Ajouter un filtre` et choisissez le filtre que vous souhaitez utiliser :

![Commande Interne : filtre](images-fr/intord_filter.png)

<div class="tip">
Si vous utilisez des réquisitions de programme, la liste affiche également les colonnes `Programme`, `Type de commande` et `Période`. Trier par `Type de commande` est utile pour trouver rapidement des commandes d'urgence. Voir <a href="/docs/programs/requisitions/">Réquisitions de Programme</a> pour plus de détails sur les commandes d'urgence.
</div>

Vous pouvez trier la liste en utilisant les en-têtes de colonnes :

1. Appuyez sur l'en-tête de la colonne que vous souhaitez trier. La colonne est triée par ordre croissant.
2. Appuyez à nouveau sur l'en-tête et la colonne sera triée dans l'ordre inverse.

## Créer une nouvelle Commande Interne

### Sélectionner un fournisseur

1. Cliquez sur le bouton `Nouvelle commande` (coin supérieur droit) :

![Commande Interne : nouvelle commande](images-fr/intord_newreqbutton.png)

2. Une fenêtre `Nouvelle commande` s'ouvre, vous invitant à sélectionner un fournisseur dans le champ `Nom du fournisseur` :

![Commande Interne : sélectionner un fournisseur](images-fr/intord_selectsupplier2.png)

3. Sélectionnez un fournisseur dans la liste. Si vous créez une commande de programme, choisissez également le `Programme`, le `Type de commande` et la `Période`. Si vous ne choisissez pas de programme, la commande est une commande générale. Vous pouvez aussi choisir une `Liste maîtresse` à partir de laquelle remplir la commande.
4. Cliquez sur `Créer`. Votre nouvelle commande s'ouvre :

![Commande Interne : nouvelle commande créée](images-fr/intord_newintord.png)

### Définir le seuil de réapprovisionnement MDS (MDS minimum)

Le _Seuil de réapprovisionnement MDS_ (anciennement connu sous le nom de _MDS Minimum_) est utilisé dans le calcul de la **Quantité suggérée**. Si le MDS d'un article est supérieur au _Seuil de réapprovisionnement MDS_, le système ne calculera pas de valeur de quantité suggérée. Voir la section <a href="#quantite-suggeree">Quantité suggérée</a> pour plus de détails.

Si vous avez défini une valeur de seuil, vous pouvez également filtrer la liste des articles de cette commande interne en cochant le filtre `Afficher uniquement les articles à réapprovisionner`, à côté de la recherche `Code ou nom` au-dessus de la liste des articles. Cela masquera les articles dont les niveaux de stock dépassent ce seuil.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous avons défini notre seuil de réapprovisionnement MDS à 1 mois.
</div>

![MDS minimum](images-fr/intord_minmos.png)

### Définir le MDS cible (MDS maximum)

Le _MDS cible_ (Mois De Stock, anciennement connu sous le nom de _MDS maximum_) est le niveau de stock que vous souhaitez avoir **une fois cette commande arrivée**, exprimé en mois de consommation moyenne. mSupply l'utilise pour calculer la **Quantité suggérée** de chaque article de la commande :

- La **quantité cible** d'un article est `MDS cible x CMM`
- La **quantité suggérée** est la différence entre cette cible et votre stock en dépôt actuel (voir la section <a href="#quantite-suggeree">Quantité suggérée</a> pour toutes les règles)

Par exemple, avec un _MDS cible_ de `3` et une CMM de 200 unités, la quantité cible est de 600 unités. Si vous avez 250 unités en stock, mSupply suggère d'en commander 350.

#### D'où vient la valeur par défaut

Lorsque vous créez une nouvelle commande interne, mSupply définit le _MDS cible_ à partir de deux propriétés de votre dépôt :

<code>MDS cible = Intervalle d'approvisionnement + Tampon de sécurité du stock</code>

- **Intervalle d'approvisionnement (mois entre les livraisons)** : la fréquence à laquelle votre dépôt reçoit du stock. Votre stock doit durer jusqu'à l'arrivée de la livraison suivante.
- **Tampon de sécurité du stock (mois)** : une couverture supplémentaire en cas de livraison en retard ou de demande plus forte que d'habitude.

Par exemple, un dépôt qui reçoit une livraison tous les 2 mois et garde un tampon de sécurité de 1 mois obtient un _MDS cible_ par défaut de `3`.

Si aucun intervalle d'approvisionnement n'est défini pour votre dépôt, le _MDS cible_ par défaut est de `1` mois.

Ces deux propriétés se règlent sur le serveur central Open mSupply, dans `Gérer` > `Dépôts`. Voir <a href="/fr/docs/manage/facilities/#proprietes-du-depot">Propriétés du dépôt</a> pour savoir comment les modifier, et <a href="/fr/docs/manage/stock-thresholds/#seuils-de-prevision-basee-sur-la-population">Seuils de stock</a> pour en savoir plus sur leur signification.

#### Modifier la valeur sur une commande

Vous pouvez modifier le _MDS cible_ d'une commande donnée, avant ou après avoir ajouté des articles. Le modifier recalcule la quantité suggérée de chaque article déjà présent dans la commande.

<div class="imagetitle">
Dans l'exemple ci-dessous, nous définissons notre MDS cible à 3 mois.
</div>

![MDS maximum](images-fr/intord_maxmos.png)

Le _MDS cible_ ne peut pas être inférieur au _Seuil de réapprovisionnement MDS_. Les deux paramètres fonctionnent ensemble : le seuil détermine **si** un article doit être commandé, et la cible détermine **combien** en commander.

Sur les commandes de programme, le _MDS cible_ est défini par le type de commande du programme et ne peut pas être modifié sur la commande.

<div class="note">
Un dépôt peut verrouiller le <em>MDS cible</em> afin que toutes les commandes internes générales utilisent la valeur calculée à partir de son intervalle d'approvisionnement et de son tampon de sécurité. Ce comportement est contrôlé par la préférence du dépôt <code>Autoriser la modification de la couverture cible (mois) sur les commandes internes</code>, qui est activée sauf si elle a été désactivée. Lorsqu'elle est désactivée pour un dépôt qui a un intervalle d'approvisionnement, le <em>MDS cible</em> des commandes internes générales ne peut pas être modifié. Voir <a href="/fr/docs/manage/facilities/#preferences-du-depot">Préférences du dépôt</a>.
</div>

### Ajouter un article individuel

Appuyez sur `Ajouter un article` pour ajouter un article à votre commande.

![Commande Interne : ajouter un article](images-fr/add-item.png)

Sélectionnez d'abord l'article que vous souhaitez ajouter à votre commande. Vous pouvez également saisir tout ou partie d'un nom d'article (ou d'un code) pour rechercher un article spécifique.

Une fois un article sélectionné, vous devriez voir les informations suivantes sur la page. Cliquez sur `Sauvegarder` pour enregistrer la ligne. Lorsque vous modifiez une ligne existante, `Sauvegarder & Suivant` l'enregistre et passe à la ligne suivante.

![Commande Interne : modifier un article](images-fr/edit-item.png)

- **Unité** : l'unité définie pour l'article (ex. Comprimé, Flacon)
- **Taille de paquet par défaut** : la taille de paquet par défaut de l'article
- **Doses par unité** : (affiché uniquement si cet article est un vaccin) le nombre de doses par unité, ex. par flacon
- **Notre stock utilisable** : la quantité de stock actuellement disponible dans le dépôt
- **CMM/DMM** : Consommation Mensuelle Moyenne / Distribution Mensuelle Moyenne. La quantité de stock utilisée par votre dépôt chaque mois en moyenne (basé sur un nombre configurable de mois, par défaut 3 mois)
- **Couverture (demande prévue)** : Mois De Stock – combien de mois le stock actuel durera, au rythme de la demande mensuelle prévue pour la ligne
- **Couverture (mois) après cette commande** : combien de mois de stock vous aurez une fois la quantité demandée arrivée
- **Suggérée** : le nombre d'unités que mSupply suggère de commander pour atteindre votre quantité cible
- **Demandée** : le nombre d'unités que vous demandez à votre fournisseur
- **Sélecteur unité/paquet/dose** : un menu déroulant pour choisir entre commander en unités, paquets ou doses, selon les préférences de votre dépôt. Voir [Demander une quantité](#demander-une-quantite) pour plus de détails.
- **Campagne** : l'activité concernée par cette ligne, le cas échéant
- **Commentaire** : tout commentaire que vous souhaitez ajouter à la commande
- **Prévision** : la prévision de cette ligne : sa `Méthode` (`CMM`, `Population` ou `Ratio auxiliaire`), la `Demande mensuelle` qui en résulte et le `Niveau de stock cible` (demande mensuelle x MDS cible)

De plus, si vous consultez une commande de programme et avez activé la préférence du dépôt `Utiliser la consommation et le stock des clients pour les commandes internes`, vous verrez des champs supplémentaires :

- **Expiration proche** : combien d'unités de cet article ont une date d'expiration dans les 3 prochains mois
- **Stock entrant** : combien de stock a été ajouté par des expéditions durant la période de cette commande interne
- **Sorties** : combien a été retiré du stock par des expéditions durant la période de cette commande interne
- **Pertes** : combien a été retiré du stock par des inventaires ou ajustements durant la période de cette commande interne
- **Ajouts** : combien a été ajouté au stock par des inventaires ou ajustements durant la période de cette commande interne
- **Jours sans stock** : le nombre de jours durant la période où le dépôt n'avait pas de stock de cet article

Vous pouvez également voir les graphiques suivants. Le graphique d'historique de consommation s'affiche en premier. Les graphiques de quantité cible et d'évolution du stock se trouvent dans la section `Graphiques supplémentaires`, sur laquelle vous cliquez pour l'ouvrir.

- **Niveau de stock cible (basé sur la CMM)** : ce graphique affiche les informations suivantes :
  - La _Quantité cible_ pour l'article. Calculée comme : MDS cible x CMM.
  - Votre _Stock en Dépôt_ actuel (en gris)
  - La _Quantité suggérée_ calculée par mSupply
  - Des repères pour le _Seuil de réapprovisionnement MDS_ et le _MDS cible_

<div class="imagetitle">
Dans l'exemple ci-dessous, notre quantité cible est de 60 unités, ce qui équivaut à 3 mois de stock (3 x 20 = 60 unités). Notre stock en dépôt (en gris) est de 40 unités. C'est plus que notre seuil de réapprovisionnement de 20 unités (1 mois), donc mSupply ne suggère pas de commande.
</div>

![Distribution du stock](images-fr/intord_charts_stockdistri.png)

<div class="imagetitle">
Dans l'exemple ci-dessous, la quantité cible est de 90 unités. Comme nous avons déjà 210 unités en stock (en gris), la quantité suggérée est zéro.
</div>

![Distribution du stock 2](images-fr/intord_charts_stockdistri2.png)

- **Historique de consommation (mensuel)** : ce graphique montre la consommation mensuelle sur les 12 derniers mois (en gris), la CMM actuelle (en gris foncé), la consommation projetée (en orange) et la moyenne mobile (ligne bleue) :

![Consommation](images-fr/intord_charts_consumption.png)

- **Évolution du stock utilisable par semaine** : ce graphique montre votre niveau de stock passé et votre niveau de stock projeté, ainsi que des lignes pour les niveaux de stock maximum et minimum :

![Évolution du stock](images-fr/intord_charts_stockevolution.png)

Si vous avez activé la préférence globale [`Afficher les prévisions basées sur la population`](/docs/manage/global-preferences/), vous pouvez choisir `Population` comme `Méthode` de prévision et voir le calcul de prévision basé sur la population dans la section `Prévision`. Lorsque les prévisions basées sur la population sont désactivées, l'option `Population` est désactivée avec le message `Les prévisions basées sur la population sont désactivées`.

![Prévisions basées sur la population](images/population_based_forecasting_display.png)

### Demander une quantité

Le menu déroulant à côté du champ **Demandée** vous permet de choisir entre saisir les quantités en **unités**, **paquets** ou **doses**. Lorsque vous changez la sélection, les valeurs affichées pour le stock en dépôt, la CMM et la quantité suggérée sont adaptées en conséquence.

Les options disponibles dépendent des préférences de votre dépôt. L'option `paquets` est disponible lorsque la préférence `Commander en paquets` est activée. Pour les vaccins, l'option `doses` est disponible lorsque la préférence `Gérer les vaccins en doses` est activée. Si les deux préférences sont activées, l'option `paquets` est sélectionnée par défaut.

### Ajouter des articles via une liste maîtresse

Si votre organisation utilise des Listes Maîtresses, vous pouvez ajouter plusieurs articles à la fois en utilisant les listes maîtresses de votre dépôt. C'est particulièrement utile lorsque vous avez beaucoup d'articles à commander et que vous ne souhaitez pas les ajouter un par un.

1. Appuyez sur la flèche à côté du bouton `Ajouter un article` et choisissez `Utiliser une liste maîtresse`
2. Sélectionnez une liste maîtresse dans la fenêtre `Listes maîtresses`. Vous pouvez saisir du texte dans le champ `Rechercher par nom` pour la trouver.
3. Une fenêtre de dialogue s'ouvre vous demandant si vous souhaitez ajouter tous les articles de cette liste maîtresse. Appuyez sur `OK` pour continuer.

Tous les articles de la liste maîtresse figurent maintenant dans votre commande. Si vous aviez précédemment ajouté des articles individuels, les articles qui n'y figurent pas encore seront ajoutés.

Appuyez sur une ligne de commande pour modifier la **Quantité demandée** ou appuyez sur le bouton `Appliquer suggestion système` pour copier automatiquement les valeurs de la colonne **Quantité suggérée** dans la colonne **Quantité demandée**.

![Commande Interne : ajouter depuis une liste maîtresse](images-fr/intord_addfromml.png)

<div class="note">
Les Listes Maîtresses sont définies et assignées aux dépôts au niveau du serveur central. Vous ne pouvez voir que les listes maîtresses visibles pour votre dépôt.
<br>Sachez également que si vous utilisez la fonctionnalité des programmes, seules les listes maîtresses qui ne font pas partie d'un programme peuvent être sélectionnées.
<br><br>
Si vous ne trouvez pas la liste maîtresse que vous cherchez et souhaitez en créer une nouvelle, contactez votre administrateur.
</div>

<div class="tip">
Vous pouvez créer des Commandes Internes à partir de plusieurs listes maîtresses en répétant les actions ci-dessus avec une autre liste maîtresse.
</div>

### Lire la liste de la Commande Interne

Lorsque vous ajoutez des articles (avec ou sans liste maîtresse), l'article est ajouté au tableau de la commande. Les informations suivantes sont fournies pour chaque ligne de commande :

| Colonne                         | Description                                                                                                                                                                            |
| :------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Code**                        | Code de l'article                                                                                                                                                                      |
| **Nom**                         | Nom de l'article                                                                                                                                                                       |
| **Unité**                       | Unité de l'article, ex. Comprimé, Gélule, Flacon                                                                                                                                       |
| **Doses par unité**             | Si la préférence `Gérer les vaccins en doses` est activée, cette colonne est ajoutée. Elle indique le nombre de doses par unité (ex. Flacon) si l'article est un vaccin, et `-` sinon. |
| **TDP**                         | Taille de paquet par défaut de l'article                                                                                                                                               |
| **Stock utilisable (unités)**   | Stock En Dépôt : la quantité de stock actuellement disponible dans votre dépôt                                                                                                         |
| **CMM**                         | Consommation Mensuelle Moyenne : la quantité de stock utilisée chaque mois en moyenne (basé sur un nombre configurable de mois, par défaut 3 mois)                                     |
| **Couverture (demande prévue)** | Mois De Stock : combien de mois le stock disponible durera au rythme de la demande mensuelle prévue pour la ligne                                                                      |
| **Niveau de stock cible**       | C'est le stock que vous visez. Calculé comme : demande mensuelle (la CMM, pour la méthode de prévision `CMM`) x MDS cible                                                              |
| **Suggestion système**          | La quantité que mSupply suggère de commander. Calculée comme : (CMM x MDS cible) - SED                                                                                                 |
| **Demandée**                    | Définie à zéro par défaut. C'est la quantité d'unités que vous commandez à votre fournisseur.                                                                                          |
| **Campagne**                    | L'activité concernée par la ligne, si une activité a été choisie dans l'éditeur de ligne                                                                                               |

<div class="note">Les prévisions basées sur la population pour les vaccins sont disponibles en tant que fonctionnalité intégrée. Pour l'activer, activez <a href="/docs/manage/facilities/#available-preferences">Utiliser les prévisions basées sur la population</a>. Vous pouvez ensuite configurer les chiffres de population, le tampon de sécurité, l'intervalle de prévision, les groupes démographiques cibles et les schémas vaccinaux. Lorsqu'elle est activée, vous pouvez choisir <code>Population</code> comme méthode de prévision d'une ligne dans l'éditeur de ligne, et son stock cible est calculé en fonction de la population desservie par ce dépôt. Les taux de perte et de couverture peuvent aussi être configurés par dépôt dans les schémas vaccinaux, ce qui permet aux calculs de prévision d'utiliser des taux propres au dépôt plutôt que les valeurs globales par défaut.</div>

#### Quantité suggérée

La valeur de la quantité suggérée sera zéro si l'une de ces conditions est vraie :

- La valeur CMM est `0`
- La valeur _MDS cible_ est `0`
- Le nombre de mois de stock pour l'article est supérieur au _Seuil de réapprovisionnement MDS_

Si aucune de ces conditions n'est vraie, la quantité suggérée est donnée par la formule suivante :

`(MDS cible - MDS) * CMM`

puis arrondie au nombre entier supérieur.

### Articles auxiliaires

Si des articles de votre commande ont des fournitures auxiliaires configurées (voir [Articles auxiliaires](/fr/docs/catalogue/items/#articles-auxiliaires)), une bannière de notification apparaît en haut de la commande :

![Bannière des articles auxiliaires](images-fr/intord_ancillary_banner.png)

Elle vous indique que des fournitures associées manquent dans votre commande, ou que les quantités des fournitures déjà présentes dans votre commande doivent être mises à jour.

Il y a deux cas de figure :

- **Des articles doivent être ajoutés** : une ou plusieurs lignes de fournitures auxiliaires sont totalement absentes de la commande.
- **Des quantités doivent être mises à jour** : les lignes de fournitures auxiliaires figurent déjà dans la commande, mais leurs quantités ne sont plus à jour (par exemple parce que vous avez modifié la quantité demandée d'un article principal après l'ajout des articles auxiliaires).

**Voir ce qui va changer**

Cliquez sur `Détails` dans la bannière pour voir exactement quels articles seront ajoutés ou mis à jour, et avec quelles quantités.

![Détails des articles auxiliaires](images-fr/intord_ancillary_details.png)

**Ajouter les articles auxiliaires manquants**

Cliquez sur `Ajouter` dans la bannière pour ajouter à la commande toutes les lignes de fournitures auxiliaires manquantes. Le système calcule automatiquement les quantités nécessaires à partir du ratio configuré pour chaque article.

Après l'ajout, si des quantités doivent encore être mises à jour (parce que la quantité demandée de l'article principal a changé entre-temps), la bannière réapparaît pour indiquer qu'une mise à jour est nécessaire.

**Mettre à jour les quantités des articles auxiliaires**

Si vous avez déjà ajouté des articles auxiliaires puis modifié la quantité demandée d'un article principal, la bannière réapparaît avec un bouton `Mise à jour`. Cliquez sur ce bouton pour recalculer et actualiser les quantités des lignes auxiliaires.

<div class="tip">
Les lignes d'articles auxiliaires de la liste de la commande affichent une icône d'information (<img src="images-fr/link.png" alt="icône d'information"/>) après leur nom. Survolez-la pour afficher l'article principal qui a entraîné l'ajout de cet article auxiliaire, par exemple <code>Auxiilaire de: DPT Vaccine</code>.
</div>

![Infobulle indiquant l'article principal](images-fr/intord_ancillary_item_link_detail.png)

### Imprimer une Commande Interne

Lorsque vous consultez une Commande Interne spécifique, cliquez simplement sur le bouton `Exporter ou imprimer` en haut à droite de la page.

![Bouton imprimer](../../images/print_button-fr.png)

Une fenêtre `Sélectionner un formulaire` s'ouvre, listant les rapports définis pour le type de rapport `Réquisition`. Sélectionnez un formulaire, puis :

- Cliquez sur `Imprimer` pour l'imprimer
- Cliquez sur `Télechargement PDF` pour l'enregistrer en fichier PDF

![Menu d'impression](images-fr/intord_print_menu.png)

### Envoyer une Commande Interne

Vous aurez besoin de la permission [Peut confirmer la Commande Interne comme Envoyée](/docs/settings/permissions/) pour pouvoir envoyer une Commande Interne :

1. Appuyez sur le bouton `Confirmer Envoyée` (coin inférieur droit)
2. Une fenêtre de dialogue s'ouvre vous demandant si vous êtes sûr de vouloir envoyer la commande. Appuyez sur `OK` pour continuer
3. Le statut de votre commande est maintenant `Envoyé` et la commande n'est plus modifiable

<div class="warning">
Assurez-vous que votre commande est correcte avant de l'envoyer à votre fournisseur. Une fois le statut `Envoyé`, aucune modification ne peut être apportée à la commande.
</div>

## Approuver les Commandes Internes

### Processus d'approbation à distance

Certains dépôts peuvent exiger que leurs réquisitions soient approuvées par des utilisateurs spécifiques avant qu'elles puissent être traitées. Pour une description complète de ce processus, consultez la documentation mSupply sur l'[Autorisation à distance](https://docs.msupply.org.nz/other_stuff:remote_authorisation).

Pour ce faire :

- Dans le dépôt demandeur, activez la préférence `Inclure les réquisitions de ce dépôt dans le processus d'autorisation à distance du fournisseur`
- Dans le dépôt fournisseur, activez la préférence `Utiliser l'autorisation à distance pour les réquisitions de réponse`

Pour plus de détails sur la configuration des préférences du dépôt, consultez la [documentation mSupply](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) sur le sujet.

Lorsque cette configuration est en place, le dépôt demandeur verra une colonne supplémentaire `Statut de l'autorisation` dans la liste des Commandes Internes, indiquant le statut d'approbation (par exemple `N/A`, `En attente` ou `Approuvé`) :

![Commande Interne : colonnes de statut d'approbation](images-fr/internal_order_list_with_approval.png)

Et lors de la consultation d'une Commande Interne spécifique dont le statut d'autorisation n'est pas `N/A`, les colonnes `Quantité Autorisée (cond.)` et `Commentaire (Autorisation)` indiquent la quantité approuvée et un commentaire de l'approbateur, s'il y en a un :

![Détail de la Commande Interne avec colonnes d'approbation](images-fr/internal_order_detail_approval.png)

De même, le dépôt fournisseur aura une colonne supplémentaire `Statut de l'autorisation` dans la vue liste des réquisitions indiquant le statut d'approbation :

![Détail de la Commande Interne avec colonnes d'approbation](images-fr/intord_list_approval.png)

Et une réquisition spécifique aura également de nouvelles colonnes, `Unités approuvées` et `Commentaire (Autorisation)`, pour la quantité approuvée et un commentaire d'approbation, si l'approbateur en a saisi un :

![Détail de la Commande Interne avec colonnes d'approbation](images-fr/intord_detail_approval.png)

### Processus d'approbation locale

Une autre option pour mettre en place une étape d'approbation pour les Commandes Internes est d'activer ce qu'on appelle l'« approbation locale ». Cela vous permet de n'autoriser que certains utilisateurs à changer le statut d'une Commande Interne en `Envoyée`. Pour permettre à un utilisateur de changer le statut en `Envoyée`, la permission `Peut confirmer la Commande Interne comme Envoyée` doit être activée.

Pour définir la permission, modifiez l'utilisateur dans mSupply et passez à l'onglet `Permissions Open mSupply` :

![Détail de la Commande Interne avec commentaire d'approbation](images/mSupply_intord_permission.png)

Sans cette option cochée, l'utilisateur ne pourra pas mettre à jour le statut de la Commande Interne en `Envoyée` et la commande ne peut pas être traitée.

Lors du changement de statut en `Envoyée`, les détails de l'utilisateur sont ajoutés au champ commentaire, visible lors de la consultation de la Commande Interne, dans la section `Informations supplémentaires` du panneau latéral (cliquez sur `Plus` pour l'ouvrir) :

![Détail de la Commande Interne avec commentaire d'approbation](images/intord_approval_comment.png)

Ce texte est également affiché à l'approbateur dans l'application web d'autorisation à distance, si elle est utilisée.

Le texte supplémentaire est de la forme :

`Approuvé par [nom complet de l'utilisateur]. E-mail : [adresse e-mail de l'utilisateur] et Numéro de téléphone : [numéro de téléphone de l'utilisateur].`

Ces informations proviennent de l'utilisateur, tel qu'il est configuré dans mSupply. Consultez la section [Gestion des utilisateurs](https://docs.msupply.org.nz/admin:managing_users#details_tab) pour savoir comment procéder.
