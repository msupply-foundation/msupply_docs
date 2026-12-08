+++
title = "Support"
description = "Un problème ? Voici quelques outils pour vous aider."
date = 2022-05-17
updated = 2026-12-08
draft = false
weight = 5
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

La section Support fournit quelques outils de dépannage et d'assistance pour une installation Open mSupply.

## Consulter le journal du serveur

Pour consulter le journal du serveur, allez dans `Paramètres` dans la partie inférieure du panneau de navigation :

![Paramètres : navigation](../images/admin_nav_fr.png)

Vous verrez la section `Support` sous les paramètres de synchronisation. Cliquez dessus pour afficher les options.

<div class="note">Vous devez disposer de la permission <code>Accès à l'administration du serveur</code> (<code>Access server administration</code>), comme indiqué sur la page <a href="../permissions/">Permissions</a></div>

![Support : journal du serveur](images-fr/support_server_log.png)

La section Support vous permet de consulter les fichiers journaux du serveur et de télécharger votre base de données à des fins d'assistance. Elle liste également les plugins installés pour cette application, sous `Plugins installés`.

Le bouton `Afficher` ouvre une nouvelle fenêtre qui vous permet de sélectionner le fichier journal à consulter. Les journaux proposés dans la liste déroulante `Journal de serveur` sont tous les journaux actuellement disponibles sur le serveur, y compris les anciens fichiers journaux compressés (`.gz`).

![Support : sélection du journal](images-fr/support_select_log.png)

<div class="note">Notez que la journalisation doit être activée pour pouvoir consulter les journaux !</div>

Pour activer la journalisation, la section `logging` doit figurer dans le fichier de configuration `local.yaml` du serveur. En voici un exemple :

```
logging:
#   one of: All | Console | File
  mode: Console
#   one of:  Error | Warn | Info (default) | Debug | Trace
  level: Info
  directory: log
  filename: remote_server.log
  max_file_count: 10
  max_file_size: 1
```

Une fois le fichier journal sélectionné, son contenu est chargé. Cela peut prendre un peu de temps si le journal est volumineux !

![Support : chargement du journal](images/support_log_loading.png)

Une fois le chargement terminé, vous verrez le contenu texte du journal :

![Support : contenu du journal](images-fr/support_log_contents.png)

Si le journal est trop volumineux pour être affiché en entier, seules ses entrées les plus récentes sont affichées, avec un avertissement au-dessus du texte. Cliquez sur `Sauvegarder` pour enregistrer le fichier journal complet, ou sur `Copier dans le presse-papier` pour copier le texte affiché. Cliquez sur `OK` pour fermer la fenêtre.

Pour télécharger la base de données, cliquez sur le bouton `Télécharger`. Vous trouverez ce téléchargement dans votre dossier de téléchargements.

![Support : télécharger la base de données](images-fr/download_database.png)
