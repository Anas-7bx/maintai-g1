# ADR 007 : taille des morceaux de l'index

Date : 16/12/2026 · Auteurs : MOUSTAGHFIR Ahmed Yassine

## Contexte

MaintAI doit retrouver, dans les notices, le passage qui répond à une question de technicien. Le passage est un morceau de document. En séance 11, le LLM lira les morceaux trouvés pour rédiger la réponse. Il faut choisir la taille et le chevauchement avant cette séance. Les mesures ci-dessous ont été faites sur ce PC (Ollama, `qwen3-embedding:0.6b`, 15 questions de `rag_eval/questions.jsonl`), après la prédiction.

## Options étudiées

1. **30 mots, chevauchement 10.** 118 morceaux, index en 58 s. hit@1 = 0,53 (8/15). hit@3 = 0,73 (11/15). Le morceau est précis, mais la phrase attendue est souvent dans le morceau voisin. Exemple : « 4 000 heures » n'est pas dans le morceau de la notice presse qui parle seulement du contrôle quotidien de l'huile.
2. **60 mots, chevauchement 15.** 55 morceaux, index en 42 s. hit@1 = 0,60 (9/15). hit@3 = 0,87 (13/15). Même hit@3 que les morceaux de 150 mots. Le texte donné au LLM reste court.
3. **150 mots, chevauchement 30.** 22 morceaux, index en 22 s. hit@1 = 0,67 (10/15). hit@3 = 0,87 (13/15). Meilleur hit@1, index le plus rapide. Chaque morceau mélange plusieurs faits : pour « 14 avril », le bon registre est en tête, mais la date est coupée et le morceau retenu commence au milieu de la phrase.

## Décision

**60 mots, chevauchement 15.**

Le hit@3 est le même qu'avec 150 mots (0,87) et meilleur qu'avec 30 mots (0,73). Le hit@1 de 150 mots est meilleur d'une question (10/15 contre 9/15). On accepte cet écart : en séance 11 le modèle lira les morceaux, et un morceau de 150 mots lui donne beaucoup de phrases qui ne répondent pas à la question. Trois morceaux de 60 mots font environ 180 mots à lire, contre environ 450 pour trois morceaux de 150. L'index de 42 s est construit une fois.

## Conséquences

La recherche rend des passages assez courts pour que la phrase utile ne soit pas noyée. On surveille en séance 11 les questions ratées ici, surtout « Le moteur de la presse est brûlant, faut-il l'arrêter ? » et « Tous les combien faut-il vidanger l'huile de la presse hydraulique ? » : le bon document n'est pas toujours dans les trois premiers, ou le bon document y est sans la phrase « 4 000 heures ». Ajouter le titre du document en tête de morceau a monté le hit@3 de 60 mots de 0,87 à 0,93 sur ce PC : ce n'est pas le réglage retenu pour le code du sprint 2, les tests attendent un découpage sans titre, mais c'est une piste si la séance 11 rate encore la vidange.
