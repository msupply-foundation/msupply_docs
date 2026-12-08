+++
title = "Dépôts"
description = "Gérer tous les dépôts"
date = 2022-05-17T16:20:00+00:00
updated = 2026-12-08T00:00:00+00:00
draft = false
weight = 1
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La liste des dépôts est disponible uniquement sur le [Serveur Central Open mSupply](/docs/getting-started/central-server). C'est ici que vous pouvez consulter tous les dépôts et gérer leurs propriétés.

## Consulter les dépôts

Choisissez `Gérer` > `Dépôts` dans le panneau de navigation.

Une liste des dépôts de votre système vous sera présentée.

![liste des dépôts](images-fr/facilities.png)

La liste des dépôts est divisée en 5 colonnes :

| Colonne         | Description                    |
| :-------------- | :----------------------------- |
| **Code**        | Le code du dépôt               |
| **Nom**         | Le nom du dépôt                |
| **Fournisseur** | Si ce dépôt est un fournisseur |
| **Client**      | Si ce dépôt est un client      |
| **Donneur**     | Si ce dépôt est un donneur     |

1. Le nombre de dépôts de la liste est affiché en haut à droite de la liste (par exemple `11 lignes`).
2. Si vous avez plus de dépôts que ne peut en contenir une page, un sélecteur de pages apparaît en bas de la liste. Naviguez vers les autres pages en cliquant sur le numéro de page ou en utilisant les flèches droite ou gauche.
3. Vous pouvez sélectionner un nombre différent de lignes à afficher par page avec l'option `Lignes par page` du menu des paramètres du tableau (l'icône en forme de roue dentée en haut à droite de la liste).

### Rechercher des dépôts

Vous pouvez filtrer la liste des dépôts par nom ou par code. Cela peut être utile si vous recherchez un dépôt en particulier !

Dans le filtre `Code ou nom` en haut à gauche de la liste, saisissez tout ou partie d'un nom ou d'un code de dépôt. La liste affichera alors tous les dépôts correspondants :

![Filtre des dépôts](images-fr/facilities_filter.png)

## Préférences du dépôt

Les préférences du dépôt permettent de configurer Open mSupply pour un dépôt spécifique. Une brève description de chaque préférence est donnée ci-dessous, avec plus de détails dans les sections correspondantes de la documentation.

Pour configurer les préférences d'un dépôt, sélectionnez-le dans la liste. L'éditeur du dépôt s'ouvre : cliquez sur l'onglet `Préférences`.

![Préférences du dépôt](images-fr/store_preferences.png)

Vous pouvez saisir du texte dans la case en haut de l'onglet pour filtrer la liste des préférences. Activez ou désactivez les préférences selon vos besoins. Certaines préférences se trouvent dans des groupes repliables (`Achat` et `Délivrance`) sous les autres préférences : cliquez sur un groupe pour l'ouvrir.

Lorsque vous avez terminé, cliquez sur `Sauvegarder` pour enregistrer vos modifications, ou sur `Annuler` pour fermer la fenêtre sans enregistrer.

### Préférences disponibles

