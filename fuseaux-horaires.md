---
title: Fuseaux horaires : pourquoi des données disparaissaient
---

# Fuseaux horaires : pourquoi des données disparaissaient

Mon pipeline extrait chaque nuit une base source en heure de Paris. AWS EventBridge déclenche AWS Glue, qui écrit dans S3, puis Snowflake charge les fichiers. Pendant des mois, des heures étaient décalées et des données manquaient. Il y avait trois causes, une dans chaque couche.

**Sommaire**

1. [Problème](#probleme)
2. [Causes](#causes)
   - [2.1 Le fuseau du compte Snowflake](#snowflake)
   - [2.2 La conversion dans Glue](#glue)
   - [2.3 EventBridge et l'heure d'hiver](#eventbridge)
3. [Correction](#correction)

<a id="probleme"></a>
## 1. Problème

La source est en heure de Paris, UTC+1 l'hiver et UTC+2 l'été. Chaque couche du pipeline traitait cette information à sa façon. Deux symptômes : des heures décalées d'une ou deux heures dans Snowflake, et des données qui n'arrivaient jamais.

<a id="causes"></a>
## 2. Causes

<a id="snowflake"></a>
### 2.1 Le fuseau du compte Snowflake

À l'insertion, Snowflake lit les timestamps comme de l'UTC et les convertit dans le fuseau du compte. Or ce fuseau a changé cinq fois entre mai et octobre 2025, entre Los Angeles et Paris. Le même fichier ne donnait pas la même heure selon le jour où il était chargé.

<a id="glue"></a>
### 2.2 La conversion dans Glue

Glue écrivait l'heure de Paris telle quelle, sans la convertir en UTC. Snowflake la lisait donc comme de l'UTC. Même avec un compte réglé sur Paris, l'heure était décalée d'une heure l'hiver et de deux heures l'été. Une ligne à 10:00 dans la source arrivait à 11:00 dans la zone Bronze.

<a id="eventbridge"></a>
### 2.3 EventBridge et l'heure d'hiver

Chaque extraction couvre les 24 heures qui précèdent son déclenchement. La planification d'EventBridge était réglée en heure de Paris. Au passage à l'heure d'hiver, fin octobre 2025, son déclenchement est passé de 00:00 à 01:00 UTC. L'extraction de la veille s'arrêtait à 00:00 et celle du jour commençait à 01:00. L'heure entre les deux n'a été extraite par aucune des deux.

<a id="correction"></a>
## 3. Correction

- Glue convertit toutes les dates de Paris vers UTC au moment de l'extraction.
- La planification d'EventBridge est réglée en UTC, donc l'heure de déclenchement ne bouge plus.
- Le fuseau du compte Snowflake reste sur Europe/Paris et personne n'y touche.

Au changement d'heure de mars 2026, EventBridge, encore réglé en heure de Paris, n'a rien déclenché : 2 h n'existait pas ce jour-là. J'ai rattrapé les données à la main. La planification est maintenant en UTC.
