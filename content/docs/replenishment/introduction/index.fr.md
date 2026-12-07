+++
title = "Flux d'approvisionnement et de distribution"
description = "Réception du stock des fournisseurs."
date = 2025-02-18
updated = 2025-02-18
draft = false
weight = 10
sort_by = "weight"
template = "docs/page.html"

[extra]
toc = true
top = false
+++

### Changements de terminologie

Nous avons modifié certains termes dans Open mSupply pour nous aligner sur les bonnes pratiques du secteur. Nous sommes conscients qu'il faut un peu de temps pour s'y habituer !

### Flux général

Pour une vue d'ensemble des processus de la chaîne d'approvisionnement, pensez à consulter [le chapitre d'introduction](/fr/docs/introduction/introduction/).

{%mermaid ()%}
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FF9a00', 'primaryTextColor': '#000', 'primaryBorderColor': '#00008B', 'secondaryColor': '#FFFFFF', 'secondaryTextColor': '#000', 'secondaryBorderColor': '#FFD7BE', 'lineColor': '#000',  'clusterBkg': '#e1f1fd','tertiaryTextColor':'#000'}}
}%%

flowchart LR
    subgraph s1["**Dépôt destinataire**"]
        n1("Créer une commande interne") --- n2("Envoyer la commande")
        n3("Recevoir la livraison comme **Livraison Entrante**")
    end
    subgraph s2["**Dépôt fournisseur**"]
        n2 --- d1("Recevoir comme réquisition")
        d1 --- d2
        d2("Traiter la réquisition")
        d2 --- d3("Créer et envoyer une Livraison Sortante")
        d3 --- n3
    end
    style s1 fill:#fffacd
{%end%}


### Un flux plus complexe, avec autorisation :

{%mermaid ()%}
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FF9a00', 'primaryTextColor': '#000', 'primaryBorderColor': '#00008B', 'secondaryColor': '#FFFFFF', 'secondaryTextColor': '#000', 'secondaryBorderColor': '#FFD7BE', 'lineColor': '#000',  'clusterBkg': '#e1f1fd','tertiaryTextColor':'#000'}}
}%%

flowchart TD
  subgraph s1["**Dépôt fournisseur**"]
  A["Réquisition client reçue"] --> B["Examiner la réquisition avec le module d'autorisation"]
  B -->|"Approuvée"| C["Générer la livraison"]
  B -->|"Rejetée"| X["Prévenir le client et arrêter le processus"]
  C --> D["Imprimer la liste de prélèvement"]
  D --> E["Prélever les marchandises"]
  E -->|"Vérifié et correct"| F["Organiser le transport"]
  E -->|"Écarts entre
   liste de prélèvement
   et
   stock physique ?"| Y["Résoudre les problèmes et réessayer"]
  Y -->E
  F --> G["Passer la livraison au statut _Expédié_"]
  end
  G --> H["Contrôler la livraison"]
  
subgraph s2["**Dépôt destinataire**"]
  H -->|"Acceptée"| I["Mettre à jour le stock et prévenir le client"]
  H -->|"Rejetée"| Z["Signaler le problème et retourner au fournisseur"]
  I --> J["Finaliser la Livraison Entrante"]
  J --> K["Fin du processus"]
  end
  style s2 fill:#fffacd


{%end%}


### Si un dépôt s'approvisionne auprès de fournisseurs locaux sans utiliser de commandes d'achat

Les petits sites ne souhaitent souvent pas suivre les procédures d'achat formelles qu'exigent les commandes d'achat et les bons de réception, et commandent auprès de fournisseurs locaux. Pour eux, le flux peut être le suivant :

{%mermaid ()%}

%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FF9a00', 'primaryTextColor': '#000', 'primaryBorderColor': '#00008B', 'secondaryColor': '#FFFFFF', 'secondaryTextColor': '#000', 'secondaryBorderColor': '#FFD7BE', 'lineColor': '#000',  'clusterBkg': '#e1f1fd','tertiaryTextColor':'#000'}}
}%%

flowchart TB
    subgraph s1["**Dépôt commanditaire**"]
        n2("Envoyer la commande par e-mail, téléphone ou message")
        n3("Recevoir les marchandises et la facture du fournisseur") --- n4("Comparer les quantités à la facture du fournisseur et aux quantités commandées")
        n4 --- n5("Saisir les articles, quantités, etc. de la Livraison Entrante")
        n5 --- n6("Passer la livraison au statut Reçu ou Vérifié pour faire entrer les marchandises en stock, prêtes à être distribuées")
    end
    subgraph s2["**Fournisseur**"]
        n2 --- d1("Recevoir la commande")
        d1 --- d2
        d2("Traiter la commande")
        d2 --- d3("Envoyer les marchandises")
        d3 --- n3
    end
    style s1 fill:#fffacd

{%end%}
