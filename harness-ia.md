---
title: Rendre un agent IA fiable sur un SI legacy
---

# Rendre un agent IA fiable sur un SI legacy

Je suis Data Engineer dans un groupe d'assurance. Notre SI compte plus de 1 000 tables et beaucoup de règles métier ne sont écrites nulle part. J'utilise Claude Code pour écrire mes requêtes SQL, mes procédures et mes scripts.

**Sommaire**

1. [Problème](#probleme)
2. [Solution](#solution)
   - [2.1 Base de connaissance](#base-de-connaissance)
   - [2.2 Règles de travail](#regles-de-travail)
   - [2.3 Garde-fous](#garde-fous)
3. [Résultats](#resultats)
4. [Limites](#limites)

<a id="probleme"></a>
## 1. Problème

Le SQL que l'agent produit tourne presque toujours, mais le résultat est souvent faux sans que rien ne le montre. Pour compter les contrats actifs, par exemple, il faut savoir que :

- une ligne peut exister en plusieurs versions, et il faut prendre la bonne ;
- des contrats de test traînent au milieu des vrais ;
- certaines suppressions dans la source ne laissent aucune trace ;
- les dates ne sont pas toutes dans le même fuseau horaire.

Rien de ça n'est dans le schéma. L'agent ne peut pas le deviner, donc il compte tout. Pour éviter ça, j'ai construit un harness autour de l'agent.

<a id="solution"></a>
## 2. Solution

<a id="base-de-connaissance"></a>
### 2.1 Base de connaissance

Environ 70 documents. On y trouve les règles de calcul du solde, de la prime et du portefeuille, la façon de choisir la bonne version d'une ligne, les contrats de test à exclure, les incohérences connues de la source et les procédures d'exploitation. Une bonne partie n'existait que dans ma tête.

Structure :

```
wiki/
├── index.md                    à lire en premier
├── regles/                     règles métier
│   ├── version_valide.md       bonne version d'une ligne
│   ├── contrat_portefeuille.md
│   ├── contrat_test.md
│   ├── groupe_de_produit.md
│   └── flux/                   solde, prime annuelle, bilan
├── source/                     SI source
│   ├── schema.md               683 tables
│   ├── historisation.md
│   └── bizarreries.md          incohérences connues
├── refs_sql/                   27 requêtes de référence
├── data_pipeline.md
├── aws/
│   ├── notif_glue_fail_workflow.md
│   └── protocole_execution_manuelle_jobs.md
├── new_tables/
│   └── new_tables_workflow.md
├── snowflake/
│   ├── brz.md  versions_brz.md  journal_incident.md
│   ├── slv.md  slv_dictionnaire.md  slv_mcd.md
│   ├── lnk_historisation.md
│   ├── procedures/             workflow.md + 15 procédures
│   ├── rattrapage/
│   └── gld/                    une fiche par produit
│       ├── contrat.md  encaissements.md  prestations.md  …
│       └── contrat/  encaissements/  …
├── control/
│   ├── dashboard_workflow.md
│   ├── ctrl_extract_daily_workflow.md
│   ├── ctrl_tsk_workflow.md
│   ├── ctrl_supprime_workflow.md
│   └── roles_checklist.md
└── extraction/                 une fiche par extraction
    ├── extraction.md  extractions_mapping.md  extraction_ajout.md
    ├── workflow_extractions.html
    └── recouvrement/
```

À chaque session, l'agent lit d'abord `index.md`, puis les trois règles de base qu'il indique :

1. `source/historisation.md` : sens des dates d'historique de la source ;
2. `regles/version_valide.md` : comment garder la bonne version d'une ligne ;
3. `source/schema.md` : tables, colonnes et liens, à vérifier au lieu de deviner.

Le reste est lu selon la question.

<a id="regles-de-travail"></a>
### 2.2 Règles de travail

Un fichier lu au début de chaque session. Il impose par exemple de :

- lire `index.md` et les règles de base avant toute requête ;
- montrer la liste des règles appliquées avant d'écrire le SQL ;
- s'arrêter et poser la question quand une règle ou une valeur est inconnue, au lieu de supposer ;
- dire clairement quand je me trompe, preuve à l'appui, au lieu d'aller dans mon sens.

<a id="garde-fous"></a>
### 2.3 Garde-fous

La charte IA du groupe interdit de donner à un outil d'IA des données de santé, bancaires ou personnelles de clients. Un script lit l'en-tête de chaque fichier avant que l'agent l'ouvre, bloque les fichiers sensibles et me demande confirmation pour les cas douteux.

L'agent n'a pas accès à la base. Il écrit, j'exécute et je vérifie.

<a id="resultats"></a>
## 3. Résultats

| Travail | Avant | Avec le harness |
|---|---|---|
| Tâche déjà faite une fois | 1 à 2 heures | quelques minutes |
| Travail nouveau | quelques heures à quelques jours | moins d'une journée |
| Supervision : contrôles quotidiens, alertes mail, tableau de bord | quelques jours | moins d'une demi-journée |

Estimations sur sept semaines d'usage.

Le meilleur exemple reste les encaissements. J'ai décrit les règles de calcul pour un produit. Pour le produit suivant, l'agent a repris la même logique presque sans effort et les montants concordaient en grande partie.

Avec ce harness, j'ai reconstruit les fichiers mensuels que la DSI envoie aux assureurs : contrats, encaissements et prestations, pour 7 produits. Pour les valider, j'ai comparé ma version et celle de la DSI ligne par ligne, soit environ 350 000 lignes. À chaque fois que les deux versions donnaient une valeur différente, j'ai vérifié dans la source laquelle avait raison.

Sur l'ensemble de ces différences, moins de 0,2 % venaient d'une erreur de mon code. Plus de 80 % venaient du fichier de la DSI : une erreur, ou une règle que la DSI n'a pas documentée. Le reste vient de la source, de chargements en retard dans notre entrepôt, ou n'est pas encore tranché.

<a id="limites"></a>
## 4. Limites

- L'agent présente une erreur avec la même assurance qu'une bonne réponse. C'est ce qui rend les erreurs dangereuses : elles donnent envie de ne pas vérifier.
- Il a un biais de complaisance : il va dans le sens de la question et de mes hypothèses. J'ai demandé à l'agent de réfuter des recommandations qu'il venait d'écrire. Il a trouvé une objection valable pour chacune, sans rien de nouveau. Quand il objecte de lui-même, c'est faiblement et sans trancher.
- Les règles écrites ne sont pas toujours respectées. La base de connaissance diminue les erreurs mais ne les fait pas disparaître.
- Quand il tourne en rond sur un problème, c'est rarement le code. En général il manque une règle métier que personne n'a encore tranchée.
- Dès qu'il a le droit d'exécuter, une erreur devient un fait accompli. J'ai eu un incident de suppression de fichiers. C'est pour ça qu'il ne touche pas à la base.

Ce harness m'a demandé du temps et il faut l'entretenir. Sans lui, l'outil me ferait gagner beaucoup moins.
