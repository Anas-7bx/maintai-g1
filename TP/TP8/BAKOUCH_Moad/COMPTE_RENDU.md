# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** G1  ·  **Membres :** BAKOUCH Moad  ·  **Date :** 23/12/2026

---

## 1. Mise en place (dans `TP/TP8`)

Sortie de `ollama list` (les deux modèles) :

```
NAME                      ID              SIZE      MODIFIED               
qwen3-embedding:0.6b      ac6da0dfba84    639 MB    Less than a second ago    
qwen2.5:1.5b              65ec06548149    986 MB    2 minutes ago             
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
============= 16 failed, 57 passed, 4 warnings in 77.02s (0:01:17) =============
```

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : 1 ou 2 / 5  ·  Avec : 5 / 5

Votre classe `Incident` et votre fonction `extraire_incident` :

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    urgence: int = Field(ge=1, le=3)
    temperature_c: float | None = Field(default=None, ge=-20, le=150)


def extraire_incident(message: str, llm: LLM) -> Incident:
    """Demande au LLM de remplir le formulaire ; vérifie ; renvoie l'erreur une fois ; abandonne."""
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for _ in range(2):
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as err:
            consigne = (
                f"{consigne}\n\nRéponse invalide : {err.errors()[0]['msg']}. "
                "Corrige et réponds uniquement en JSON."
            )
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sortie de `python -m maintai.llm "..."` pour deux messages, et le temps de réponse :

```
$ python -m maintai.llm "la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin"
{"machine": "Presse 3", "symptome": "autre", "urgence": 2, "temperature_c": 85.0}
(1,21 s ; 18,77 s au premier appel)

$ python -m maintai.llm "Compresseur C2 : bruit métallique au démarrage, rien d'urgent"
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
(2,33 s)
```

Sur les 5 messages de `messages.txt` :
- Sans schéma imposé : 0/5 valides (le modèle entoure toujours la réponse de ```` ```json ```` et utilise parfois des clés en anglais comme `symptom` ou `urgency` ainsi que des valeurs libres pour le symptôme).
- Avec schéma imposé : 5/5 valides (0,84 s à 0,98 s par message une fois le modèle chargé).

Un incident **valide mais faux** que vous avez obtenu : le message, la réponse, et ce qui est faux.

Message : `la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin`
Réponse : `{"machine": "Presse 3", "symptome": "autre", "urgence": 2, "temperature_c": 85.0}`
Ce qui est faux : Pydantic accepte la réponse car les types, les bornes et la liste de `Literal` sont respectés, mais le symptôme vaut `"autre"` alors que le message parle clairement de surchauffe (85 °C) et de vibration. On a eu le même souci sur `pompe P7 un peu chaude (62 degrés) mais tourne normalement` (`symptome: "autre"`, `urgence: 2`).

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

On pense que 150 mots aura un meilleur hit@3 et hit@1 parce que 30 mots c'est très court et ça risque de couper les procédures en plein milieu d'une explication.

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    if not mots:
        return []
    pas = taille - chevauchement
    morceaux = []
    for debut in range(0, len(mots), pas):
        morceaux.append(" ".join(mots[debut : debut + taille]))
        if debut + taille >= len(mots):
            break
    return morceaux


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""
    q = normaliser(embed([question]))[0]
    scores = index.vecteurs @ q
    indices = np.argsort(scores)[::-1][:k]
    return [
        {
            "source": index.morceaux[i]["source"],
            "texte": index.morceaux[i]["texte"],
            "score": round(float(scores[i]), 3),
        }
        for i in indices
    ]
```

Sorties de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (et `-k 1`) pour nos tailles :

```
# 60 mots, chevauchement 15
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 4 s -> index
0.670  procedure_vibration.md           # Procédure : vibration anormale Cette procédure s'applique à toutes l...
0.637  procedure_vibration.md           et 15 mm/s, la machine reste en service mais une inspection est progra...
0.582  procedure_vibration.md           dans le registre de maintenance. La remise en service n'est autorisée ...
hit@3 = 0.87 (13/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
hit@1 = 0.53 (8/15 questions)

# 30 mots, chevauchement 10
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 4 s -> index
hit@3 = 0.80 (12/15 questions)
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
hit@1 = 0.53 (8/15 questions)

# 150 mots, chevauchement 30
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 2 s -> index
hit@3 = 0.87 (13/15 questions)
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
hit@1 = 0.67 (10/15 questions)
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 60, 15 | 55 | 4 s (15 s au 1er lancement) | 0,53 (8/15) | 0,87 (13/15) |
| 30, 10 | 118 | 4 s | 0,53 (8/15) | 0,80 (12/15) |
| 150, 30 | 22 | 2 s | 0,67 (10/15) | 0,87 (13/15) |

Une question ratée : quel morceau la recherche a-t-elle rendu à la place, et pourquoi selon vous ?

Pour la question `Où faut-il jeter les chiffons pleins d'huile ?` (avec taille 150, chevauchement 30), la réponse attendue (`fût rouge`) est dans `manuel_atelier.md`. En premier résultat (score 0,437), la recherche renvoie bien `manuel_atelier.md`, mais le morceau suivant qui commence par `les poubelles ordinaires. Les huiles usagées sont vidées dans la cuve...`. Les résultats 2 et 3 sont `procedure_lubrification.md` (0,372) et `notice_tour.md` (0,351). Le découpage à 150 mots a coupé juste après `fût rouge`, et le premier morceau de `manuel_atelier.md` parle aussi d'autres sujets (pression d'air, chariots), ce qui dilue son vecteur.

## 4. Décision : l'ADR 007 « taille des morceaux »

Voir `docs/adr/007-taille-des-morceaux.md`.

## 5. Questions de compréhension

1. **Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?**
   Ça permet de passer un faux LLM dans les tests unitaires sans appeler Ollama. Sinon, la CI GitHub échouerait avec une erreur de connexion car il n'y a pas de serveur Ollama qui tourne sur le runner, et les tests seraient lents et non déterministes.
2. **Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?**
   Non. Le faux LLM renvoie une deuxième réponse valide codée en dur. Le test vérifie seulement que notre fonction attrape la `ValidationError`, ajoute le message d'erreur à la consigne et fait un deuxième appel.
3. **Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?**
   Chaque modèle d'embedding produit des vecteurs dans son propre espace (dimensions et représentations différentes). Calculer un cosinus entre un vecteur venant d'un modèle A et des vecteurs venant d'un modèle B n'a aucun sens.
4. **Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?**
   Non, c'est faible. Avec `qwen3-embedding:0.6b`, même deux phrases sans rapport peuvent tourner autour de 0,38. Dans nos tests, les bons passages sont plutôt autour de 0,58 à 0,67, alors qu'autour de 0,35-0,43 on tombe souvent à côté.

## 6. Le rendu Git

Branche `tp8-moad` sur `Anas-7bx/maintai-g1`, `73 passed` en local (`ruff check` OK). PR `tp8-moad -> main` ouverte.

## 7. Ce qui reste flou

Comment les morceaux de 150 mots vont se comporter avec `qwen2.5:1.5b` en séance 11 (temps de réponse et qualité).
