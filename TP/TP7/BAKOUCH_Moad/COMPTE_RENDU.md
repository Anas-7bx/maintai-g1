# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G1  ·  **Membres :** BAKOUCH Moad  ·  **Date :** 23/12/2026

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

Dans `.github/workflows/ci.yml` à la racine du dépôt, avec `working-directory: TP/TP7` pour exécuter les étapes dans le dossier du projet.

Dernière ligne de `python -m pytest` après la mise en place :

```
8 failed, 42 passed
```

Les 8 échecs viennent de `tests/test_ci.py` (3 tests pour le workflow CI) et `tests/test_monitoring.py` (5 tests pour les logs, `/stats` et `drift.py`).

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (voir `.github/workflows/ci.yml`) comporte deux jobs :
- `test` : checkout, Python 3.11 avec cache pip, installation de `requirements.txt` et `pip install -e .`, `ruff check maintai tests ui`, génération du dataset, entraînement, `python -m pytest`, puis upload de l'artefact `maintai-modele` (`models/` et `data/sensors.csv`).
- `image` (`needs: test`) : `docker build -t maintai:ci .`, puis connexion et push vers `ghcr.io` uniquement si `startsWith(github.ref, 'refs/tags/v')` grâce à `secrets.GITHUB_TOKEN`.

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

Aucun workflow ne se lance dans l'onglet Actions, car GitHub ne lit que les fichiers placés dans `.github/workflows/` à la racine du dépôt.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Fusionner une PR rouge introduit du code cassé dans `main`, bloque les autres membres qui repartent de `main`, et risque de publier une image défectueuse lors du prochain tag. On corrige sur la branche et on attend le vert avant de fusionner.

## 3. Sprint 2 : surveiller

Trois lignes du journal de l'API :

```
2026-12-23 18:07:44,949 INFO GET /health 200 1.7 ms
2026-12-23 18:07:44,962 INFO GET /health 200 0.3 ms
2026-12-23 18:07:44,975 INFO POST /v1/predict 401 1.3 ms
```

Réponse de `GET /stats` après les essais (requêtes `/health`, 1 essai mauvaise clé, 50 relevés normaux, 50 relevés plus chauds) :

```json
{"requests":103,"errors":0,"mean_latency_ms":1.3,"by_status":{"200":102,"401":1}}
```

