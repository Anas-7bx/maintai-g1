# ADR 007 : Taille et chevauchement des morceaux

Date : 23/12/2026 · Auteurs : BAKOUCH Moad

## Contexte
Pour la recherche dans les documents de `corpus/`, chaque fichier Markdown est découpé en morceaux puis vectorisé avec `qwen3-embedding:0.6b`. Il faut choisir la taille des morceaux et le chevauchement pour obtenir une bonne qualité de recherche tout en gardant un contexte raisonnable pour le LLM (`qwen2.5:1.5b`) en séance 11.

## Options étudiées
Mesures sur les 15 questions de `rag_eval/questions.jsonl` :

| Taille, chevauchement | Morceaux | Durée d'index | hit@1 | hit@3 |
|---|---:|---:|---:|---:|
| 30, 10 | 118 | 4 s | 0,53 (8/15) | 0,80 (12/15) |
| 60, 15 | 55 | 4 s | 0,53 (8/15) | 0,87 (13/15) |
| 150, 30 | 22 | 2 s | 0,67 (10/15) | 0,87 (13/15) |

1. **30 mots, chevauchement 10** : morceaux courts (peu de texte à envoyer au LLM en séance 11, environ 90 mots pour 3 morceaux), mais le découpage est trop fin, ce qui coupe les procédures et fait baisser `hit@3` à 0,80.
2. **60 mots, chevauchement 15** : bon compromis sur `hit@3` (0,87) avec un contexte modéré (~180 mots pour 3 morceaux), mais `hit@1` reste à 0,53.
3. **150 mots, chevauchement 30** : meilleur `hit@1` (0,67), meilleur `hit@3` à égalité (0,87) et indexation la plus rapide (22 morceaux en 2 s). En revanche, les morceaux sont plus longs (~450 mots pour 3 morceaux) et certains documents multi-sujets comme `manuel_atelier.md` mélangent plusieurs thèmes dans un même morceau.

## Décision
On retient **150 mots avec un chevauchement de 30 mots**, car c'est la configuration qui donne les meilleurs résultats sur nos mesures (`hit@1 = 0,67` et `hit@3 = 0,87`) tout en gardant un index petit et rapide à reconstruire.

## Conséquences
La recherche place plus souvent le bon passage en première position, et reconstruire l'index ne prend que 2 secondes. En contrepartie, en séance 11, le LLM local devra lire jusqu'à environ 450 mots de contexte (pour `k=3`) au lieu de 90 ou 180 mots, ce qui peut ralentir la génération et ajouter du texte inutile autour de la réponse. Si `qwen2.5:1.5b` devient trop lent ou moins précis avec ce volume, on pourra réduire `k` à 2 ou revenir à 60 mots (chevauchement 15).
