# ADR 009 : un seuil d'alerte de 0,15, choisi par le coût

Date : 30/12/2026 · Auteurs : Anass Habachi

## Contexte
Le modèle rend une probabilité ; il faut un seuil pour décider d'une alerte. Le seuil par défaut est
resté à 0,30, et mon ADR 004 (TP5) avait retenu 0,20 en jugeant à l'œil. Or les deux erreurs n'ont pas le même prix : une panne ratée coûte 10 000 DH, une fausse alerte 1 500 DH (coûts donnés par l'énoncé).

## Options étudiées
Mesures sur les 1 000 relevés de test, qui contiennent 136 pannes :

| Seuil | Alertes | Fausses alertes | Pannes ratées | Rappel | Précision | Coût (DH) |
|---|---|---|---|---|---|---|
| 0,30 (avant) | 164 | 62 | 34 | 0,750 | 0,622 | 433 000 |
| 0,35 (meilleur F1 : 0,683) | 151 | 53 | 38 | 0,721 | 0,649 | 459 500 |
| 0,20 (ADR 004) | 210 | 96 | 22 | 0,838 | 0,543 | 364 000 |
| **0,15 (le moins cher)** | **238** | **119** | **17** | **0,875** | **0,500** | **348 500** |

1. **Garder 0,30** : moins d'alertes, mais une panne sur quatre est ratée.
2. **Le meilleur F1, 0,35** : bon équilibre entre rappel et précision, mais il ne tient pas compte des prix. C'est le plus cher
   des quatre.
3. **Le choix de l'ADR 004, 0,20** : proche du moins cher, mais 5 pannes de plus sont ratées qu'à 0,15.
4. **Le moins cher, 0,15** : deux fois moins de pannes ratées qu'à 0,30, mais une alerte sur deux est fausse.

Le calcul théorique donne 1 500 / (1 500 + 10 000) = 0,130, ce qui confirme qu'il faut un seuil bas.

## Décision
Cet ADR remplace le seuil de l'ADR 004. Le seuil par défaut devient **0,15** (`MAINTAI_THRESHOLD` dans `maintai/config.py`). C'est le moins cher des 19 seuils testés
(de 0,05 à 0,95, par pas de 0,05). Il économise 84 500 DH pour 1 000 relevés par rapport à 0,30.

## Conséquences
- **Pour l'atelier :** 74 alertes de plus pour 1 000 relevés (238 au lieu de 164), et 17 pannes ratées au lieu de 34.
- **Risque :** avec une alerte sur deux fausse, l'équipe peut finir par ne plus y croire. Il faut suivre ce qu'elle en fait.
- **Précision du choix :** le pas de 0,05 est large. À 0,13, le coût mesuré est de 332 500 DH, un peu plus bas. On garde 0,15,
  qui donne moins d'alertes (238 contre 258) ; l'écart tient à quatre pannes, ce qui est peu pour conclure.
- **Limite :** le seuil a été choisi et mesuré sur le même jeu de test, donc le coût annoncé est un peu optimiste. Sur les
  4 000 relevés d'entraînement, le moins cher est aussi 0,15.
- **À refaire** si les coûts, les données ou le modèle changent. Avec une fausse alerte à 3 000 DH, le moins cher serait 0,20.
- Un modèle déjà entraîné garde son ancien seuil dans `model_info.json` : il faut relancer `python -m maintai.train`.
- Le test `test_qualite_minimale_au_seuil_choisi` bloque la CI si le rappel passe sous 0,85 ou la précision sous 0,45.
