# Compte rendu · TP10 : MaintAI 1.0, mesuré, expliqué, documenté

**Groupe :** G1  ·  **Membres :** Anass HABACHI  ·  **Date :** 30/12/2026

> Travail réalisé seul, dans `TP/TP10/ANASS_HABACHI_TP10`.
> Données et modèle : 5 000 relevés synthétiques (graine 42), régression logistique, 1 000 relevés de test dont 136 pannes.

---

## 1. Mise en place (dans `TP/TP10`)

Dernière ligne de `python -m pytest` avant d'écrire le moindre code (la suite a été lancée en trois parties) :

```
27 failed, 7 passed, 3 warnings in 23.95s
19 passed, 4 warnings in 35.25s
5 failed, 75 passed, 3 warnings in 22.94s
```

Soit 32 échecs : les 27 attendus pour le code à écrire, et 5 dans `test_ci.py`, car le dépôt du groupe n'a pas de `.github/` à
sa racine (comme au TP9). Dans une copie organisée comme dans l'énoncé, les 6 tests de `test_ci.py` passent.

## 2. Sprint 1 : mesurer, puis choisir le seuil par le coût

**Prédiction.** Avec une panne ratée à 10 000 DH et une fausse alerte à 1 500 DH, le seuil le moins cher sera-t-il plus haut ou plus bas que 0,3 ? Pourquoi ?

Plus bas que 0,3, parce qu'une panne ratée coûte beaucoup plus cher qu'une fausse alerte : il vaut mieux alerter plus souvent.

**Résultat : 0,15, donc bien plus bas.** Le seuil théorique est de 0,130.

Vos fonctions `matrice_confusion`, `metriques`, `cout`, `meilleur_seuil` et `seuil_theorique` :

```python
def matrice_confusion(y_vrai, proba, seuil: float) -> dict:
    """Les quatre cases : vrais positifs, faux positifs, faux négatifs, vrais négatifs."""
    m = {"vp": 0, "fp": 0, "fn": 0, "vn": 0}
    for y, p in zip(y_vrai, proba):
        alerte = p >= seuil
        if alerte and y == 1:
            m["vp"] += 1
        elif alerte:
            m["fp"] += 1
        elif y == 1:
            m["fn"] += 1
        else:
            m["vn"] += 1
    return m


def metriques(m: dict) -> dict:
    """Rappel, précision et F1 à partir de la matrice ; 0 quand la division est impossible."""
    vp, fp, fn = m["vp"], m["fp"], m["fn"]
    rappel = vp / (vp + fn) if vp + fn else 0.0
    precision = vp / (vp + fp) if vp + fp else 0.0
    f1 = 2 * rappel * precision / (rappel + precision) if rappel + precision else 0.0
    return {"rappel": round(rappel, 3), "precision": round(precision, 3), "f1": round(f1, 3)}


def cout(m: dict, cout_panne: float, cout_alerte: float) -> float:
    """Une panne ratée coûte cout_panne ; une fausse alerte coûte cout_alerte."""
    return m["fn"] * cout_panne + m["fp"] * cout_alerte


def meilleur_seuil(lignes: list[dict]) -> dict:
    """Le seuil de plus faible coût ; à coût égal, le plus haut (moins d'alertes)."""
    # Un tuple se compare case par case : le coût d'abord, puis -seuil (le plus haut seuil gagne l'égalité)
    return min(lignes, key=lambda ligne: (ligne["cout"], -ligne["seuil"]))


def seuil_theorique(cout_panne: float, cout_alerte: float) -> float:
    """Le seuil qui minimise le coût si les probabilités du modèle sont justes (bien calibrées)."""
    # p × cout_panne > (1 - p) × cout_alerte  <=>  p > cout_alerte / (cout_alerte + cout_panne)
    return cout_alerte / (cout_alerte + cout_panne)
```

Sortie de `python -m maintai.evaluation` :

