# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G1  ·  **Membres :** MOUSTAGHFIR Ahmed Yassine  ·  **Date :** 16/12/2026

## 1. Mise en place (dans `TP/TP6`)

`docker version` : le client est là, le moteur ne tourne pas.

```
Client:
 Version:           29.5.3
 API version:       1.54
docker: failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
```

`docker run hello-world` n'a pas pu démarrer : Docker Desktop n'est pas lancé. Les tests pytest, eux, ne lancent pas Docker. Ils lisent le Dockerfile et le compose.

```
38 passed, 4 warnings in 34.74s
```

## 2. Image et conteneur

1. L'image est le modèle figé (système, bibliothèques, code). Le conteneur est un exemplaire qui tourne, avec ses volumes et ses variables.
2. `COPY requirements-docker.txt` puis `pip install` sont avant `COPY maintai`. Si seul le code change, Docker réutilise le cache des bibliothèques.
3. `scikit-learn==1.8.0` est la version qui a écrit le modèle. Un `>=` pourrait installer une autre version, et `joblib` ne relirait plus le fichier.
4. `mlflow`, `dvc` et `pytest` servent à entraîner et à tester. L'image sert seulement à répondre. Les laisser dedans la rend plus lourde sans servir au démarrage.

## 3. Sprint 1 : le Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt
COPY maintai ./maintai
COPY ui ./ui
ENV MAINTAI_MODELS_DIR=/app/models \
    MAINTAI_DATA_PATH=/app/data/sensors.csv
EXPOSE 8000
CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Build | Durée | Taille de l'image |
|---|---|---|
| premier build | non mesuré : le moteur Docker est arrêté | |
| après une modification de `maintai/predict.py` | non mesuré | |

`CACHED` voudrait dire que Docker n'a pas refait une étape, parce que ses fichiers n'ont pas changé. On le verrait sur l'étape `pip install` au second build. Ici on ne l'a pas vu, faute de moteur.

`.dockerignore` exclut `data/`, `models/`, `.env`, `mlflow.db`, `mlruns/` et `.dvc/`.

## 4. Sprint 1 : lancer un conteneur

Commande prévue, non lancée :

```
docker build -t maintai:0.4.0 .
docker run -d --name test -p 8002:8000 --env-file .env -v ./models:/app/models:ro maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | non obtenu |
| `POST /v1/predict` sans clé | non obtenu |
| `POST /v1/predict` avec la clé | non obtenu |

**Piège 1.** Sans le volume `models`, le fichier `model.joblib` n'est pas dans le conteneur. `/health` répond quand même `ok`, avec `model_loaded` à faux. `/v1/predict` répond 503.

**Piège 2.** Avec `--host 127.0.0.1`, uvicorn n'écoute que dans le conteneur. `docker logs` montre qu'il a démarré, mais `http://localhost:8002/health` depuis le PC ne répond pas. `0.0.0.0` est obligatoire.

La clé à écrire dans `.env` (fichier non commité) est `AYM16Fv2004`.

## 5. Sprint 2 : Docker Compose

```yaml
services:
  api:
    build: .
    image: maintai:0.4.0
    env_file: .env
    ports:
      - "8000:8000"
    volumes:
      - ./models:/app/models:ro
  ui:
    image: maintai:0.4.0
    command: ["python", "-m", "streamlit", "run", "ui/app.py",
              "--server.address=0.0.0.0", "--server.port=8501", "--server.headless=true"]
    environment:
      MAINTAI_API_URL: http://api:8000
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data:ro
    depends_on:
      - api
```

`docker compose ps` : non obtenu, moteur arrêté.

La barre latérale lit `MAINTAI_API_URL`. Dans Compose cette variable vaut `http://api:8000`. Sans la variable, le défaut reste `http://localhost:8000`. Le test `test_ui_reads_the_api_url_from_the_environment` vérifie cette lecture.

`docker compose exec ui` vers `http://api:8000` marche : `api` est le nom du service sur le réseau Compose. Vers `localhost`, ça échoue : dans le conteneur `ui`, localhost c'est lui-même, pas l'API.

Dernière ligne de pytest à la fin du sprint 2 :

```
38 passed, 4 warnings in 34.74s
```

## 6. Décision : l'ADR 005

L'image embarque le code et les bibliothèques figées. Le modèle, les données et la clé arrivent au lancement, par des volumes et par `.env`. Revenir en arrière plus tard, ce sera changer d'image, pas reconstruire le modèle dans l'image.

## 7. Questions de compréhension

1. Le code et les bibliothèques entrent au `docker build` (`COPY`, `RUN pip`). Le modèle, les données et la clé arrivent au lancement (`volumes`, `env_file`).
2. Une clé dans l'image est copiée avec chaque `docker save` ou chaque registre. On la change sans reconstruire, en modifiant `.env`.
3. Au TP4 et au TP5 on livre le code, le modèle et les versions. Docker ajoute l'image qui fait tourner ce code, avec ces versions, sans installer Python sur la machine.

## 8. Le rendu Git

- Fichiers poussés sur `main` de `Anas-7bx/maintai-g1`, dossier `TP/TP6/MOUSTAGHFIR_Ahmed_Yassine/`. Pas de force-push. Pas de pull request.
- Le tag `tp6` n'a pas été créé.
- `.env`, `models/` et `data/*.csv` n'ont pas été ajoutés.

## 9. Ce qui reste flou

Les durées de build et les réponses HTTP du conteneur. Il faut démarrer Docker Desktop, puis relancer `docker compose up --build`.
