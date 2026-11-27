---
title: Un tableau de bord partagé entre data analysts et data engineers
---

# Un tableau de bord partagé entre data analysts et data engineers

Pour valider la zone Argent, les data analysts testent le modèle avec leurs propres requêtes. Quand ils trouvent une anomalie, il faut savoir quelle requête la montre, qui la traite et dans quelle version elle est corrigée. J'ai construit un tableau de bord où les data analysts et les data engineers échangent directement.

Voici une reproduction avec des données fictives. Le bouton « Voir en tant que » permet de passer d'un rôle à l'autre. [Ouvrir en plein écran](demo-suivi.html)

<iframe src="demo-suivi.html" title="Démo du tableau de bord de suivi des anomalies" loading="lazy" style="width:100%;height:780px;border:1px solid #8b949e;border-radius:8px;"></iframe>

**Sommaire**

1. [Signaler](#signaler)
2. [Traiter](#traiter)
3. [Suivre](#suivre)

<a id="signaler"></a>
## 1. Signaler

Le data analyst crée lui-même une anomalie avec un formulaire. Il indique un titre, l'impact, le produit concerné, la requête SQL qui reproduit le problème, et ce qu'elle renvoie par rapport à ce qui était attendu.

Un guide dans le formulaire explique comment décrire une anomalie. Il interdit de copier des données personnelles, bancaires ou de santé : les identifiants doivent être masqués.

<a id="traiter"></a>
## 2. Traiter

Les anomalies sont dans une liste que l'on filtre par statut, par statut côté data analyst, par version découverte et par version corrigée. Chaque anomalie a sa fiche, avec la requête, son résultat, la correction et les commentaires.

Le data engineer commente, change le statut et indique la version où l'anomalie est corrigée. Il est le seul à pouvoir modifier le statut et les versions. Le data analyst renseigne de son côté un statut OK ou KO.

<a id="suivre"></a>
## 3. Suivre

Chaque changement de statut est enregistré avec sa date et son auteur. À l'ouverture de la page, un encart liste ce qui a changé depuis la dernière visite : nouvelles anomalies, changements de statut, commentaires.

Les anomalies de la source sont dans une liste séparée de celles du modèle. Les versions du modèle ont leur onglet, avec leurs changements, et un autre onglet permet aux data analysts de publier leurs rapports de recette.