```
 seuil   VP   FP   FN   VN  rappel précision     F1   coût (DH)
  0.05  132  229    4  635   0.971     0.366  0.531     383,500
  0.10  125  163   11  701   0.919     0.434  0.590     354,500
  0.15  119  119   17  745   0.875     0.500  0.636     348,500  <- le moins cher
  0.20  114   96   22  768   0.838     0.543  0.659     364,000
  0.25  108   78   28  786   0.794     0.581  0.671     397,000
  0.30  102   62   34  802   0.750     0.622  0.680     433,000
  0.35   98   53   38  811   0.721     0.649  0.683     459,500
  0.40   93   47   43  817   0.684     0.664  0.674     500,500
  0.45   87   37   49  827   0.640     0.702  0.669     545,500
  0.50   78   28   58  836   0.574     0.736  0.645     622,000
  0.55   72   22   64  842   0.529     0.766  0.626     673,000
  0.60   65   18   71  846   0.478     0.783  0.594     737,000
  0.65   62   15   74  849   0.456     0.805  0.582     762,500
  0.70   55   10   81  854   0.404     0.846  0.547     825,000
  0.75   49    5   87  859   0.360     0.907  0.516     877,500
  0.80   37    4   99  860   0.272     0.902  0.418     996,000
  0.85   33    2  103  862   0.243     0.943  0.386   1,033,000
  0.90   22    1  114  863   0.162     0.957  0.277   1,141,500
  0.95   13    0  123  864   0.096     1.000  0.174   1,230,000
Seuil théorique : 0.130 ; seuil mesuré le moins cher : 0.15
Pour l'adopter : python -m maintai.train --threshold 0.15
```

| | Seuil 0,3 (avant) | Meilleur F1 | Le moins cher |
|---|---|---|---|
| seuil | 0,30 | 0,35 | 0,15 |
| rappel / précision | 0,750 / 0,622 | 0,721 / 0,649 | 0,875 / 0,500 |
| coût pour 1 000 relevés (DH) | 433 000 | 459 500 | 348 500 |

Pourquoi le seuil du meilleur F1 n'est-il pas le moins cher ?

Le F1 ne connaît pas les prix : une panne ratée et une fausse alerte y pèsent pareil. Ici, une panne ratée coûte presque
7 fois plus cher (10 000 contre 1 500 DH). En passant de 0,35 à 0,15, on ajoute 66 fausses alertes (99 000 DH), mais on évite
21 pannes ratées (210 000 DH) : on gagne 111 000 DH, même si le F1 baisse de 0,683 à 0,636.

## 3. Sprint 2 : expliquer le modèle

**Prédiction** (demandée par le polycopié). Dans quel ordre les quatre variables compteront-elles ?

Vibration, température, heures, charge.

**Résultat : vibration, température, charge, heures.** Les deux premières sont justes, les deux dernières sont inversées.

Sortie de `python -m maintai.explain` :

```
Coefficients (effet d'un écart-type sur le logit) : {'temperature_c': 1.37, 'vibration_mm_s': 2.164, 'load_pct': 1.248, 'runtime_hours': 0.718}
Importance par permutation (baisse de l'average precision) : {'temperature_c': 0.171, 'vibration_mm_s': 0.519, 'load_pct': 0.162, 'runtime_hours': 0.055}
Relevé : {'temperature_c': 72.5, 'vibration_mm_s': 6.1, 'load_pct': 85.0, 'runtime_hours': 15000}
  base (relevé moyen) : -3.728
  vibration_mm_s   +3.125
  temperature_c    +1.733
  load_pct         +1.313
  runtime_hours    +0.619
  logit = +3.062  ->  probabilité 0.9553
  le modèle donne : 0.9553
```

L'ordre des variables (coefficients, puis permutation) est-il le même ? Est-il celui que vous attendiez en lisant `maintai/dataset.py` ?

Oui, l'ordre est le même avec les deux méthodes : vibration, température, charge, heures. La température et la charge sont
presque à égalité avec la permutation (0,171 et 0,162).

Ce n'est pas tout à fait l'ordre que j'attendais : je plaçais les heures avant la charge. L'ordre obtenu correspond pourtant à la règle de `dataset.py`, à condition de ne pas comparer directement ses nombres, car les unités sont
différentes. Il faut multiplier chaque nombre par l'écart-type de la variable :

| Variable | Nombre dans la règle | Écart-type (entraînement) | Produit | Coefficient du modèle |
|---|---|---|---|---|
| `vibration_mm_s` | 0,6 | 2,14 | 1,28 | 2,164 |
| `temperature_c` | 0,08 | 9,99 | 0,80 | 1,370 |
| `load_pct` | 0,03 | 23,42 | 0,70 | 1,248 |
| `runtime_hours` | 0,00008 | 5 786 | 0,46 | 0,718 |

Vos fonctions `importance_globale`, `contributions` et la route `/v1/explain` :

