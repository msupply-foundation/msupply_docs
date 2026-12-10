+++
title = "Plugins généraux"
description = "Plugins conçus pour toute organisation"
date = 2024-06-27T18:20:00+00:00
updated = 2026-12-08
draft = false
weight = 5
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
+++

Cette page décrit les plugins qui conviennent à toute organisation.

## Prévisions basées sur la population pour les vaccins

<div class="tip">
Les prévisions basées sur la population pour les vaccins sont désormais intégrées à Open mSupply : vous n'avez plus besoin d'installer de plugin pour les utiliser. Activez la préférence globale <a href="/docs/manage/global-preferences/">Afficher les prévisions basées sur la population</a> pour en profiter. Le plugin reste disponible dans notre <a href="https://github.com/msupply-foundation/open-msupply-forecasting-plugins" target="_blank">dépôt GitHub de plugins</a> pour les versions antérieures.
</div>

#### Présentation

Les **prévisions basées sur la population pour les vaccins** ont trois fonctions :

1. Elles calculent la `Demande prévisionnelle` de vaccins en fonction de la population de chaque établissement
2. Elles calculent le `Niveau de stock cible` dont chaque établissement doit disposer pour couvrir sa `Demande prévisionnelle`
3. Elles proposent une `Suggestion système`, la quantité à commander pour maintenir le `Niveau de stock cible`

Ces valeurs sont calculées à l'aide des formules suivantes :

**Demande prévisionnelle**

La demande prévisionnelle est exprimée en doses par mois et se définit comme suit :

<math>
<mtable>
<mtr>
<mtd>
<mi>Demande prévisionnelle</mi>
</mtd>
<mtd>
<mtd><mo>=</mo></mtd>
<mfrac>
<mrow><mi>Population desservie</mi><mo>x</mo><mi>Nombre de doses</mi><mo>x</mo><mi>Taux de couverture</mi><mo>x</mo><mi>Facteur de perte</mi></mrow>
<mn>12</mn>
</mfrac> </mtd>
</mtr>
</mtable>
</math>
<br/>

**Niveau de stock cible**

Le niveau de stock cible est le stock, en doses, nécessaire pour couvrir l'intervalle d'approvisionnement. Il est donné par la formule suivante :

<math>
<mtable>
<mtr>
<mtd>
<mi>Niveau de stock cible</mi>
</mtd>
<mtd>
<mtd><mo>=</mo></mtd>
<mrow><mo>(</mo><mi>Intervalle d'approvisionnement</mi><mo>+</mo><mi>Stock tampon</mi><mo>)</mo><mo>x</mo><mi>Demande prévisionnelle par mois (doses)</mi></mrow>
</mtd>
</mtr>
</mtable>
</math>
<br/>

**Suggestion système**

La quantité suggérée à commander est exprimée en doses :

<math>
<mtable>
<mtr>
<mtd>
<mi>Suggestion système</mi>
</mtd>
<mtd>
<mtd><mo>=</mo></mtd>
<mrow><mi>Niveau de stock cible</mi><mo>-</mo><mi>Stock total (doses)</mi></mrow>
</mtd>
</mtr>
</mtable>
</math>
<br/>

Le `Niveau de stock cible` et la `Suggestion système` sont ensuite affichés à l'utilisateur de l'établissement pour l'aider à prendre ses décisions lorsqu'il passe une commande de nouveau stock. Dans l'éditeur de ligne de commande interne, choisissez `Population` comme `Méthode` de prévision : la section `Prévision` affiche la `Population desservie`, le détail du calcul pour chaque calendrier de vaccination, la `Demande mensuelle` et le `Niveau de stock cible` (voir [Commandes internes](/docs/replenishment/internal-orders/)) :

![Détail d'un article de commande interne pour un flacon de BCG affichant le stock total, la suggestion système et le niveau de stock cible](images/io_pop_forecast.png)

#### Configuration

Pour fournir la `Demande prévisionnelle`, le `Niveau de stock cible` et la `Suggestion système`, l'utilisateur doit saisir des indicateurs clés dans le système.

Ceux-ci comprennent :

**Données démographiques du pays**

Vous devez avoir créé un indicateur démographique, puis l'avoir attribué au calendrier de vaccination dans le champ `Cible démographique`
(voir [Gérer > Données démographiques](/docs/manage/demographics) pour configurer un indicateur)

**Programme national de vaccination**

Créez un programme national de vaccination, puis un calendrier de vaccination. Incluez dans le calendrier l'article à prévoir et créez au moins une dose pour ce calendrier.
(voir [Programmes > Vaccinations](/docs/programs/immunisations/))

**Propriétés du dépôt**

Les propriétés suivantes doivent également être configurées :

- Couverture de la population
- intervalle d'approvisionnement
- stock tampon

Voir [Gérer > Propriétés du dépôt](/fr/docs/manage/facilities/#modifier-les-proprietes-de-votre-depot) pour plus de détails.

**Article**

L'article à prévoir doit être désigné comme « vaccin ». Consultez la note sur « Is a vaccine » dans la <a href="https://docs.msupply.org.nz/items:adding_a_new_item?s%5B%5D=vaccine#general_tab">page de documentation</a>.

#### Remarques

**Remarque 1** : lorsqu'une ligne utilise la méthode de prévision `Population` au lieu de `CMM`, la valeur de la CMM reste affichée à l'utilisateur de l'établissement, mais la `Suggestion système` n'utilise pas la valeur de la CMM dans ses calculs. La méthode `Population` n'est disponible que si la préférence est activée, si l'établissement du dépôt a une population desservie et si un calendrier de vaccination couvre l'article.

**Remarque 2** : la `Demande prévisionnelle` est calculée pour le [`Calendrier de vaccination`](/fr/docs/programs/immunisations/#calendriers-de-vaccination), et non pour l'[`Article vaccin`](/docs/catalogue/items/). Cela signifie que les valeurs du `Niveau de stock cible` et de la `Suggestion système` s'appliquent elles aussi au `Calendrier de vaccination`, et non à l'`Article vaccin`.

Il est important de le noter, car plusieurs articles vaccins peuvent être associés à un même calendrier de vaccination. Par conséquent, <i>si une commande est passée pour <u>plusieurs articles vaccins associés au même calendrier de vaccination</u>, le système affichera le même `Niveau de stock cible` et la même `Suggestion système` pour chaque article vaccin de cette commande.</i>

Autrement dit, le système ne tient pas compte du stock en commande pour les _autres_ articles vaccins lorsqu'il affiche une `Suggestion système` pour un article vaccin.

**Remarque 3** : la `Demande prévisionnelle` est affichée sous la forme de la `Demande mensuelle` dans la section `Prévision` de l'éditeur de ligne de commande interne. Les valeurs peuvent aussi être consultées dans le [tableau de bord mSupply](/dashboard/presentation)

![Tableau de la demande prévisionnelle par calendrier de vaccination affichant les doses par mois par dépôt, la cible démographique, le taux de couverture et le taux de perte](images/forecast_demand_grafana.png)
