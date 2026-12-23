# ADR 004 : Choix du modèle et du seuil d'alerte

Date : 23/12/2026 · Auteurs : BAKOUCH Moad

## Contexte
MaintAI prédit les pannes machines à partir de relevés de capteurs. Comme une panne ratée coûte bien plus cher qu'une fausse alerte, le critère prioritaire est le recall (part des vraies pannes détectées), tout en évitant une precision trop basse qui noierait les techniciens sous les fausses alertes. Les pannes représentent environ 13,6 % des relevés, donc l'accuracy seule ne suffit pas (le baseline atteint déjà 0.864 sans détecter aucune panne).

Les essais ont été enregistrés dans MLflow (`maintai`) sur la version v1 des données (`data_md5` = `b7fec4274774842dc1f48202c6013490`, 4000 relevés d'entraînement, 1000 de test).

## Options étudiées

| Option | run_id (8 car.) | recall | precision | accuracy |
|---|---|---|---|---|
| Régression logistique, C = 1.0, seuil 0.3 (défaut) | `bf02a272` | 0.750 | 0.622 | 0.904 |
| Régression logistique, C = 0.01, seuil 0.3 | `2ed743d9` | 0.691 | 0.653 | 0.908 |
| Régression logistique, C = 1.0, seuil 0.2 | `4c11eb8d` | 0.838 | 0.543 | 0.882 |
| Régression logistique, C = 1.0, seuil 0.15 | `f7b584f4` | 0.875 | 0.500 | 0.864 |
| Forêt aléatoire, seuil 0.3 | `4563749e` | 0.728 | 0.562 | 0.886 |

1. Régression logistique par défaut (`seuil = 0.3`) : équilibrée, mais laisse passer un quart des pannes (`recall = 0.750`).
2. Régression logistique avec `C = 0.01` : meilleure precision (0.653), mais le recall chute à 0.691.
3. Régression logistique avec `seuil = 0.2` : bon saut de recall à 0.838 en gardant une precision au-dessus de 0.50 (0.543).
4. Régression logistique avec `seuil = 0.15` : recall à 0.875, mais une alerte sur deux est fausse (`precision = 0.500`) et l'accuracy descend au niveau du baseline (0.864).
5. Forêt aléatoire (`--model forest`) : plus lourde et moins performante que la régression logistique sur les deux métriques (`recall = 0.728`, `precision = 0.562`).

## Décision
On retient la **régression logistique (`C = 1.0`) avec le seuil `0.2`** (run MLflow `4c11eb8d5bcf426a8b1a0291cd1f95a3`, données v1 `b7fec4274774842dc1f48202c6013490`).

C'est le meilleur compromis pour MaintAI : on gagne presque 9 points de recall par rapport au seuil 0.3 sans descendre à 50 % de fausses alertes comme au seuil 0.15.

## Conséquences
On accepte davantage de fausses alertes (precision 0.543 au lieu de 0.622), ce qui génère quelques vérifications inutiles mais réduit nettement les pannes non détectées. Le modèle reste léger, rapide et traçable grâce à MLflow (`scikit-learn==1.8.0`) et DVC (`data_md5`). Lors du passage à un nouveau jeu de données (comme la v2, `31ef5ebb`), il faudra réévaluer le seuil sur un jeu de test commun avant de remplacer le modèle en service.
