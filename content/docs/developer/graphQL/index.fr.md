+++
title = "API GraphQL"
description = "Intégration avec Open mSupply à l'aide de l'API GraphQL"
date = 2024-06-27T18:20:00+00:00
updated = 2026-12-08
draft = false
weight = 7
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
+++

<style>
    img.d { display: none }
    body.dark img.l { display: none }
    body.dark img.d { display: block }
    </style>

## GraphQL

En interne, nous utilisons [GraphQL](https://graphql.org/) comme couche d'API. Cela offre une grande flexibilité et permet à un développeur de rédiger des requêtes spécifiques sans qu'il soit nécessaire de modifier le produit principal.

Pour plus de détails sur GraphQL lui-même, consultez le lien ci-dessus.

## Documentation

Notre API est documentée en interne. Vous pouvez accéder à votre instance de serveur locale avec l'URL `/graphql` pour consulter l'API et interagir avec elle. Si vous n'avez pas d'instance locale, vous pouvez aussi explorer le [serveur de démonstration](https://demo-open.msupply.org/graphql).

Pour ouvrir le panneau de documentation, cliquez sur le bouton Docs dans la barre latérale, à gauche de l'environnement GraphiQL :

<p>
    <img alt="Bouton Docs" src="images-fr/api_docs_button_dark.png" class="d" />
    <img alt="Bouton Docs" src="images-fr/api_docs_button.png" class="l" />
</p>

Cela ouvre le panneau, qui vous permet d'explorer plus en détail les points de terminaison et les structures disponibles :

<p>
    <img alt="Documentation" src="images-fr/api_docs_dark.png" class="d" />
    <img alt="Documentation" src="images-fr/api_docs.png" class="l" />
</p>

L'instance locale utilise une version intégrée de l'environnement GraphiQL. GraphiQL a ses propres thèmes clair et sombre, que vous pouvez changer dans sa boîte de dialogue de paramètres (le bouton en forme d'engrenage en bas de la barre latérale). Vous pouvez utiliser d'autres outils, comme l'[explorateur GraphiQL en ligne](https://graphiql-online.com/), en y saisissant l'URL du serveur.

## Pour commencer

L'API exige que vous soyez connecté. Dans l'environnement de test, cette procédure a été simplifiée pour vous. Vous pouvez cliquer sur le bouton Login dans la barre latérale :

<p>
    <img alt="Bouton Login" src="images-fr/api_login_button_dark.png" class="d" />
    <img alt="Bouton Login" src="images-fr/api_login_button.png" class="l" />
</p>

pour afficher le formulaire de connexion :

<p>
    <img alt="Formulaire de connexion" src="images-fr/api_login_form_dark.png" class="d" />
    <img alt="Formulaire de connexion" src="images-fr/api_login_form.png" class="l" />
</p>

Une fois que vous avez saisi vos informations et que vous êtes connecté, vous pouvez utiliser les autres méthodes de l'API, dans la limite des permissions de l'utilisateur avec lequel vous êtes connecté.

Pour vous aider, vous pouvez créer des requêtes à l'aide de la fonction _explorer_. Cliquez sur le bouton Explorer dans la barre latérale pour commencer :

<p>
    <img alt="Bouton Explorer" src="images-fr/api_explorer_button_dark.png" class="d" />
    <img alt="Bouton Explorer" src="images-fr/api_explorer_button.png" class="l" />
</p>

À partir de là, vous pouvez ajouter des requêtes (queries) et des mutations, et saisir des valeurs pour les créer et les exécuter sur le serveur. Essayez et commencez à explorer !