Le `401` apparaît dans `by_status` mais pas dans `errors`, car `errors` ne compte que les erreurs serveur (5xx).

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` | Code de sortie |
|---|---|---|---|
| 50 normaux (10 alertes) | `python -m maintai.simulate --key ...` | `temperature_c 0.02 ok`, `vibration_mm_s 0.06 ok`, `load_pct 0.02 ok`, `runtime_hours 0.12 ok` — Pas de dérive. | 0 |
| + 50 plus chauds (19 alertes, 100 au total) | `python -m maintai.simulate --key ... --hotter 15 --seed 2` | `temperature_c 0.76 DÉRIVE`, `vibration_mm_s 0.03 ok`, `load_pct 0.04 ok`, `runtime_hours 0.13 ok` — Dérive sur : temperature_c. | 1 |

L'écart de `temperature_c` vaut 0,76 (et non 1,5) parce que `logs/predictions.jsonl` contient les 50 relevés normaux plus les 50 relevés à +15 °C, soit une moyenne décalée d'environ +7,5 °C.

Tests locaux sur la surveillance et la CI (`tests/test_ci.py` et `tests/test_monitoring.py`) : tous passent (`ruff check` OK).

## 4. Sprint 3 : publier et déployer

Test avec un journal de production neuf contenant uniquement les 50 relevés plus chauds (`--hotter 15 --seed 2`, 19 alertes) :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.54   DÉRIVE
  vibration_mm_s   écart  0.01   ok
  load_pct         écart  0.06   ok
  runtime_hours    écart  0.14   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Parce que le journal neuf ne contient que les 50 relevés à +15 °C : la moyenne monte de tout le +15 °C (environ 1,5 écart-type, 1,54 mesuré), au lieu d'être diluée avec 50 relevés normaux (0,76 au sprint 2).

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, `compose.yaml`, un `.env` (avec `MAINTAI_IMAGE` et `MAINTAI_API_KEY`), ainsi que `models/` et `data/sensors.csv` issus de l'artefact `maintai-modele` du même run. Il n'y a ni Python, ni code source, ni dépôt Git, ni `docker build` sur cette machine.

Pour passer à une nouvelle version ou revenir en arrière, on modifie `MAINTAI_IMAGE` dans `.env` (`v0.5.0` <-> `v0.5.1`) puis on lance `docker compose up -d`. Le retour arrière est rapide car l'image précédente est déjà présente en local.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | PC locaux + runners GitHub Actions + un poste avec Docker | Cluster Kubernetes (sur site ou cloud) | Cloud Microsoft Azure (géré) |
| Coût / installation | Gratuit, open source, Actions/ghcr.io gratuits en public | Cluster Kubernetes à installer et administrer | Abonnement Azure facturé au calcul et au stockage |
| Suivi des expériences | MLflow + DVC | Kubeflow Pipelines (souvent avec MLflow) | Intégré (compatible MLflow) |
| Entraînement planifié | Cron GitHub Actions (sans GPU, durée limitée) | Pipelines conteneurisés planifiés sur GPU | Jobs et pipelines planifiés sur clusters gérés |
| Mise en service | Image Docker + `docker compose up -d` | KServe sur Kubernetes (scaling, multi-versions) | Endpoints managés (temps réel ou batch) |
| Surveillance | Logs API, `/stats`, `maintai.drift` | Prometheus / Grafana à déployer | Métriques, logs et dérive intégrés |
| Quand l'utiliser | Petite équipe, un modèle, un serveur | Nombreux modèles, gros volumes, GPU, équipe plateforme | Entreprise déjà sur Azure sans équipe infra |

Pour MaintAI aujourd'hui, notre chaîne actuelle suffit largement : un seul modèle, jeu de données léger, coût nul et maîtrise complète par l'équipe. On passerait sur Azure ML ou Kubeflow si le nombre de modèles, le volume de données ou les exigences de disponibilité dépassaient ce qu'un seul serveur Docker peut gérer.

## 6. Décision : l'ADR 006

Voir `docs/adr/006-deploiement.md` : image publiée sur `ghcr.io` par la CI uniquement sur tag `v*` après tests verts, modèle récupéré via l'artefact `maintai-modele` du même run, et version pilotée par `MAINTAI_IMAGE` dans `.env` pour un retour arrière rapide sans rebuild.

## 7. Questions de compréhension

1. **Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?**
   Elle vérifie sur une machine propre que les dépendances s'installent, que le lint (`ruff`) passe, que le dataset et le modèle se génèrent, que les tests unitaires réussissent et que l'image Docker se construit. Elle ne vérifie pas ce que les tests ne couvrent pas : qualité sur des données réelles de production, configuration du poste de déploiement (`.env`, réseau, volume monté) ni dérive en service.
2. **Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?**
   Pour ne publier que des versions stables et identifiées (`v0.5.0`, `v0.5.1`) sur lesquelles on peut déployer et revenir en arrière, sans polluer le registre à chaque commit intermédiaire.
3. **Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?**
   De `secrets.GITHUB_TOKEN`, généré automatiquement par GitHub pour la durée du job avec les permissions déclarées (`packages: write`).
4. **`/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?**
   Le niveau modèle : le journal `logs/predictions.jsonl` et `python -m maintai.drift`. `/health` vérifie seulement que l'API répond et qu'un modèle est chargé, et `/stats` vérifie seulement les codes HTTP et la latence.

## 8. Le rendu Git

Branche `tp7-moad` sur `Anas-7bx/maintai-g1`. `.env`, `models/`, `logs/` et `data/*.csv` sont exclus par `.gitignore`.

## 9. Ce qui reste flou

Comment choisir la bonne fenêtre glissante (les N derniers relevés) pour `maintai.drift` afin d'éviter que les anciens relevés normaux ne masquent une dérive récente.