<table class="docs">
    <thead>
        <tr>
            <th>Nom de la préférence</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Afficher le prix sur les commandes internes et les réquisitions</td>
            <td>Lorsque cette préférence est activée, une colonne Prix indicatif est affichée sur les commandes internes (dans le dépôt demandeur) et sur les réquisitions correspondantes (dans le dépôt fournisseur).</td>
        </tr>
        <tr>
            <td>Activer l'inventaire aveugle</td>
            <td>Masque l'affichage de la quantité de l'instantané dans les inventaires lorsqu'elle est activée</td>
        </tr>
        <tr>
            <td>Commander par conditionnements</td>
            <td>Définit par défaut la représentation des commandes internes/réquisitions en conditionnements plutôt qu'en unités</td>
        </tr>
        <tr>
            <td>Classer les lots utilisables par statut PCV, puis par date d'expiration</td>
            <td>L'allocation automatique dans les livraisons sortantes et les ordonnances utilise d'abord le statut PCV, puis FEFO</td>
        </tr>
        <tr>
            <td>Utiliser l'interface mobile simplifiée</td>
            <td>Réduit le nombre de champs et d'éléments pour les tablettes : voir la page <a
                    href="/docs/settings/simplified-ui">interface tablette simplifiée</a> pour plus de détails. Nécessite une préférence
                de dépôt héritée.</td>
        </tr>
        <tr>
            <td>Désactiver les retours manuels</td>
            <td>Lorsque cette préférence est activée, l'option permettant de créer manuellement des retours fournisseur ou client est supprimée. Les retours ne peuvent alors être créés qu'à partir d'une livraison existante.</td>
        </tr>
        <tr>
            <td>Finaliser automatiquement les réquisitions complétées</td>
            <td>Activez cette préférence pour que les réquisitions client se clôturent automatiquement lorsque toutes les quantités
                demandées ont été expédiées dans des livraisons sortantes.</td>
        </tr>
        <tr>
            <td>Marquer automatiquement les livraisons entrantes comme vérifiées à la réception</td>
            <td>Lorsque cette préférence est activée et qu'un fournisseur envoie une livraison sortante au dépôt, la livraison entrante
                créée automatiquement a le statut <code>Vérifié</code> et le stock est disponible.</td>
        </tr>
        <tr>
            <td>Afficher les statuts PCV et permettre leur modification</td>
            <td>Active un champ <code>Statut PCV</code> sur le stock</td>
        </tr>
        <tr>
            <td>Afficher et gérer les vaccins par dose</td>
            <td>Affiche les niveaux de stock et les transactions des vaccins en doses, plutôt qu'en unités ou en conditionnements</td>
        </tr>
        <tr>
            <td>Permettre la conversion d'une réquisition client en une commande interne</td>
            <td>Permet aux utilisateurs de créer une commande interne à partir d'une réquisition</td>
        </tr>
        <tr>
            <td>Modifier le dépôt de destination d'une commande interne créée à partir d'une réquisition client</td>
            <td>Permet aux utilisateurs de sélectionner le dépôt de destination lors de la création d'une commande interne à partir
                d'une réquisition, afin de changer la destination de la livraison sortante du fournisseur</td>
        </tr>
        <tr>
            <td>Autoriser la modification de la couverture cible (mois) sur les commandes internes</td>
            <td>Activée sauf si elle est désactivée. Lorsqu'elle est désactivée pour un dépôt qui possède une propriété de dépôt
                <code>Supply interval</code>, la <code>Couverture souhaitée (mois)</code> des commandes internes générales est fixée
                à l'intervalle d'approvisionnement du dépôt plus le tampon de sécurité du stock, et ne peut pas être modifiée sur la
                commande. Voir <a href="/fr/docs/replenishment/internal-orders/#definir-le-mds-cible-mds-maximum">Commandes internes</a>.</td>
        </tr>
        <tr>
            <td>Activer l'autorisation par ligne des livraisons entrantes issues des commandes d'achat</td>
            <td>Dans le groupe <code>Achat</code>. Lorsque cette préférence est activée, les lignes des livraisons entrantes provenant de fournisseurs externes (c'est-à-dire des fournisseurs qui ne sont pas eux-mêmes des dépôts Open mSupply) ne peuvent pas être confirmées ni ajoutées à votre stock tant qu'elles n'ont pas été autorisées par un utilisateur disposant de la permission appropriée.</td>
        </tr>
        <tr>
            <td>Période de consommation pour qualifier une rupture de stock ou article inactif (mois)</td>
            <td>Définit le nombre de mois passés à vérifier pour l'utilisation des articles. Si un article a été utilisé mais est
                maintenant en rupture de stock, il sera signalé comme tel sur la page d'accueil.</td>
        </tr>
        <tr>
            <td>Seuil d'alerte pour les articles à faible niveau de stock (mois)</td>
            <td>Signale les produits comme étant en stock faible si leurs mois de stock sont inférieurs au seuil défini.</td>
        </tr>
        <tr>
            <td>Seuil d'alerte pour les articles en surstock (mois)</td>
            <td>Signale les produits comme étant en surstock si leurs mois de stock sont supérieurs au seuil défini.</td>
        </tr>
        <tr>
            <td colspan="2" class="parent">Lots expirant entre (jours)</td>
        </tr>
        <tr>
            <td class="child">Première seuil d'alerte pour les articles expirant (jours)</td>
            <td>Nombre de jours avant expiration à partir duquel un lot est signalé comme « expirant bientôt ». Utilisé dans le widget
                <code>Suivi des expirations</code>. Notez que le widget n'est pas affiché si aucun de ces deux seuils n'est configuré.</td>
        </tr>
        <tr>
            <td class="child">Second seuil d'alerte pour les articles expirant (jours)</td>
            <td>Nombre de jours avant expiration à partir duquel un lot n'est plus signalé comme « expirant bientôt ». Utilisé dans le
                widget Suivi des expirations.</td>
        </tr>
        <tr>
            <td>Couleur personnalisée du pied de page</td>
            <td>La couleur du pied de page peut être changée pour une valeur spécifique au dépôt</td>
        </tr>
        <tr>
            <td colspan="2" class="parent">Avertir les utilisateurs lors de la création d'une commande interne s'il n'y a pas eu d'inventaire récent</td>
        </tr>
        <tr>
            <td class="child">Activer</td>
            <td>Activer cette fonctionnalité</td>
        </tr>
        <tr>
            <td class="child">Délai maximum</td>
            <td>Nombre de jours depuis le dernier inventaire contenant le nombre minimum d'articles requis</td>
        </tr>
        <tr>
            <td class="child">Nombre minimum d'articles requis</td>
            <td>Le nombre minimum d'articles que l'inventaire doit contenir pour être pris en compte : vous pouvez par exemple
                vouloir ignorer les inventaires qui ne contiennent qu'un ou deux articles.</td>
        </tr>
        <tr>
            <td>Options de statut des livraisons/retours</td>
            <td>Configurer les statuts de facture disponibles pour les livraisons sortantes / retours fournisseur, et pour les livraisons
                entrantes / retours client.</td>
        </tr>
    </tbody>
</table>

Lors de la sélection d'une couleur personnalisée pour le dépôt, vous pouvez saisir directement une valeur de couleur HEX ou utiliser le sélecteur de couleur :

![Sélecteur de couleur](images-fr/store_colour_picker.png)

<div class='note'>
La plupart des préférences de dépôt sont encore gérées via le serveur central mSupply hérité (voir la <a href="/fr/docs/settings/configuration/#preferences-du-depot">liste des préférences</a>). Seules les nouvelles préférences de dépôt pour Open mSupply sont configurées sur le serveur central Open mSupply pour l'instant. Toutes les préférences de dépôt seront migrées vers Open mSupply dans une version future.
</div>

## Propriétés du dépôt

Pour modifier les propriétés d'un dépôt de la liste, cliquez dessus. L'éditeur du dépôt s'ouvre sur son onglet `Propriétés`. Si aucune propriété de dépôt n'a été configurée pour votre installation, l'onglet affiche `Aucune propriété définie`.

![Onglet Propriétés du dépôt sans propriétés définies](images/facilities-no-properties-defined.png)

Depuis cette fenêtre, vous pouvez modifier les propriétés du dépôt. La localisation GPS du dépôt est affichée en haut à droite : cliquez sur `Actualiser localisation actuelle` pour enregistrer la position actuelle de votre appareil.

![Modifier le dépôt](images-fr/edit_properties.png)

- Cliquez sur `Sauvegarder` pour enregistrer vos modifications et fermer la fenêtre
- Cliquez sur `Sauvegarder & Suivant` pour enregistrer vos modifications et commencer à modifier le dépôt suivant de la liste
- Cliquez sur `Annuler` à tout moment pour annuler vos modifications et fermer la fenêtre

### Modifier les propriétés de votre dépôt

Tout dépôt peut consulter et modifier ses propres propriétés. Cliquez sur le nom de votre dépôt dans le pied de page de l'application pour ouvrir la fenêtre `Sélectionner un dépôt`, puis cliquez sur `Modifier ce magasin` en haut de la fenêtre :

![Pied de page : modifier le dépôt](images-fr/footer_store_edit.png)

Cela ouvre l'éditeur du dépôt pour votre dépôt, où vous pouvez modifier ses propriétés.

<div class='note'>
Certaines propriétés peuvent être désactivées ici. Cela signifie qu'elles ne sont modifiables que sur le Serveur Central Open mSupply.
</div>

![Modifier son propre dépôt](images-fr/edit_remote_store.png)

Une fois satisfait de vos modifications, cliquez sur `Sauvegarder` pour enregistrer et fermer la fenêtre.

Cliquez sur `Annuler` à tout moment pour annuler vos modifications et fermer la fenêtre.

## Permissions et restrictions

Les dépôts ne sont visibles que sur le [Serveur Central Open mSupply](/docs/getting-started/central-server).

Pour modifier les dépôts de façon centralisée, vous avez besoin de la permission `Peut modifier les données centrales`, activée dans l'[onglet Permissions omSupply](https://docs.msupply.org.nz/admin:managing_users?s[]=permission#open_msupply_permissions_tab) de votre Dépôt Central.

![Permission Peut modifier les données centrales](images/can_modify_central.png)
