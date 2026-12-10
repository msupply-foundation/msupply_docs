+++
title = "Listes Maîtresses"
description = "Listes Maîtresses"
date = 2022-03-19T18:20:00+00:00
updated = 2022-03-19T18:20:00+00:00
draft = false
weight = 52
sort_by = "weight"
template = "docs/page.html"
+++

Les listes maîtresses sont des listes standard d'articles qui ne peuvent être définies qu'au niveau du serveur central.

## Consulter les Listes Maîtresses

Allez dans `Catalogue` > `Listes maîtresses` dans le panneau de navigation :

![Barre de navigation montrant les Listes Maîtresses en surbrillance sous Catalogue](images-fr/cat_gotoml.png)

Vous verrez une fenêtre comme celle-ci :

![Page des Listes Maîtresses affichant les listes disponibles](images-fr/cat_mllist.png)

La liste affiche le nom, la description et le nombre d'articles de chaque liste maîtresse. Pour trouver une liste, saisissez une partie de son nom dans le filtre `Nom`. Pour exporter les listes, cliquez sur `Exporter CSV`.

Pour afficher tous les articles d'une liste maîtresse, cliquez simplement sur l'une des listes qui s'affichent à l'écran. La liste des [Articles](/docs/catalogue/items/) s'ouvre, filtrée sur les articles de cette liste maîtresse :

![Liste des articles filtrée par une liste maîtresse, montrant les articles avec codes, noms et unités](images-fr/cat_mldetail.png)

Pour voir à nouveau tous les articles, supprimez le filtre `Liste maîtresse`.

## Listes de prix par défaut

Une **liste de prix par défaut** est une liste maîtresse marquée avec `is_default_price_list = true`. Elle définit les prix unitaires standard des articles dans tout le système. Lorsqu'une liste de prix par défaut est configurée, ces prix sont utilisés automatiquement lors de la création des transactions de sortie de stock, en remplaçant tout prix de vente enregistré sur une ligne de stock.

## Listes de remise

Une **liste de remise** est un concept lié mais distinct : il s'agit d'une liste maîtresse dont le `discount_percentage > 0`. Les listes de remise réduisent le prix effectif pour les clients éligibles qui ne sont pas des patients.

## Logique de tarification

Lorsqu'une ligne de sortie de stock est créée (livraison sortante, prescription ou réponse à une réquisition), le système détermine le prix en quatre étapes :

### Étape 1 : rechercher le prix par défaut

Le système recherche les lignes de listes maîtresses pour lesquelles :

- La liste maîtresse parente a `is_default_price_list = true`
- L'article de la ligne correspond à l'article délivré ou expédié

Si une ligne correspondante est trouvée, son `price_per_unit` devient le **prix par défaut**. Si aucune correspondance n'est trouvée, le système utilise à la place le prix de vente enregistré sur la ligne de stock.

### Étape 2 : vérifier si le client est un patient

Le `customer_name_id` de la facture est comparé aux dossiers des patients.

- **Si le client est un patient** : aucune remise n'est appliquée
- **Si le client n'est pas un patient** (ou si aucun client n'est défini) : passer à l'étape 3

### Étape 3 : rechercher une remise

Le système recherche les listes maîtresses pour lesquelles :

- `discount_percentage > 0` (c'est-à-dire qu'il s'agit d'une liste de remise)
- L'article figure dans cette liste

Si plusieurs listes de remise s'appliquent, c'est la **remise la plus élevée** qui est utilisée.

### Étape 4 : calculer le prix final

| Scénario                                    | Formule                                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------ |
| Prix par défaut trouvé, pas de remise       | `calculated_price = default_price_per_unit`                                    |
| Prix par défaut trouvé, remise trouvée      | `calculated_price = default_price_per_unit × (1 − discount% ÷ 100)`            |
| Pas de prix par défaut, pas de remise       | `sell_price_per_pack = stock_line_sell_price_per_pack`                         |
| Pas de prix par défaut, remise trouvée      | `sell_price_per_pack = stock_line_sell_price_per_pack × (1 − discount% ÷ 100)` |

---

### Résumé des règles

| Situation                                                    | Résultat                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------- |
| L'article figure dans la liste de prix par défaut            | `default_price_per_unit` est défini à partir de la liste      |
| L'article ne figure pas dans la liste de prix par défaut     | Le prix de vente de la ligne de stock est utilisé             |
| Le client est un patient                                     | Aucune remise appliquée, quelles que soient les listes de remise |
| Le client n'est pas un patient, article dans une liste de remise | La remise applicable la plus élevée est appliquée          |
| Le client n'est pas un patient, article dans aucune liste de remise | Aucune remise appliquée                                 |
| Pas de prix par défaut + pas de remise                       | Le prix de vente de la ligne de stock est utilisé tel quel    |
| Pas de prix par défaut + remise trouvée                      | La remise est appliquée au prix de vente de la ligne de stock |
