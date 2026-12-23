# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G1  ·  **Membres :** Anass HABACHI  ·  **Date :** 23/12/2026

> Travail réalisé seul, dans un dépôt dédié au TP7 : https://github.com/Anas-7bx/TP7_ANASS_HABACHI
> (même structure que le dépôt du groupe : le projet dans `TP/TP7`, le workflow à la racine).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`, à la racine du dépôt (déplacé depuis `TP/TP7/.github`, car GitHub ne lit les workflows
qu'à cet endroit). Le projet, lui, reste dans `TP/TP7` (`working-directory: TP/TP7`).

Dernière ligne de `python -m pytest` après la mise en place :

```
======================= 8 failed, 42 passed, 6 warnings in 82.98s (0:01:22) =======================
```

Les 8 échecs : 3 dans `tests/test_ci.py` (le `ci.yml` à compléter, sprint 1) et 5 dans `tests/test_monitoring.py`
(journal, `/stats` et dérive, sprint 2).

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP/TP7          # le projet est dans ce dossier du dépôt

jobs:
  test:
    runs-on: ubuntu-latest             # une machine Linux neuve, prêtée par GitHub
    steps:
      - uses: actions/checkout@v5      # 1. récupérer le code du commit
      - uses: actions/setup-python@v6  # 2. installer Python, comme sur nos PC
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP/TP7/requirements.txt
      - run: pip install -r requirements.txt   # 3. les bibliothèques, versions figées
      - run: pip install -e .                  #    puis le package maintai
      - run: ruff check maintai tests ui       # 4. le style et les erreurs simples
      - run: python -m maintai.dataset         # 5. les données...
      - run: python -m maintai.train           #    ... puis le modèle
      - run: python -m pytest                  # 6. les tests : un seul échec et la CI est rouge
      - uses: actions/upload-artifact@v6       # 7. le modèle produit, téléchargeable depuis la page du run
        with:
          name: maintai-modele
          path: |
            TP/TP7/models/
            TP/TP7/data/sensors.csv

  image:
    needs: test                        # seulement si le job test est vert
    runs-on: ubuntu-latest
    permissions:
      contents: read                   # lire le code
      packages: write                  # le droit de publier sur ghcr.io
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

En local après le sprint 1 : `5 failed, 45 passed` (les 3 tests de `test_ci.py` passent).

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/Anas-7bx/TP7_ANASS_HABACHI/actions/runs/49853125877 (ci #1, pull request #1 « opened ») |
| durée | 1 min 33 s (job `test` : 1 min 29 s) |
| étape en échec | `Run python -m pytest` : `Error: Process completed with exit code 1.` |
| étapes et job « skipped » | l'étape `actions/upload-artifact` (après pytest) et tout le job `image` (`needs: test`) |
| tests en échec (journal de l'étape rouge) | `5 failed, 45 passed`, tous dans `tests/test_monitoring.py` : `test_each_request_is_logged_with_its_status_and_duration` (StopIteration), `test_stats_count_requests_and_server_errors` (`assert 0 == (0 + 3)`), `test_each_prediction_is_written_to_the_log` (FileNotFoundError `logs/predictions.jsonl`), `test_hotter_machines_drift_on_temperature_only` (`assert False`), `test_drift_command_exit_code` (`assert 0 == 1`, écart affiché 0.00) |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet Actions reste vide : aucun run ne part. GitHub ne cherche les workflows que dans `.github/workflows/` à la
**racine** du dépôt ; un `.github` placé dans un sous-dossier est un dossier ordinaire, jamais lu. Localement,
`test_ci.py` le signale (10 failed au lieu de 8, avec un message demandant de déplacer le dossier).

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Parce que `main` contiendrait alors du code qui ne passe pas les tests : tous les membres partiraient de ce code
cassé, et le prochain tag `v*` publierait une image construite à partir de lui. Le run rouge est la preuve,
obtenue sur une machine neuve, que la modification casse quelque chose : on corrige sur la branche, on pousse, et on
ne fusionne qu'une fois le run vert.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
api-1  | 2026-12-16 17:46:53,443 INFO POST /v1/predict 200 55.0 ms
api-1  | 2026-12-16 17:46:59,709 INFO POST /v1/predict 401 2.0 ms
api-1  | 2026-12-16 17:47:02,712 INFO GET /stats 200 3.6 ms
```

