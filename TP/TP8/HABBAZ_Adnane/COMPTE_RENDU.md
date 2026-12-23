# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :G1 **  ·  **Membres : Habbaz Adnane**  ·  **Date :23/12/2026**

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP8.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).
> Quand une partie demande une **prédiction**, écrivez-la **avant** d'exécuter, et ne la corrigez pas ensuite.

---

## 1. Mise en place (dans `TP/TP8`)

Sortie de `ollama list` (les deux modèles) :

```
(maintai-starter-tp8) PS C:\Users\HP\Downloads\Session10-tp8\maintai-starter-tp8> ollama list
NAME            ID              SIZE      MODIFIED    
qwen2.5vl:7b    5ced39dfa4ba    6.0 GB    5 weeks ago    
qwen2.5:7b      845dbda0ea48    4.7 GB    8 weeks ago    
(maintai-starter-tp8) PS C:\Users\HP\Downloads\Session10-tp8\maintai-starter-tp8> 
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
= 16 failed, 57 passed, 3 warnings in 106.09s (0:01:46)
```

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : 0  ·  Avec : 5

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
        except ValidationError as erreur:
            if essai == 0:
                consigne += f"\n\nRéponse invalide : {erreur}\nCorrige cette réponse."
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sortie de `python -m maintai.llm "..."` pour deux messages, et le temps de réponse :

```
$env:MAINTAI_LLM_MODEL='qwen2.5:7b'; python -m maintai.llm "la presse 3 chauffe, 85 °C"
{"machine": "presse 3", "symptome": "surchauffe", "urgence": 3, "temperature_c": 85.0}
Temps : 14,11 s

$env:MAINTAI_LLM_MODEL='qwen2.5:7b'; python -m maintai.llm "la pompe P4 fait du bruit depuis ce matin"
{"machine": "Pompe P4", "symptome": "fuite", "urgence": 2, "temperature_c": null}
Temps : 12,43 s
```

Un incident **valide mais faux** que vous avez obtenu : le message, la réponse, et ce qui est faux.

Message : `la pompe P4 fait du bruit depuis ce matin`

Réponse : `{"machine": "Pompe P4", "symptome": "fuite", "urgence": 2, "temperature_c": null}`

La réponse est valide selon le schéma, mais elle est fausse : le message parle d'un bruit, donc le symptôme doit être `bruit`, pas `fuite`.

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

Je prédis que 30 mots aura le meilleur hit@3, grâce aux passages plus ciblés, et que 150 mots aura le meilleur hit@1, grâce à davantage de contexte. La mesure réelle montre que 150 mots est meilleur pour les deux scores.

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    if not mots:
        return []
    avance = taille - chevauchement
    morceaux = []
    debut = 0
    while debut + taille < len(mots):
        morceaux.append(" ".join(mots[debut:debut + taille]))
        debut += avance
    morceaux.append(" ".join(mots[debut:]))
    return morceaux


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    question_v = normaliser(embed([question]))[0]
    scores = index.vecteurs @ question_v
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

Sorties de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (et `-k 1`) pour vos deux tailles :

```
python -m maintai.rag.index --taille 30 --chevauchement 15
150 morceaux de 30 mots (chevauchement 15), vecteurs de 1024 nombres, 75 s -> ...\index

python -m maintai.rag.evaluate
hit@3 = 0.73 (11/15 questions)

python -m maintai.rag.evaluate -k 1
hit@1 = 0.60 (9/15 questions)

python -m maintai.rag.index --taille 150 --chevauchement 30
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 3 s -> ...\index

python -m maintai.rag.evaluate
hit@3 = 0.87 (13/15 questions)

python -m maintai.rag.evaluate -k 1
hit@1 = 0.67 (10/15 questions)
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30, 15 | 150 | 75 | 0,60 | 0,73 |
| 150, 30 | 22 | 3 | 0,67 | 0,87 |

Une question ratée : quel morceau la recherche a-t-elle rendu à la place, et pourquoi selon vous ?

La question `Où faut-il jeter les chiffons pleins d'huile ?` est ratée avec l'index de 150 mots. Les trois premiers résultats sont `manuel_atelier.md` (score 0,437), `procedure_lubrification.md` (0,371) puis `notice_tour.md` (0,350). Le meilleur résultat vient du bon document mais contient `les poubelles ordinaires` et pas la réponse attendue `fût rouge`. Cela suggère que la réponse se trouve dans un autre morceau de 150 mots, tandis que le meilleur résultat porte surtout sur les déchets généraux.

## 4. Décision : l'ADR 007 « taille des morceaux »

Copiez `docs/adr/000-modele.md` en `docs/adr/007-taille-des-morceaux.md` et remplissez-le avec **vos** mesures.

## 5. Questions de compréhension

1. Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?
   - Le paramètre permet d'injecter un faux LLM dans les tests. Sans injection, la CI tenterait d'appeler Ollama, dépendrait d'un serveur externe et serait non reproductible.
2. Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?
   - Non. Il prouve seulement que la fonction renvoie l'erreur au deuxième appel et accepte la réponse suivante. Il ne prouve pas que le vrai modèle comprend ou corrige cette erreur.
3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?
   - Les vecteurs doivent être produits dans le même espace vectoriel. Avec deux modèles différents, les dimensions peuvent être compatibles mais les représentations ne sont pas comparables correctement.
4. Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?
   - Pas nécessairement. C'est une similarité cosinus modérée, donc le score doit être interprété avec le classement des autres morceaux; il n'existe pas de seuil universel.

## 6. Le rendu Git

Branche, commits, lien de la pull request, état de la CI (verte ?) :

La branche et les commits locaux ne peuvent pas être renseignés dans ce dépôt, qui n'est pas un dépôt Git. Le compte rendu est rempli avec les mesures locales réelles.

## 7. Ce qui reste flou

La décision de taille est documentée dans l'ADR 007. Aucun point majeur ne reste flou sur l'implémentation ou les mesures.