```python
def importance_globale(model) -> dict:
    """Le coefficient de chaque variable standardisée : l'effet d'un écart-type sur le logit."""
    coefs = model.named_steps["clf"].coef_[0]
    return {f: round(float(c), 3) for f, c in zip(FEATURES, coefs)}


def contributions(model, releve: dict) -> dict:
    """Valeurs SHAP exactes d'un relevé, sur l'échelle du logit."""
    clf = model.named_steps["clf"]
    z = model.named_steps["scale"].transform(pd.DataFrame([releve])[FEATURES])[0]
    contrib = {f: float(c * v) for f, c, v in zip(FEATURES, clf.coef_[0], z)}
    base = float(clf.intercept_[0])
    logit = base + sum(contrib.values())          # calculé avant d'arrondir, pour rester exact
    triees = sorted(contrib.items(), key=lambda fv: abs(fv[1]), reverse=True)
    return {
        "base": round(base, 3),
        "contributions": {f: round(v, 3) for f, v in triees},
        "logit": round(logit, 3),
        "probabilite": round(1 / (1 + math.exp(-logit)), 4),
    }


@router.post("/explain", response_model=ExplicationOut)
def explain(reading: SensorReading) -> ExplicationOut:
    """TP10 : la probabilité, et ce que chaque variable y a contribué."""
    predictor = state.get("predictor")
    if predictor is None:
        raise HTTPException(
            status_code=503,
            detail="Modèle non chargé : lancez python -m maintai.train puis redémarrez l'API",
        )
    return ExplicationOut(**contributions(predictor.model, reading.model_dump()))
```

Un relevé de votre choix envoyé à `/v1/explain` (dans `/docs`), et ce que vous diriez au chef d'équipe en une phrase :

Le relevé a été envoyé avec `httpx` à l'API lancée par uvicorn (la même requête que dans `/docs`) :

```
POST /v1/explain
{"temperature_c": 78, "vibration_mm_s": 2.5, "load_pct": 90, "runtime_hours": 12000}

200 {"probabilite":0.5169,"base":-3.728,"contributions":{"temperature_c":2.487,"load_pct":1.58,"vibration_mm_s":-0.518,"runtime_hours":0.246}}
```

« Cette machine est en alerte avec environ une chance sur deux de panne, surtout parce qu'elle est chaude (78 °C) et très
chargée (90 %) ; sa vibration est plutôt rassurante, donc regardez d'abord le refroidissement et la charge. »

`/v1/predict` donne la même probabilité (0,5169) pour ce relevé. Sans clé, `/v1/explain` répond 401 ; avec 500 °C, 422.

## 4. Sprint 3 : tester le comportement, documenter, livrer

Vos tests de `tests/test_comportement.py` :

```python
@pytest.mark.parametrize("variable", FEATURES)
def test_plus_d_usure_ne_fait_jamais_baisser_le_risque(model, variable):
    # Une seule variable change : si la probabilité monte, c'est à cause d'elle
    plus_use = {**NORMAL, variable: NORMAL[variable] + HAUSSES[variable]}
    assert proba(model, plus_use) > proba(model, NORMAL)


def test_l_ordre_des_champs_ne_change_rien(model):
    # Un client peut envoyer son JSON dans n'importe quel ordre : c'est le même relevé
    inverse = dict(reversed(list(NORMAL.items())))
    assert list(inverse) != list(NORMAL)
    assert proba(model, inverse) == pytest.approx(proba(model, NORMAL))


def test_une_machine_tres_usee_declenche_une_alerte(model):
    usee = {"temperature_c": 85.0, "vibration_mm_s": 9.0, "load_pct": 95.0, "runtime_hours": 19000}
    assert proba(model, usee) >= get_settings().threshold
```

Dernières lignes de `python -m pytest` à la fin du TP (en trois parties) :

```
34 passed, 3 warnings in 20.97s
19 passed, 4 warnings in 35.04s
5 failed, 75 passed, 3 warnings in 22.60s
```

Soit 128 tests réussis. Les 5 échecs sont toujours ceux de `test_ci.py` ; ils passent dans la copie organisée comme dans
l'énoncé, ce qui fait bien 133.

Classez les fichiers de `tests/` par niveau (un fichier peut apparaître deux fois) :