Réponse de `GET /stats` après vos essais :

```
{"requests":102,"errors":0,"mean_latency_ms":56.9,"by_status":{"200":101,"401":1}}
```

Le 401 vient d'un essai de `simulate` avec une mauvaise clé : il est compté dans `by_status`, mais pas dans
`errors`, qui ne compte que les erreurs du serveur (5xx). Une mauvaise clé est une erreur du client.

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` (50 relevés, 10 alertes) | `temperature_c 0.02 ok`, `vibration_mm_s 0.06 ok`, `load_pct 0.02 ok`, `runtime_hours 0.12 ok` : « Pas de dérive. » | 0 |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` (50 relevés, 19 alertes) | `temperature_c 0.76 DÉRIVE`, `vibration_mm_s 0.03 ok`, `load_pct 0.04 ok`, `runtime_hours 0.13 ok` : « Dérive sur : temperature_c. » | 1 |

L'écart vaut 0,76 et non 1,5 (15 °C / 10 °C) parce que `drift` compare la moyenne de **tous** les relevés du
journal : 50 normaux et 50 chauds, donc une hausse moyenne d'environ 7,5 °C, soit environ 0,75 écart-type.

Le run de la pull request après le sprint 2 : lien, durée, résultat.

https://github.com/Anas-7bx/TP7_ANASS_HABACHI/actions/runs/49860083688 (ci #2, « synchronize ») : 2 min 19 s,
**vert**. `50 passed` ; l'artefact `maintai-modele` est produit ; le job `image` construit l'image ; l'étape
« Publier l'image » est skipped (ce n'est pas un tag `v*`). En local : `50 passed` et `ruff` : « All checks passed! ».

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
Image publiée : ghcr.io/anas-7bx/maintai:v0.5.0
```

Run du tag : https://github.com/Anas-7bx/TP7_ANASS_HABACHI/actions/runs/49865954648 (ci #4). Au premier essai,
l'étape de publication a échoué à la toute fin (`error from registry: denied`) alors que les couches étaient
envoyées : le paquet `maintai` venait d'être créé par ce push. Après vérification des droits (le dépôt a le rôle
Admin sur le paquet), « Re-run failed jobs » a publié l'image. Le paquet a ensuite été rendu **Public**.

Sur le PC de déploiement (prénom du membre : Anass ; travail seul, donc mon PC, dans un dossier séparé
`C:\Users\DELL\maintai-prod` qui ne contient ni Python ni code), sortie de `docker compose ps` :

```
NAME                 IMAGE                             COMMAND                  SERVICE   CREATED          STATUS          PORTS
maintai-prod-api-1   ghcr.io/anas-7bx/maintai:v0.5.0   "uvicorn maintai.api…"   api       11 seconds ago   Up 10 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
maintai-prod-ui-1    ghcr.io/anas-7bx/maintai:v0.5.0   "python -m streamlit…"   ui        11 seconds ago   Up 9 seconds    0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Contenu du dossier : `compose.yaml` et `.env.example` (copiés de `deploy/`), `.env` écrit à la main, et
`models/` + `data/sensors.csv` dézippés de l'artefact `maintai-modele` du run du tag.

| Essai, par l'adresse réseau (pas `localhost`) | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://172.20.10.4:8000/health` | `{"status":"ok","model_loaded":true}` |
| l'interface Streamlit | `http://172.20.10.4:8501` | page « MaintAI · prédiction de panne » : 5000 relevés, taux de panne 13.6 %, température moyenne 59.8 °C |
| `simulate --url ... --hotter 15` | `--url http://172.20.10.4:8000 --key ...` | `50 relevés envoyés à http://172.20.10.4:8000 : 16 alertes` |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.48   DÉRIVE
  vibration_mm_s   écart  0.06   ok
  load_pct         écart  0.02   ok
  runtime_hours    écart  0.12   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Le journal de production est neuf : il ne contient **que** les 50 relevés chauds. La moyenne reçue monte donc de
