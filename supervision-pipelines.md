---
title: Un tableau de bord serverless pour surveiller un pipeline
---

# Un tableau de bord serverless pour surveiller un pipeline

Pour surveiller le pipeline, il fallait regarder à plusieurs endroits : les jobs dans AWS, les tasks dans Snowflake, chacun avec son interface. J'ai construit une page unique, avec AWS Lambda et S3 et sans serveur à maintenir. Elle réunit ce dont un data engineer a besoin pour chaque plateforme : le statut de chaque job et de chaque task, le journal des incidents, les versions et le fonctionnement du pipeline. Les statuts se mettent à jour chaque matin, le journal des incidents et les versions à chaque push Git.

Voici une reproduction avec des données fictives. Les cases du calendrier sont cliquables, et on peut commenter un incident ou le marquer comme résolu.

<a href="demo-supervision.html" style="display:inline-block;padding:8px 16px;background:#1f6feb;color:#fff;border-radius:6px;text-decoration:none;font-weight:600;">Ouvrir la démo</a>

**Sommaire**

1. [Objectif](#objectif)
2. [Architecture](#architecture)
3. [Historique](#historique)
4. [Calendrier](#calendrier)

<a id="objectif"></a>
## 1. Objectif

- le statut jour par jour des jobs Glue et des tasks Snowflake, au même endroit ;
- pour chaque plateforme, le journal des incidents, les versions et la description du fonctionnement ;
- aucune dépendance à la messagerie ;
- des mises à jour automatiques : les statuts chaque matin, le journal des incidents et les versions à chaque push Git.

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
