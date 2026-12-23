# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** G1  ·  **Membres :** MOUSTAGHFIR Ahmed Yassine  ·  **Date :** 16/12/2026 (Africa/Casablanca)

> Les prédictions des sections 2 et 3 ont été écrites avant les commandes de mesure. Elles ne sont pas corrigées après coup. Les sorties collées plus bas viennent du terminal, après ces prédictions.

Dossier du travail : `C:\Users\lenovo\Desktop\TP appli intelligente\TP8\MOUSTAGHFIR_Ahmed_Yassine`

---

## 1. Mise en place (dans `TP/TP8`)

Le starter `Session10-tp8.zip` (`C:\Users\lenovo\Downloads\Session10-tp8.zip`, déjà décompressé dans `C:\Users\lenovo\Desktop\TP appli intelligente\maintai-starter-tp8`) a été copié dans le dossier ci-dessus. Environnement : `python -m venv .venv`, puis `pip install -r requirements.txt` et `pip install -e .`.

Sortie de `ollama list` (les deux modèles) :

```text
NAME                    ID              SIZE      MODIFIED
qwen3-embedding:0.6b    ac6da0dfba84    639 MB    Less than a second ago
qwen2.5:1.5b            65ec06548149    986 MB    About a minute ago
```

`ollama version` : `0.40.22`. Page `http://localhost:11434` : `Ollama is running`.

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```text
16 failed, 57 passed, 4 warnings in 67.03s (0:01:07)
```

Après le sprint 1 et le sprint 2, avant les tests d'exercices :

```text
73 passed, 4 warnings in 44.88s
```

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : 0 sur 5. qwen2.5:1.5b entoure souvent le JSON de ```json, et `model_validate_json` refuse ce texte. Avec : 5 sur 5. Le champ `format` d'Ollama force un JSON qui respecte la classe `Incident`.

**Écart, après mesure.** Avec le schéma : 5 sur 5, comme prévu. Sans le schéma : 0 sur 5 aussi. Les cinq textes étaient bien entre des ```json. Après avoir retiré les backticks, toujours 0 sur 5 : le premier symptôme est une phrase libre, et les quatre autres utilisent les clés anglaises `symptom` et `urgency`. Le schéma ne sert donc pas seulement à enlever les backticks.

Votre classe `Incident` et votre fonction `extraire_incident` :

