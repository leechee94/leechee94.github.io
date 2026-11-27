---
title: Un tableau de bord serverless pour surveiller un pipeline
---

# Un tableau de bord serverless pour surveiller un pipeline

Chaque jour, je dois vérifier des jobs AWS Glue, des tasks Snowflake, des extractions et des contrôles. Pour tout voir au même endroit, j'ai construit un tableau de bord avec AWS Lambda et S3, sans serveur à maintenir.

Voici une reproduction avec des données fictives. Les cases du calendrier sont cliquables, et on peut commenter un incident ou le marquer comme résolu. [Ouvrir en plein écran](demo-supervision.html)

<iframe src="demo-supervision.html" title="Démo du tableau de bord de supervision" loading="lazy" style="width:100%;height:900px;border:1px solid #8b949e;border-radius:8px;"></iframe>

**Sommaire**

1. [Objectif](#objectif)
2. [Architecture](#architecture)
3. [Historique](#historique)
4. [Calendrier](#calendrier)

<a id="objectif"></a>
## 1. Objectif

- un lien et un mot de passe partagé ;
- le statut jour par jour des jobs Glue et des tasks Snowflake ;
- aucune dépendance à la messagerie ;
- une mise à jour automatique chaque matin.

<a id="architecture"></a>
## 2. Architecture

Chaque matin, Snowflake exporte l'état de ses tasks vers S3. Une Lambda lit cet export et l'historique des exécutions Glue, puis écrit un snapshot dans S3. La même Lambda sert la page, derrière un mot de passe.

<a id="historique"></a>
## 3. Historique

Glue ne garde l'historique de ses exécutions que 90 jours. Pour ne rien perdre, la Lambda écrit un fichier par jour et par source dans S3. Seuls les deux derniers jours sont réécrits à chaque rafraîchissement, les autres restent figés. Si le snapshot est perdu, il est reconstruit à partir de ces fichiers.

<a id="calendrier"></a>
## 4. Calendrier

Le contrôle des tasks par mail ne voit que les échecs. Une task qui ne s'est pas lancée ne laisse aucune trace. Pour la voir, le tableau de bord connaît la planification de chaque task et affiche, jour par jour :

- ✓ réussi ;
- ✓ réussi après relance ;
- ✕ échec ;
- ! attendu mais absent ;
- · non planifié.

Une nouvelle task s'ajoute avec une ligne dans la table des tasks surveillées et une ligne dans la liste des planifications.
