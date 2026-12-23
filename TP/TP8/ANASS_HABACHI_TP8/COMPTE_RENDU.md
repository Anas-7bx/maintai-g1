# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** G1  ·  **Membres :** Anass HABACHI  ·  **Date :** 23/12/2026

> Travail réalisé seul, dans un dépôt dédié au TP8 (même structure que le dépôt du groupe :
> le projet dans `TP/TP8`, le workflow à la racine).

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP8.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).
> Quand une partie demande une **prédiction**, écrivez-la **avant** d'exécuter, et ne la corrigez pas ensuite.

---

## 1. Mise en place (dans `TP/TP8`)

Sortie de `ollama list` (les deux modèles) :

```
NAME                    ID              SIZE      MODIFIED
qwen3-embedding:0.6b    ac6da0dfba84    639 MB    13 minutes ago
qwen2.5:1.5b            65ec06548149    986 MB    16 minutes ago
bge-m3:latest           790764642607    1.2 GB    8 weeks ago
qwen2.5vl:3b            fb90415cde1e    3.2 GB    8 weeks ago
qwen2.5:3b              357c53fb659c    1.9 GB    8 weeks ago
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
======== 16 failed, 57 passed, 4 warnings in 55.49s ========
```

Les 16 échecs sont attendus : 8 dans `tests/test_llm.py` (classe `Incident` et `extraire_incident`, sprint 1)
et 8 dans `tests/test_rag.py` (`decouper` et `chercher`, sprint 2).

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : 0 sur 5  ·  Avec : 5 sur 5

Raison : sans le schéma, la consigne ne donne pas la liste des six symptômes autorisés, et le modèle peut entourer
son JSON de texte. Avec le schéma, il ne peut écrire que ce qui respecte le formulaire.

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
    for _ in range(2):                          # au plus deux essais
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as err:
            consigne += f"\n\nRéponse invalide : {err.errors()[0]['msg']}. Corrige et réponds uniquement en JSON."
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Résultat de `python -m pytest tests/test_llm.py` : **10 passed**.

Sortie de `python -m maintai.llm "..."` pour deux messages, et le temps de réponse (ici, les cinq messages) :

```
> la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin
{"machine": "la presse 3", "symptome": "vibration", "urgence": 3, "temperature_c": 85.0}
  temps 13.9 s
> Compresseur C2 : bruit métallique au démarrage, rien d'urgent
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
  temps 7.2 s
> fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine
{"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}
  temps 6.6 s
> convoyeur 4 à l'arrêt complet, la ligne est bloquée
{"machine": "Convoyeur 4", "symptome": "arret", "urgence": 3, "temperature_c": null}
  temps 7.0 s
> pompe P7 un peu chaude (62 degrés) mais tourne normalement
{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}
  temps 6.7 s
```

Le temps comprend le démarrage de Python. La première réponse est la plus lente : le modèle se charge en mémoire.

**Mesure**, sur la première réponse du modèle à chaque message (sans seconde chance) :

| | Réponses valides | Temps par réponse |
|---|---|---|
| Sans le schéma | 0 sur 5 | 5,5 à 6,8 s |
| Avec le schéma | 5 sur 5 | 4,8 à 5,8 s |

Exemple de réponse brute sans le schéma, pour la pompe P7 :

````
```json
{
  "machine": "Pompe P7",
  "symptom": "chaude",
  "urgency": 2,
  "temperature_c": 62
}
```
````

Pydantic la refuse dès le premier caractère (`Invalid JSON: expected value at line 1 column 1`), à cause des trois accents
graves. Même sans eux, elle serait refusée : les champs s'appellent `symptom` et `urgency` au lieu de `symptome` et
`urgence`, et « chaude » n'est pas une des six valeurs autorisées.

Un incident **valide mais faux** que vous avez obtenu : le message, la réponse, et ce qui est faux.

