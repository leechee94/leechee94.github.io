---
title: Optimiser le calcul d'une profondeur sur plus d'un milliard de lignes
---

# Optimiser le calcul d'une profondeur sur plus d'un milliard de lignes

Une procédure de mon pipeline calculait la profondeur de chaque ligne d'une table de plus d'un milliard de lignes dans une hiérarchie. Elle utilisait un CTE récursif. Je l'ai remplacée par une boucle.

**Sommaire**

1. [Problème](#probleme)
2. [Solution](#solution)
3. [Vérification](#verification)
4. [Résultats](#resultats)

<a id="probleme"></a>
## 1. Problème

La procédure tournait sur un warehouse 3XL. Elle durait environ 1 min 30, coûtait 1,6 crédit et échouait régulièrement avec une erreur Out of Memory.

Un CTE récursif part d'une requête de base, puis rejoue sa partie récursive jusqu'à avoir atteint tous les niveaux. C'est la méthode habituelle pour parcourir une hiérarchie.

Le problème vient du volume. Pour une récursion, le moteur construit et optimise le plan d'exécution de l'ensemble de la récursion avant de commencer. Sur plus d'un milliard de lignes, cette planification devient très lourde et consomme énormément de mémoire. Le calcul reste rapide, c'est la préparation qui coûte.

<a id="solution"></a>
## 2. Solution

Au lieu de laisser le moteur planifier toute la hiérarchie d'un coup, je traite un niveau de profondeur à la fois dans une boucle WHILE. Chaque tour ne manipule que le niveau en cours, donc la consommation de mémoire reste plus basse.

<a id="verification"></a>
## 3. Vérification

J'ai fait tourner l'ancienne et la nouvelle procédure sur les mêmes données, dans deux tables séparées, et comparé :

- le nombre de lignes ;
- les profondeurs minimale et maximale ;
- le nombre de lignes par profondeur ;
- le nombre de lignes différentes.

Les deux versions n'ont aucune ligne différente.

<a id="resultats"></a>
## 4. Résultats

| | CTE récursif | Boucle |
|---|---|---|
| Warehouse | 3XL | Medium |
| Durée | environ 1 min 30 | environ 4 min |
| Coût | 1,6 crédit | 0,264 crédit |

La boucle est plus lente, mais elle tient sur un warehouse Medium, qui consomme 16 fois moins de crédits par heure qu'un 3XL. Le coût est divisé par 6.
