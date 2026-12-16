# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G1  ·  **Membres :** MOUSTAGHFIR Ahmed Yassine  ·  **Date :** 16/12/2026

> Le code est sur `https://github.com/aymst10/application_IntelligenteTP7`. Ce fichier est seulement le compte rendu.

## 1. Mise en place

Le fichier lu par GitHub est `.github/workflows/ci.yml` à la racine du dépôt `application_IntelligenteTP7`. Les commandes partent de `TP/TP7` (`working-directory`).

Pytest en local, dans le dossier du TP7, une fois le code de surveillance écrit :

```
52 passed, 4 warnings in 36.57s
```

`ruff check maintai tests ui` : `All checks passed!`

Les 50 tests du sujet passent, plus deux tests ajoutés pour les exercices (`--last` et `max_latency_ms`).

## 2. Sprint 1 : le fichier ci.yml

Le job `test` installe `requirements.txt`, installe le package, lance `ruff check`, `python -m maintai.dataset`, `python -m maintai.train`, puis `python -m pytest`, et dépose l'artefact `maintai-modele`.

Le job `image` a `needs: test`, les permissions `contents: read` et `packages: write`, et ne publie l'image que si `startsWith(github.ref, 'refs/tags/v')`. Un test de fumée télécharge l'artefact, lance l'image, attend `"model_loaded":true` et envoie une prédiction.

| Question | Réponse |
|---|---|
| lien du run | voir l'onglet Actions du dépôt aymst10 après le push |
| étape en échec au sprint 1 | les tests de surveillance, tant que `log_requests` et `mean_shift` ne sont pas écrits |
| job skipped | `image`, tant que `test` est rouge, à cause de `needs: test` |

**Piège.** Si `ci.yml` reste seulement dans `TP/TP7/.github`, l'onglet Actions reste vide : GitHub ne lit les workflows qu'à la racine du dépôt.

On ne fusionne pas une pull request rouge : `main` doit rester un code qui passe les tests.

## 3. Sprint 2 : surveiller

`log_requests` mesure `call_next` avec `time.perf_counter()`, compte la requête, et écrit `GET /health 200 0.7 ms`. `predict` appelle `log_prediction`. `mean_shift` vaut `|moyenne(actuel) - moyenne(référence)| / écart-type(référence)`.

Docker Desktop n'était pas démarré : pas de `docker compose logs` ni de `GET /stats` en vrai. Les écarts ci-dessous sont calculés avec les mêmes tirages que `simulate` (`make_dataset`), comparés aux 5 000 relevés d'entraînement (moyenne 59,80 °C, écart-type 9,995).

| Relevés | Écart de `temperature_c` | Alarme (seuil 0,5) |
|---|---|---|
| 50 normaux, graine 1 | 0,02 | non |
| puis 26 relevés +15 °C, graine 2 | 0,52 | oui |
| les 25 précédents | 0,49 | non |

Le plus petit k qui sonne l'alarme, après 50 relevés normaux, est **26**.

## 4. Sprint 3 : publier et déployer

L'image n'a pas été publiée sur ghcr.io : pas de tag poussé, et le moteur Docker local est arrêté. Le nom prévu est `ghcr.io/aymst10/maintai:v0.5.0`.

Le déploiement chez un camarade n'a pas été fait (un seul PC, Docker arrêté). Le dossier `deploy/compose.yaml` est prêt : il tire `MAINTAI_IMAGE`, monte `models/` en lecture seule, et lit `.env`.

L'écart serait plus grand chez le camarade si le journal ne contient que les relevés chauds, sans les 50 relevés normaux qui diluent la moyenne.

## 5. Comparaison

| Critère | MLflow + Docker + Actions | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | PC et machines GitHub | un cluster Kubernetes | le cloud Microsoft |
| Ce qu'il faut | Docker, un dépôt GitHub | un cluster à installer | un abonnement Azure |
| Suivi des essais | MLflow | pipelines Kubeflow, souvent avec MLflow | expériences Azure ML |
| Entraînement planifié | le workflow Actions | Kubeflow Pipelines | jobs Azure ML |
| Mise en service | l'image Docker | KServe | un endpoint géré |
| Surveillance | `/health`, `/stats`, `drift.py` | outils du cluster | moniteurs de dérive Azure |
| Quand ça vaut le coup | un modèle, une petite équipe | beaucoup de modèles déjà sur Kubernetes | l'entreprise est déjà sur Azure |

Pour MaintAI aujourd'hui : on garde MLflow, Docker et Actions. On changerait si plusieurs modèles tournaient en même temps, ou si l'école imposait Azure.

## 6. Décision : l'ADR 006

`docs/adr/006-deploiement.md` : l'image testée arrive par ghcr.io quand on pose un tag `v*`, le modèle arrive par l'artefact, et le retour arrière consiste à remettre l'ancien tag dans `.env` puis `docker compose up -d`.

## 7. Questions de compréhension

1. La CI vérifie le style, l'entraînement et les tests sur une machine neuve. Elle ne vérifie pas le Wi-Fi du camarade, le pare-feu, ni un `.env` oublié.
2. On ne publie que pour un tag `v*` pour ne pas écraser l'image à chaque commit. Le tag est une version qu'on peut remettre.
3. Le mot de passe est `secrets.GITHUB_TOKEN`, fourni par GitHub le temps du run. Il n'est pas écrit dans le fichier.
4. `/health` dit seulement que le service répond. Les mauvaises prédictions se voient au niveau 3 : le journal `predictions.jsonl` et `python -m maintai.drift`.

## 8. Le rendu Git

- Code : `https://github.com/aymst10/application_IntelligenteTP7`
- Ce compte rendu est sur `maintai-g1`, dans `TP/TP7/MOUSTAGHFIR_Ahmed_Yassine.md`.
- `.env`, `models/` et `data/*.csv` ne sont pas dans Git.

## 9. Ce qui reste flou

Les durées du run GitHub et le déploiement sur un second PC. Le workflow est poussé pour que Actions les mesure.