- Message : « fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine »
- Réponse : `{"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}`
- Ce qui est faux : l'urgence. D'après `corpus/organisation_maintenance.md`, une machine arrêtée est une urgence 3, et le
  message dit que la machine est arrêtée. Pydantic accepte 2, car il vérifie seulement que la valeur est entre 1 et 3.
  La consigne n'explique pas au modèle ce que signifient les niveaux 1, 2 et 3 : il a donc deviné.

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

- Meilleur hit@3 : 150 mots. Il y a moins de morceaux, donc trois morceaux couvrent une plus grande part du corpus,
  et une réponse a moins de risque d'être coupée en deux.
- Meilleur hit@1 : 30 mots. Un petit morceau parle d'un seul sujet, donc son vecteur devrait être plus précis.

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    pas = taille - chevauchement
    morceaux = []
    for debut in range(0, len(mots), pas):
        morceaux.append(" ".join(mots[debut:debut + taille]))
        if debut + taille >= len(mots):         # ce morceau contient déjà le dernier mot
            break
    return morceaux


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""
    q = normaliser(embed([question]))[0]
    scores = index.vecteurs @ q                 # un cosinus par morceau
    meilleurs = np.argsort(scores)[::-1][:k]    # du plus grand au plus petit
    return [{**index.morceaux[i], "score": round(float(scores[i]), 3)} for i in meilleurs]
