# ADR 004 : choix du modèle et du seuil d'alerte

Date : 16/12/2026 · Auteurs : MOUSTAGHFIR Ahmed Yassine

## Contexte

MaintAI doit signaler une panne avant qu'elle n'arrive. Rater une panne coûte plus cher qu'une fausse alerte : on regarde d'abord le recall. Les pannes sont rares (13,6 % des 5 000 relevés). Un modèle qui ne prédit jamais de panne a déjà une accuracy de 0,864 et un recall de 0. L'accuracy seule ne suffit donc pas.

Les runs ci-dessous sont dans MLflow, expérience `maintai`, sur la même version des données. Empreinte DVC et paramètre `data_md5` : `73e0b7cb3c6f795c70c3ddf970b99c15`. Découpage : 4 000 relevés d'entraînement, 1 000 de test.

## Options étudiées

| Option | run_id | recall | precision | accuracy |
|---|---|---|---|---|
| Régression logistique, C = 1,0, seuil 0,3 | `af0109134efc44fd86e3498f2cf0cdcd` | 0,750 | 0,622 | 0,904 |
| Régression logistique, C = 0,01, seuil 0,3 | `9b260430f4e54f8f908eeefffef72e13` | 0,691 | 0,653 | 0,908 |
| Régression logistique, C = 1,0, seuil 0,2 | `5fa71eb61e874d85acfe5ce3e9d27073` | 0,838 | 0,543 | 0,882 |
| Régression logistique, C = 1,0, seuil 0,15 | `1f475602427a4ff6bc3b16528e11e687` | 0,875 | 0,500 | 0,864 |
| Forêt aléatoire, 200 arbres, seuil 0,3 | `a615a614e4ee40998e96bbb2ae75af73` | 0,728 | 0,562 | 0,886 |

1. Seuil 0,3 : bon équilibre, mais une panne sur quatre n'est pas vue.
2. C = 0,01 : moins de fausses alertes, et encore plus de pannes ratées.
3. Seuil 0,2 : recall 0,838, un peu plus d'une alerte sur deux est une vraie panne.
4. Seuil 0,15 : le meilleur recall, mais la precision tombe à 0,500 et l'accuracy rejoint le baseline.
5. Forêt : plus lourde, et moins bonne que la régression logistique au seuil 0,3.

## Décision

On retient la régression logistique, C = 1,0, seuil 0,2.

- Run MLflow : `5fa71eb61e874d85acfe5ce3e9d27073`
- Données : `data_md5` = `73e0b7cb3c6f795c70c3ddf970b99c15` (commit local `efc5d6f`, données v1)

C'est le meilleur compromis mesuré. Le recall passe de 0,750 à 0,838. La precision reste au-dessus de 0,5. Le seuil 0,15 gagne encore un peu de recall, mais une alerte sur deux est fausse.

## Conséquences

On accepte plus de fausses alertes (precision 0,543 au lieu de 0,622). Une fausse alerte, c'est une inspection inutile. Une panne ratée coûte plus cher. Le modèle reste simple. MLflow garde le run, les métriques et `scikit-learn==1.8.0`. DVC retrouve les données avec le md5.

Il faudra surveiller le nombre de fausses alertes en vrai. Sur la v2 des données (8 000 relevés, md5 `93fdeef2cac1893c4f720c16457eea75`, run `1303a3e810d1459591426490c5156ef4`, seuil 0,2), le recall mesuré est 0,824 et la precision 0,567. On ne dit pas que la v2 est meilleure : le jeu de test n'est pas le même.