tout le +15 °C, soit 15 / 10 = 1,5 écart-type (1,48 mesuré). Au sprint 2, le journal mélangeait 50 relevés normaux
et 50 chauds : la hausse moyenne n'était que d'environ 7,5 °C, d'où 0,76. L'écart dépend donc de la fenêtre de
relevés comparée, pas seulement de l'ampleur du changement.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/anas-7bx/maintai:v0.5.0` | MaintAI API 0.5.0 | première installation (image téléchargée) |
| version 2 | `ghcr.io/anas-7bx/maintai:v0.5.1` | MaintAI API 0.5.1 | 203 s jusqu'à la réponse de l'API (186 s de `docker compose up -d`, dont le téléchargement de l'image) |
| retour arrière | `ghcr.io/anas-7bx/maintai:v0.5.0` | MaintAI API 0.5.0 | 20 s jusqu'à la réponse de l'API (7,7 s de `docker compose up -d`) |

La version 2 vient de `__version__ = "0.5.1"`, du tag `v0.5.1` et du run
https://github.com/Anas-7bx/TP7_ANASS_HABACHI/actions/runs/51368981809. Le retour arrière est rapide parce que
l'image v0.5.0 est déjà présente sur le PC : Docker n'a rien à télécharger, il recrée seulement les conteneurs.
Après chaque bascule, `/health` répondait `{"status":"ok","model_loaded":true}`.

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut : Docker, un `compose.yaml`, un `.env` écrit à la main (l'image à utiliser et la clé API), et le modèle
avec ses données de référence (`models/`, `data/sensors.csv`) venant de l'artefact du **même** run que l'image.
Il n'y a **pas** : Python, le code source, le dépôt Git, `requirements.txt`, ni de `docker build`. L'image est
construite et testée une seule fois par la CI, puis seulement téléchargée.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | sur nos PC (MLflow, DVC, Docker) et sur les machines prêtées par GitHub (Actions) ; le service tourne sur n'importe quel PC avec Docker | sur un cluster Kubernetes (chez soi ou dans un cloud) | dans le cloud Microsoft Azure (calcul, stockage et points de terminaison gérés) |
| Ce qu'il faut installer ou payer | outils gratuits et open source ; Actions et ghcr.io gratuits pour un dépôt public | installer et maintenir un cluster Kubernetes et Kubeflow : compétences et coût des machines | un abonnement Azure ; on paie le calcul à la minute et le stockage, rien à installer |
| Suivi des expériences | MLflow (paramètres, métriques, modèles), DVC pour les versions des données | Kubeflow Pipelines garde les exécutions et les artefacts ; souvent couplé à MLflow | intégré (jobs, métriques, modèles enregistrés, compatible MLflow) |
| Pipeline d'entraînement planifié | à faire nous-mêmes : un workflow Actions avec `schedule:` (cron), limité en durée et sans GPU | point fort : pipelines en Python (`@dsl.pipeline`), étapes en conteneurs, planification, GPU du cluster | pipelines et jobs planifiés sur des clusters de calcul gérés |
| Mise en service du modèle | image Docker publiée par un tag, lancée avec `docker compose up -d` sur un PC | KServe sur le cluster (montée en charge, plusieurs versions) | points de terminaison gérés (en ligne ou par lots), déploiement en un clic ou par CLI |
| Surveillance | à la main : journal, `/stats`, `python -m maintai.drift`, `docker compose ps` | outils du cluster (Prometheus, Grafana) à installer et configurer | intégrée : métriques, journaux et détection de dérive des données |
| Quand ça vaut la complexité | une petite équipe, un modèle, un serveur : simple, gratuit, tout est dans le dépôt | beaucoup de modèles, réentraînements fréquents, gros volumes, GPU, plusieurs équipes avec une équipe plateforme | une entreprise déjà sur Azure, qui préfère payer le calcul plutôt que gérer des serveurs |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Notre chaîne actuelle : un seul modèle, peu de données, un service sur un PC. Elle est gratuite, elle tient dans
le dépôt, et toute l'équipe la comprend. Je changerais d'avis lorsque MaintAI devra entraîner et servir de nombreux
modèles (un par machine ou par site), réentraîner automatiquement sur de gros volumes, ou garantir une
disponibilité que ne permet pas un seul PC. Je choisirais alors Azure ML si l'entreprise utilise déjà Azure et n'a
personne pour gérer des serveurs, et Kubeflow si elle dispose d'un cluster Kubernetes et d'une équipe pour le maintenir.

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment
revenir en arrière. Résumez en deux phrases :

L'image arrive de ghcr.io (publiée par la CI uniquement sur un tag `v*`, après des tests verts), et le modèle
arrive de l'artefact `maintai-modele` du même run, monté par un volume à côté de `compose.yaml` ; la version en
service est une seule ligne du `.env` (`MAINTAI_IMAGE`). Revenir en arrière, c'est remettre le tag précédent dans
cette ligne et relancer `docker compose up -d` (20 s mesurées), sans rien reconstruire.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie, sur une machine neuve et à chaque push ou pull request, que le projet s'installe à partir de
   `requirements.txt`, que le style est correct (`ruff`), que les données et le modèle se produisent, que les 50
   tests passent et que l'image Docker se construit. Elle ne vérifie pas ce que les tests ne couvrent pas : la
   qualité du modèle sur des données réelles, le bon fonctionnement de l'image une fois lancée (aucun test de fumée
   du conteneur), la configuration du PC de déploiement (`.env`, modèle présent, réseau, pare-feu), ni la dérive
   des données en production.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Parce qu'une image publiée est une version livrable, qui doit être identifiable et stable : `v0.5.0` désigne
   toujours le même code testé, ce qui permet de déployer une version précise et de revenir à la précédente. Publier
   à chaque push remplirait le registre d'images intermédiaires, sans savoir laquelle est en service. Le tag est un
   choix volontaire de livrer.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   De `secrets.GITHUB_TOKEN` : un jeton temporaire que GitHub crée automatiquement pour chaque run et qui expire à
   la fin du job. Ses droits sont ceux déclarés dans `permissions:` (`packages: write` pour publier). Personne
   ne le connaît ni ne l'écrit, et il n'apparaît pas dans le journal.
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le troisième niveau, le modèle : le journal des prédictions (`logs/predictions.jsonl`) et `python -m maintai.drift`,
   qui compare les relevés reçus aux données d'entraînement. `/health` (niveau 1) dit seulement que le service répond
   et que le modèle est chargé ; `/stats` et les logs (niveau 2) disent que les requêtes réussissent (200), pas que
   les réponses sont justes.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/Anas-7bx/TP7_ANASS_HABACHI/pull/1
- La CI est verte sur la pull request : oui (ci #2 vert après le sprint 2 ; ci #3 sur `main`, ci #4 sur `v0.5.0`
  et ci #6 sur `v0.5.1` verts)
- Le tag `tp7` existe sur GitHub : oui (dépôt TP7_ANASS_HABACHI)
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? non (ils sont dans
  `.gitignore` ; seuls les `.env.example` sont versionnés)

## 9. Ce qui reste flou

- Le refus `denied` au premier push vers ghcr.io : il a disparu à la relance, sans modifier ni le workflow ni les
  droits. Je ne sais pas exactement quel délai ou quel état du paquet l'a provoqué.
- Le choix de la fenêtre de relevés pour la dérive : le même +15 °C donne 0,76 ou 1,48 selon ce que contient le
  journal. Comparer seulement les N derniers relevés semble plus juste, mais je ne sais pas comment choisir N.