```

Résultat de toute la suite de tests après ce sprint : **73 passed**, et `ruff check` sans erreur.

Sorties de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (et `-k 1`) pour vos deux tailles
(plus la taille par défaut, 60 mots ; le chemin du dossier de l'index est abrégé en `...`) :

```
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 62 s -> ...
hit@3 = 0.87 (13/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
hit@1 = 0.60 (9/15 questions)
  ratée : Que faire si la vibration dépasse 15 mm/s ?
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Le compresseur fait un bruit de métal quand il démarre, d'où ça vient ?
  ratée : La bande transporteuse ne bouge plus, que vérifier en premier ?
  ratée : Quelles sont les étapes pour mettre une machine en sécurité avant de la réparer ?

118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 73 s -> ...
hit@3 = 0.80 (12/15 questions)
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
hit@1 = 0.53 (8/15 questions)
  ratée : Que faire si la vibration dépasse 15 mm/s ?
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Quelles sont les étapes pour mettre une machine en sécurité avant de la réparer ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
  ratée : Combien de temps faut-il pour recharger un chariot élévateur ?

22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 48 s -> ...
hit@3 = 0.87 (13/15 questions)
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
hit@1 = 0.67 (10/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Le compresseur fait un bruit de métal quand il démarre, d'où ça vient ?
  ratée : Que se passe-t-il si la pompe tourne sans eau ?
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
```

Les 3 premiers résultats pour « Que faire si la vibration dépasse 15 mm/s ? » (morceaux de 60 mots) :

```
0.666  procedure_vibration.md           # Procédure : vibration anormale Cette procédure s'applique à toutes l...
0.635  procedure_vibration.md           et 15 mm/s, la machine reste en service mais une inspection est progra...
0.577  procedure_vibration.md           dans le registre de maintenance. La remise en service n'est autorisée ...
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30, 10 | 118 | 73 | 0.53 (8/15) | 0.80 (12/15) |
| 60, 15 | 55 | 62 | 0.60 (9/15) | 0.87 (13/15) |
| 150, 30 | 22 | 48 | 0.67 (10/15) | 0.87 (13/15) |

**Comparaison avec la prédiction** (30 contre 150 mots). Pour hit@3, elle est juste : 150 mots fait mieux que 30.
Pour hit@1, elle est fausse : 150 mots fait aussi mieux que 30. Les petits morceaux séparent souvent la réponse de son
contexte. Avec 15 questions seulement, une question vaut 0,07 : ces écarts sont petits et restent à confirmer.

Une question ratée : quel morceau la recherche a-t-elle rendu à la place, et pourquoi selon vous ?

« Tous les combien faut-il vidanger l'huile de la presse hydraulique ? » (morceaux de 60 mots). La recherche rend en
premier un morceau du bon document, `notice_presse_hydraulique.md` (score 0,571), mais c'est le début de la notice :
la description et les contrôles quotidiens. Le morceau qui contient « Toutes les 4 000 heures : vidange complète »
n'arrive qu'en 7e position (0,455). Le premier morceau contient le titre, « presse hydraulique » et « huile », donc
il ressemble beaucoup à la question. Celui de la réponse a perdu le titre au découpage et mélange plusieurs sujets :
pression, vidange, joints du vérin, défauts courants. Avec 150 mots, toute la notice tient dans un seul morceau, et la
question est trouvée.

## 4. Décision : l'ADR 007 « taille des morceaux »

Voir `docs/adr/007-taille-des-morceaux.md`. Décision : **60 mots, chevauchement 15**. Le hit@3 est le même qu'avec
150 mots (0,87), avec 2,5 fois moins de texte à faire lire au LLM en séance 11 (180 mots au plus au lieu de 450).

## 5. Questions de compréhension

**1. Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?**

Pour pouvoir changer de LLM sans modifier la fonction : Ollama en service, un faux LLM dans les tests, ou un modèle par
API plus tard. La machine de GitHub n'a ni Ollama ni le modèle. Si la fonction appelait Ollama directement, les tests
échoueraient avec une erreur de connexion et la CI serait rouge. Même avec Ollama, ils seraient lents et dépendraient de
ce que le modèle écrit.

**2. Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle
corrige ses erreurs ?**

Non. Il prouve que **mon code** renvoie l'erreur au LLM et fait un second essai. La seconde réponse, valide, est écrite
d'avance dans le faux LLM. Pour savoir si le vrai modèle se corrige, il faudrait le mesurer sur de vraies réponses
refusées. Mes essais ne le montrent pas : avec le schéma, les 5 réponses étaient valides du premier coup, donc la seconde
chance n'a jamais servi.

**3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?**

Chaque modèle a sa propre façon de placer les textes dans l'espace : la même phrase n'a pas le même vecteur d'un modèle
à l'autre. Comparer deux vecteurs de modèles différents donne un score sans signification. Le piège est que cela peut ne
provoquer aucune erreur si les deux modèles donnent des vecteurs de même taille (1024 nombres, par exemple) : les
résultats sont seulement mauvais. Si on change de modèle, il faut reconstruire l'index.

**4. Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?**

Probablement pas. Avec ce modèle, le polycopié donne 0,38 pour des phrases sans rapport et 0,634 pour deux phrases de
même sens ; 0,40 est donc proche de « sans rapport ». Dans mes mesures, les morceaux de la bonne procédure (vibration) sont à 0,666
et 0,635. Mais un score seul ne suffit pas : pour la presse brûlante, un morceau hors sujet arrive premier avec 0,599,
devant le bon à 0,507. On compare donc les scores d'une même question entre eux, et on mesure la recherche avec hit@k.

## 6. Le rendu Git

Branche, commits, lien de la pull request, état de la CI (verte ?) :

- Branche du rendu, dans le dépôt du groupe `maintai-g1` : `tp8-anass`, puis `tp8-anass-code`. Fichiers rendus, dans `TP/TP8/ANASS_HABACHI_TP8` :
  ce compte rendu, `docs/adr/007-taille-des-morceaux.md`, `maintai/llm.py` et `maintai/rag/index.py`.
- Tests sur mon PC : 73 passed, et `ruff check` sans erreur.
- Pull request : https://github.com/Anas-7bx/maintai-g1/pull/23 (compte rendu et ADR 007, fusionnée), puis une seconde
  pour `llm.py` et `index.py`.
- CI : elle ne s'est pas lancée sur cette pull request, car le dépôt du groupe n'a pas de workflow à sa racine. Les
  contrôles ont été faits sur mon PC.

## 7. Ce qui reste flou

- À partir de quel score peut-on dire qu'aucun document ne répond à la question ?
- Comment repérer automatiquement un incident valide mais faux, comme l'urgence 2 au lieu de 3 ?
