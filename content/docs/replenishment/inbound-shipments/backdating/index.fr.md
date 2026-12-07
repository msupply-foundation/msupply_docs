+++
title = "Antidater les Livraisons Entrantes"
description = "Remplacer la date de réception d'une livraison entrante par une date antérieure."
date = 2026-05-14
updated = 2026-05-14
draft = false
weight = 50
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = false
top = false
+++

L'antidatage vous permet de corriger la date de réception d'une Livraison Entrante en la remplaçant par une date antérieure à celle enregistrée à l'origine. C'est utile lorsque le stock a été physiquement reçu à une date antérieure, mais que la livraison n'a été saisie dans Open mSupply qu'après coup.

Lorsqu'une date de réception est antidatée, le grand livre de stock est mis à jour pour refléter la date réelle de réception, ce qui garantit l'exactitude de l'historique des mouvements de stock.

<div class="note">
L'antidatage doit être activé par un administrateur avant de pouvoir être utilisé. Consultez les <a href="/docs/manage/global-preferences/#backdating">préférences globales</a> pour plus de détails sur la configuration.
</div>

## Prérequis

### Permissions

Votre compte utilisateur doit disposer de la permission **Modifier la date de réception des livraisons entrantes** pour pouvoir changer la date de réception.

### Statut de la livraison

La date de réception ne peut être modifiée que sur les Livraisons Entrantes au statut **Reçu**. Elle ne peut pas être modifiée tant que la livraison est au statut **Créé**, **Prélevé** ou **Vérifié**.

### Sens de la modification

La date de réception ne peut être déplacée que vers une date **antérieure** : il est impossible de l'avancer à une date ultérieure. Une fois la date antidatée, elle ne peut plus être déplacée à une date postérieure à la date antidatée actuelle.

## Modifier la date de réception

Le champ **Date de réception** se trouve dans la barre d'outils, en haut de la vue détaillée de la Livraison Entrante.

![Vue détaillée d'une Livraison Entrante montrant le champ Date de réception dans la barre d'outils](images-fr/is_received_date_field.png)

Pour modifier la date de réception :

1. Ouvrez la Livraison Entrante que vous souhaitez antidater
2. Repérez le champ **Date de réception** dans la barre d'outils
3. Cliquez sur le champ de date pour ouvrir le sélecteur de date
4. Sélectionnez la date antérieure que vous souhaitez définir comme date de réception
5. Une boîte de dialogue de confirmation s'affiche :

![Boîte de dialogue de confirmation de la modification de la date de réception](images-fr/is_received_date_confirm.png)

6. Cliquez sur **OK** pour confirmer, ou sur **Annuler** pour conserver la date actuelle.

### Avertissement d'inventaire

Si un inventaire a été enregistré pour ce dépôt **après** la nouvelle date de réception que vous avez choisie, un avertissement supplémentaire s'affiche :

<div class="warning">
« Des inventaires ont été enregistrés après le [date]. L'ajout d'une nouvelle livraison entrante pourrait entraîner des écarts entre les comptages d'inventaire et le grand livre. Êtes-vous sûr de vouloir continuer avec cette date ? »
</div>

Lisez attentivement cet avertissement. Antidater une réception à une date antérieure à un inventaire peut créer des incohérences entre l'instantané de l'inventaire et l'historique réel du grand livre. Cliquez sur **OK** pour continuer malgré tout, ou sur **Annuler** pour choisir une autre date.

## Ce qui change lorsque vous antidatez

Lorsque vous confirmez une nouvelle date de réception :

- La **date de réception** de la livraison est remplacée par la nouvelle date, antérieure.
- Tous les **mouvements de stock** des lignes de la livraison sont mis à jour avec la nouvelle date. Le stock apparaît donc dans l'historique de votre grand livre à partir de la nouvelle date de réception, et non plus de la date d'origine.
- La modification est **définitive** : une fois antidatée, la date ne peut plus être avancée.

## Lorsque l'antidatage est désactivé

Si l'antidatage n'a pas été activé par votre administrateur, le champ **Date de réception** est en lecture seule. Le champ peut toutefois être en lecture seule pour d'autres raisons. Pour savoir pourquoi il est désactivé, survolez le champ avec la souris : la raison s'affiche.

| Message                                                                                                  | Signification                                                                                                |
| :------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **La modification des dates sur les livraisons n'est pas activée. Cela peut être modifié dans les préférences globales.** | La préférence d'antidatage des livraisons est désactivée. Contactez votre administrateur système.             |
| **La date de réception ne peut être modifiée qu'une fois la livraison reçue**                            | La livraison n'a pas encore atteint le statut **Reçu**.                                                      |
| **La date de réception dépasse déjà la limite maximale d'antidatage de [n] jours**                       | La date de réception actuelle est déjà plus ancienne que la période d'antidatage maximale autorisée.         |
