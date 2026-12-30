# ADR 008 : répondre avec trois morceaux, un seuil de 0,35 et des sources vérifiées

Date : 30/12/2026 · Auteurs : Anass Habachi

## Contexte
L'assistant de MaintAI répond aux techniciens à partir de 18 documents. Une réponse inventée peut être dangereuse dans un
atelier : il faut décider ce que le LLM reçoit, comment il cite, et ce qu'il dit quand il ne sait pas. Le modèle
(`qwen2.5:1.5b`) tourne sur un PC sans carte graphique, avec 8 Go de mémoire : chaque morceau de plus allonge l'attente.

Les morceaux font 150 mots (chevauchement 30), la taille demandée au TP9. Mon ADR 007 (TP8) avait retenu 60 mots pour
donner moins de texte au LLM ; les choix ci-dessous sont mesurés avec 150 mots et ne valent que pour cette taille.

## Options étudiées
**k, le nombre de morceaux** (morceaux de 150 mots, 15 questions de `rag_eval/questions.jsonl`, rôle technicien) :

| k | Bon passage trouvé | Mots à lire |
|---|---|---|
| 1 | 10/15 | 150 au plus |
| 2 | 13/15 | 300 au plus |
| 3 | 13/15 | 450 au plus |
| 5 | 15/15 | 750 au plus |

**SCORE_MIN, le score du premier morceau** :

| Question | Score du premier morceau |
|---|---|
| 15 questions du corpus | de 0,415 à 0,733 |
| Capitale du Maroc (hors corpus) | 0,198 |
| Directeur de l'usine (hors corpus) | 0,341 |
| Prix du roulement 6205, technicien (hors corpus pour ce rôle) | 0,394 |
| Batterie de chariot (hors corpus) | 0,488 |
| Couple de serrage, presse 3 (hors corpus) | 0,616 |

1. Seuil à 0,35 : arrête deux questions hors corpus sur cinq avant le LLM, et aucune des 15 bonnes questions.
2. Seuil à 0,40 : en arrêterait trois, mais à 0,015 seulement de la bonne question la plus faible.
3. Seuil plus haut (0,50) : perdrait des bonnes questions, et laisserait quand même passer le couple de serrage (0,616).

**Format des citations** : du texte libre dans la réponse, ou un champ `sources` séparé dans le JSON.

## Décision
- **k = 3.** k = 5 trouve deux réponses de plus, mais donne jusqu'à 750 mots à lire à un petit modèle, alors qu'avec
  trois morceaux une réponse prend déjà de 11 à 43 s. k = 2 fait aussi bien que 3 sur ces 15 questions ; on garde 3 par
  marge, car le jeu de test est petit.
- **SCORE_MIN = 0,35.** Le refus est alors immédiat (environ 2,5 s) et le LLM ne peut rien inventer.
- **Citations : un champ `sources` obligatoire**, une liste de noms de fichiers. Le code retire toute source qui n'est pas
  parmi les morceaux donnés au LLM.
- **Rien de pertinent** (score trop bas, JSON invalide ou aucune source valide) : l'assistant répond exactement
  « Je ne trouve pas la réponse dans les documents. », sans source.

## Conséquences
- Facilite : le technicien peut ouvrir le document cité, et une source inventée n'est jamais affichée.
- Limite : vérifier qu'une source existe ne prouve pas que la réponse en vient. Pour la batterie de chariot, l'assistant a
  donné la durée de recharge et cité `notice_convoyeur.md`, qui n'en parle pas.
- Le score ne sépare pas complètement les bonnes questions des autres : le seuil est un premier filtre, pas une garantie.
- À surveiller : ces scores dépendent du modèle d'embedding et de la taille des morceaux. Si l'un change, il faut refaire
  les mesures. Avec 15 questions, une seule question pèse 7 points.