```python
class Incident(BaseModel):
    machine: str
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    urgence: int = Field(ge=1, le=3)
    temperature_c: float | None = Field(default=None, ge=-20, le=150)

def extraire_incident(message: str, llm: LLM) -> Incident:
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for essai in range(2):
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as err:
            if essai == 1:
                break
            consigne = f"{consigne}\nRéponse invalide : {err.errors()[0]['msg']}"
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sortie de `python -m maintai.llm "..."` pour les cinq messages, et le temps de réponse (horloge autour de la commande) :

```text
8,90 s  {"machine": "la presse 3", "symptome": "vibration", "urgence": 3, "temperature_c": 85.0}
7,56 s  {"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
7,29 s  {"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}
7,81 s  {"machine": "Convoyeur 4", "symptome": "arret", "urgence": 3, "temperature_c": null}
8,04 s  {"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}
```

Un incident **valide mais faux** : message « la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin ». Réponse : symptôme `vibration`, urgence 3, 85 °C. Pydantic accepte. C'est faux comme fiche complète : la chauffe à 85 °C n'est pas le symptôme retenu, et le formulaire n'a qu'une case.

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

Les morceaux de 30 mots (chevauchement 10) auront le meilleur hit@3 et le meilleur hit@1. Les réponses attendues sont des passages courts. Un morceau court reste sur un seul sujet, donc le cosinus désigne plus souvent le bon passage, y compris en première place. Un morceau de 150 mots mélange plusieurs idées : le bon document peut encore sortir, mais le passage attendu est moins souvent le premier, et un long document peut laisser la phrase attendue dans un autre morceau.

**Écart.** C'est l'inverse pour les deux scores. 30 mots est dernier. 150 mots a le meilleur hit@1. Le hit@3 de 150 mots est égal à celui de 60 mots, pas inférieur.

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    if not mots:
        return []
    pas = taille - chevauchement
    morceaux: list[str] = []
    debut = 0
    while debut < len(mots):
        morceaux.append(" ".join(mots[debut : debut + taille]))
        if debut + taille >= len(mots):
            break
        debut += pas
    return morceaux

def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    q = normaliser(embed([question]))[0]
    scores = index.vecteurs @ q
    ordre = np.argsort(scores)[::-1][:k]
    return [
        {
            "source": index.morceaux[int(i)]["source"],
            "texte": index.morceaux[int(i)]["texte"],
            "score": round(float(scores[int(i)]), 3),
        }
        for i in ordre
    ]
```

Sorties (le nombre de secondes est celui imprimé par le programme) :

```text
python -m maintai.rag.index
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 42 s

python -m maintai.rag.index --question "Que faire si la vibration dépasse 15 mm/s ?"
0.671  procedure_vibration.md
0.638  procedure_vibration.md
0.580  procedure_vibration.md

python -m maintai.rag.evaluate
hit@3 = 0.87 (13/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?

python -m maintai.rag.evaluate -k 1
hit@1 = 0.60 (9/15 questions)

python -m maintai.rag.index --taille 30 --chevauchement 10
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 58 s
hit@3 = 0.73 (11/15)    hit@1 = 0.53 (8/15)

python -m maintai.rag.index --taille 150 --chevauchement 30
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 22 s
hit@3 = 0.87 (13/15)    hit@1 = 0.67 (10/15)
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 60, 15 | 55 | 42 | 0,60 | 0,87 |
| 30, 10 | 118 | 58 | 0,53 | 0,73 |
| 150, 30 | 22 | 22 | 0,67 | 0,87 |

Une question ratée : « Tous les combien faut-il vidanger l'huile de la presse hydraulique ? », index de 60 mots. À la place, le premier morceau est quand même `notice_presse_hydraulique.md` (score 0,571), mais c'est le début : contrôle visuel des flexibles et niveau d'huile au voyant. La phrase « Toutes les 4 000 heures : vidange » est plus loin dans la notice, dans un morceau qui n'est pas dans les trois premiers. Le sens « huile + presse » a collé au mauvais paragraphe du bon document.

## 4. Décision : l'ADR 007 « taille des morceaux »

`docs/adr/007-taille-des-morceaux.md`. Choix : 60 mots, chevauchement 15. L'index dans `index\` a été remis sur cette taille (55 morceaux) après les essais.

## 5. Questions de compréhension

1. Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?

   Les tests remplacent le modèle par une fonction qui rend un JSON choisi d'avance. La CI n'a pas Ollama : si la fonction appelait Ollama en dur, les tests échoueraient ou attendraient un serveur qui n'existe pas sur GitHub.

2. Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?

   Non. Le faux LLM rend la bonne réponse au second appel, quoi qu'on lui dise. Le test prouve seulement que le programme renvoie l'erreur une fois et accepte la seconde réponse. Il ne prouve pas que qwen2.5:1.5b se corrige.

3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?

   La recherche compare des directions dans le même espace. Un autre modèle place les textes ailleurs : le produit des vecteurs ne mesure plus le sens.

4. Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?

   Non, pas à lui seul. Dans le polycopié, deux phrases de même sens sont à 0,634 et une phrase sans rapport à 0,38. 0,40 est du côté « sans rapport ». Sur ce PC, le bon passage de vibration est à 0,638 ou 0,671, et le document piégé sur « machines sans entretien » arrive à 0,445 : un score dans cette zone peut quand même entrer dans le top 3 s'il n'y a pas mieux.

## 6. Le rendu Git

Aucun commit, aucun push, aucune pull request, aucun tag. La consigne de ce travail l'interdit, y compris vers `maintai-g1` et `aymst10`. Le TP est uniquement sur ce disque.

## 7. Ce qui reste flou

Le hit@k dépend du jeu de 15 questions. Une autre taille pourrait gagner sur de vrais messages d'atelier, plus longs que ces notices. L'exercice 8 (deux PC, trois élèves en même temps) n'a pas été mesuré : un seul PC ici. La mémoire relevée pendant `ollama run` (environ 43 Mo pour le processus `ollama`) me semble basse pour un modèle de 986 Mo : je ne sais pas si le vrai calcul est dans un autre processus.