| Niveau | Fichiers |
|---|---|
| données (colonnes attendues, fichier refusé, découpage stratifié) | `test_data.py`, `test_monitoring.py` (dérive des données) |
| modèle (meilleur que la baseline, qualité minimale, direction, invariance, explications) | `test_train.py`, `test_evaluation.py`, `test_comportement.py`, `test_explain.py`, `test_tracking.py` (suivi MLflow) |
| API (une requête HTTP, son code et sa réponse : 200, 401, 403, 422, 503) | `test_api.py`, `test_security.py`, `test_explain_api.py`, `test_assistant_api.py`, `test_monitoring.py` (journal et `/stats`) |
| client et interface (le client Python, l'application Streamlit) | `test_client.py`, `test_ui.py`, `test_cli.py` (la commande `maintai-predict`) |
| RAG et LLM (recherche, réponses citées, injections, avec un faux LLM) | `test_rag.py`, `test_answer.py`, `test_securite_rag.py`, `test_llm.py`, `test_assistant_api.py` |
| livraison (paquet, Docker, CI, fiche du modèle) | `test_package.py`, `test_docker.py`, `test_ci.py`, `test_model_card.py` |

La fiche `docs/model_card.md` est remplie (`tests/test_model_card.py` passe) : **oui**.

Le tag `v1.0.0` et l'image publiée sur `ghcr.io` (lien) :

À compléter au moment du rendu. La version 1.0.0 est déjà dans `maintai/__init__.py`, la fiche, `compose.yaml` et le
`Dockerfile`. L'image n'a pas encore été construite avec cette version.

## 5. Décision : l'ADR 009 « le seuil par le coût »

Voir `docs/adr/009-seuil-par-le-cout.md`. En résumé :

- **Coûts retenus :** 10 000 DH pour une panne ratée, 1 500 DH pour une fausse alerte.
- **Seuil choisi :** 0,15, le moins cher des 19 seuils testés. Il coûte 348 500 DH pour 1 000 relevés, au lieu de 433 000 DH à 0,30.
- **Pour l'atelier :** 238 alertes au lieu de 164, et 17 pannes ratées au lieu de 34. Une alerte sur deux est fausse.

## 6. Questions de compréhension

1. **Le modèle est-il inutile avec 0,864 d'exactitude ?** Non. Au seuil 0,15, il a la même exactitude que la méthode « jamais
   de panne », mais il voit 119 pannes sur 136 alors que cette méthode n'en voit aucune. Elle coûterait 1 360 000 DH, contre
   348 500 DH. L'exactitude trompe parce que 86 % des relevés sont sans panne et qu'elle compte toutes les erreurs pareil.
2. **Le seuil 0,5 « parce que c'est le milieu » ?** 0,5 ne serait le bon seuil que si les deux erreurs coûtaient le même prix.
   Ici, il rate 58 pannes sur 136 et coûte 622 000 DH, contre 17 pannes ratées et 348 500 DH à 0,15. Pourtant son exactitude
   est meilleure (0,914) : c'est encore la preuve qu'elle ne suffit pas.
3. **Pourquoi pas pour une forêt aléatoire ?** La régression logistique additionne : chaque variable a un seul coefficient, donc
   coefficient × valeur donne exactement sa part. Une forêt n'a pas de coefficients : elle fait la moyenne d'arbres pleins de
   conditions, et l'effet d'une variable dépend des autres. Il faut alors calculer les valeurs SHAP avec un algorithme prévu
   pour les arbres (TreeSHAP). L'importance par permutation, elle, marche pour tous les modèles.
4. **Un test de comportement échoue, mais pas les tests unitaires ?** Le code est sans doute correct, mais le modèle a appris
   autre chose. Le plus probable est que les données ont changé : colonne dans une autre unité, étiquettes fausses, trop peu de
   pannes. Un réglage ou un seuil différent est aussi possible. Il faut comparer les données et les runs dans MLflow, et ne pas
   livrer ce modèle.

## 7. Le rendu Git

Branche, commits, lien de la pull request, état de la CI (verte ?), tag :

À compléter au moment du rendu. La CI du starter attend le projet dans `TP/TP10` et le workflow à la racine du dépôt.

## 8. Ce qui reste flou

- Comment connaître les vrais coûts d'une panne et d'une fausse alerte dans une usine ? Tout le choix du seuil en dépend.
- Le seuil est choisi et mesuré sur le même jeu de test. Faut-il un troisième jeu de données, seulement pour le choisir ?
- À partir de combien de fausses alertes une équipe arrête-t-elle de les regarder ? Le calcul du coût n'en tient pas compte.

**Mon avis :** ce TP montre que le même modèle peut être bon ou mauvais selon le seuil. Entre 0,30 et 0,15, le modèle n'a pas
changé, mais les pannes ratées sont divisées par deux. Le choix du seuil est donc une décision de l'atelier, pas seulement un
réglage technique.

**Points à retenir :**
1. **L'exactitude baisse quand le choix s'améliore.** De 0,30 à 0,15, elle passe de 0,904 à 0,864, alors que le coût diminue.
2. **0,15 n'est pas le minimum exact.** À 0,13, proche du seuil théorique, le coût mesuré est de 332 500 DH. L'écart tient à
   quatre pannes, donc je garde 0,15, qui donne moins d'alertes.
3. **Mon choix du TP5 change.** L'ADR 004 avait retenu 0,20 en jugeant à l'œil ; à ce seuil, le coût serait de 364 000 DH.
