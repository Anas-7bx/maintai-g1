# ADR 007 : taille des morceaux pour la recherche

Date : 23/12/2026 · Auteurs : Groupe G1, Habbaz Adnane

## Contexte

La recherche RAG découpe les documents avant de calculer leurs embeddings. La taille des morceaux influence la précision de la recherche, le nombre de vecteurs et le temps de construction.

## Options étudiées

1. Morceaux de 30 mots, chevauchement de 15 : 150 morceaux, passages très ciblés, construction en 75 s.
2. Morceaux de 150 mots, chevauchement de 30 : 22 morceaux, davantage de contexte, construction en 3 s.

## Décision

Retenir des morceaux de 150 mots avec un chevauchement de 30. Sur les 15 questions du jeu d'évaluation, cette taille obtient un hit@1 de 0,67 et un hit@3 de 0,87, contre respectivement 0,60 et 0,73 pour 30 mots.

## Conséquences

La taille de 150 mots améliore les deux scores et réduit fortement le temps de construction sur ce corpus. Elle peut toutefois rendre certains passages plus longs et moins ciblés; il faudra surveiller les questions ratées et la qualité des réponses lorsque le corpus grandira.
