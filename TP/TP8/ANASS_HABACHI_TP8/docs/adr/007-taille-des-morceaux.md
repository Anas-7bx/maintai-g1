# ADR 007 : découper les documents en morceaux de 60 mots, avec 15 mots de chevauchement

Date : 23/12/2026 · Auteurs : Anass Habachi

## Contexte
MaintAI doit retrouver le passage d'un document qui répond à la question d'un technicien. La taille des morceaux décide
de ce que la recherche peut trouver, et de la quantité de texte que le LLM devra lire en séance 11. Or le LLM tourne en
local, sur un PC sans carte graphique et avec 8 Go de mémoire : chaque mot à lire allonge la réponse.

## Options étudiées
Mesures sur les 17 documents de `corpus/` et les 15 questions de `rag_eval/questions.jsonl`, avec
`qwen3-embedding:0.6b` :

| Taille, chevauchement | Morceaux | Index (s) | hit@1 | hit@3 | Mots à lire pour 3 morceaux |
|---|---|---|---|---|---|
| 30, 10 | 118 | 73 | 0,53 (8/15) | 0,80 (12/15) | 90 au plus |
| 60, 15 | 55 | 62 | 0,60 (9/15) | 0,87 (13/15) | 180 au plus |
| 150, 30 | 22 | 48 | 0,67 (10/15) | 0,87 (13/15) | 450 au plus |

1. **30 mots, chevauchement 10** : le moins de texte à lire, mais les moins bons scores et l'index le plus long à
   construire. La réponse est souvent séparée de son contexte.
2. **60 mots, chevauchement 15** : le même hit@3 que 150 mots, avec 2,5 fois moins de texte à lire. En revanche, le
   hit@1 est plus faible, et une réponse peut perdre le titre de son document au découpage.
3. **150 mots, chevauchement 30** : le meilleur hit@1 et l'index le plus rapide. Mais la plupart des documents tiennent
   alors en un seul morceau : la recherche rend presque un document entier, et un long document comme
   `manuel_atelier.md` mélange plusieurs sujets dans un même morceau.

## Décision
**60 mots, avec un chevauchement de 15 mots.** Le LLM lira les trois premiers morceaux : c'est donc le hit@3 qui compte
le plus, et il est égal à celui de 150 mots (0,87). À résultat égal, on choisit la taille qui donne le moins de texte à
lire sur un PC sans carte graphique.

## Conséquences
- Facilite : des consignes courtes en séance 11, et une source plus précise à montrer au technicien. C'est aussi la
  valeur par défaut de `maintai.rag.index` : il n'y a pas d'option à retenir.
- Coûte : le premier morceau n'est le bon que 9 fois sur 15, il faut donc garder k = 3. Pour 2 questions sur 15, le bon
  passage n'est pas dans les trois premiers : le LLM n'aura pas la réponse sous les yeux et devra pouvoir dire qu'il ne
  sait pas.
- À surveiller : avec 15 questions, une seule question change le score de 0,07. L'écart de hit@1 entre 60 et 150 mots
  tient à une question : il faudra refaire la mesure avec plus de questions, ou si le corpus grandit. Tout changement
  de taille ou de modèle d'embedding impose de reconstruire l'index.
- Piste : ajouter le titre du document au début de chaque morceau, pour les réponses séparées de leur titre (comme la
  vidange de la presse hydraulique).
