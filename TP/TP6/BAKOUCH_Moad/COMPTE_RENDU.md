# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G1  ·  **Membres :** BAKOUCH Moad  ·  **Date :** 23/12/2026

---

## 1. Mise en place (dans `TP/TP6`)

Sortie de `docker run hello-world` (première ligne) et de `docker version` (lignes Client et Server) :

```
Hello from Docker!
Client:
 Version:           29.9.3
Server: Docker Desktop 4.99.0 (245822)
 Engine:
  Version:          29.9.3
```

Dernière ligne de `python -m pytest` après la mise en place :

```
5 failed, 33 passed
```

Les 5 échecs correspondent aux tests de `tests/test_docker.py`, avant d'avoir écrit le `Dockerfile`, `.dockerignore` et `compose.yaml`.

## 2. Image et conteneur (pendant le premier build)

1. **Quelle différence entre une image et un conteneur ?**
   L'image (`maintai:0.4.0`) est un modèle figé contenant Linux, Python 3.11, les dépendances et le code. Le conteneur est une instance en cours d'exécution créée à partir de cette image, avec son propre réseau et ses processus isolés.
2. **Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?**
   Docker met en cache chaque étape jusqu'à la première qui change. Comme les dépendances changent rarement et prennent du temps à installer, les placer avant le code évite de relancer `pip install` à chaque modification de `maintai/`.
3. **Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?**
   Un modèle `model.joblib` doit être chargé avec la même version de `scikit-learn` que celle de l'entraînement. Figer `1.8.0` garantit que l'image construite aujourd'hui ou plus tard installe exactement la même version.
4. **Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?**
   L'image sert uniquement à exécuter l'API et Streamlit en service, pas à entraîner ni tester. Enlever ces outils allège l'image et accélère le build.

## 3. Sprint 1 : le Dockerfile

Votre `Dockerfile` :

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

| Build | Durée | Taille de l'image (`docker images`) |
|---|---|---|
| premier build | 76 s | 1,17 Go (255 Mo de contenu) |
| après une modification de `maintai/predict.py` | 1,9 s | 1,17 Go |

Que signifie `CACHED` dans le journal du second build ?

Docker réutilise les couches déjà construites qui n'ont pas changé (`WORKDIR /app`, `COPY requirements-docker.txt .`, `RUN pip install ...`). Seules les étapes `COPY maintai ./maintai` et `COPY ui ./ui` sont réexécutées, d'où 1,9 s au lieu de 76 s.

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` :

```bash
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "$PWD/models:/app/models:ro" maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | 401 `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | 200 `{"failure_probability":1.0,"alert":true,"threshold":0.3,"model_version":"2026-12-23T18:07:13Z"}` |

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

`/health` renvoie `{"status":"ok","model_loaded":false}` et `/v1/predict` renvoie une erreur 503 (`Modèle non chargé`). Le modèle n'est pas copié dans l'image (exclu par `.dockerignore`), donc sans volume `/app/models` reste vide.

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

`docker logs` indique qu'uvicorn tourne bien sur `127.0.0.1:8000`, mais `http://localhost:8002/health` ne répond pas (connexion vide / refusée). Dans un conteneur, `127.0.0.1` n'écoute que depuis l'intérieur du conteneur et bloque les connexions venant du port publié par Docker ; il faut `--host 0.0.0.0`.

## 5. Sprint 2 : Docker Compose

Votre `compose.yaml` :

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

Sortie de `docker compose ps` :

```
NAME            IMAGE           COMMAND                  SERVICE   CREATED        STATUS        PORTS
tp6_exp-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       1 second ago   Up 1 second   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6_exp-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        1 second ago   Up 1 second   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

Elle affiche `http://api:8000`, qui provient de la variable d'environnement `MAINTAI_API_URL` définie dans `compose.yaml` pour le service `ui` et lue par `os.getenv("MAINTAI_API_URL", "http://localhost:8000")` dans `ui/app.py`.

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```
httpx.get('http://api:8000/health')        -> {"status":"ok","model_loaded":true}
httpx.get('http://localhost:8000/health')  -> httpx.ConnectError: [Errno 111] Connection refused
```

Dans le conteneur `ui`, `localhost` désigne le conteneur `ui` lui-même (où seul Streamlit tourne sur le port 8501). Pour joindre le conteneur `api` sur le réseau créé par Compose, il faut utiliser son nom de service : `api`.

`docker compose down` arrête et supprime les deux conteneurs ainsi que le réseau Compose, sans supprimer l'image `maintai:0.4.0`, ni les dossiers `models/` et `data/`, ni `.env`.

Dernière ligne de `python -m pytest tests/test_docker.py` :

```
6 passed
```

## 6. Décision : l'ADR 005

Voir `docs/adr/005-image-docker.md` : le modèle est monté par un volume en lecture seule plutôt que copié dans l'image, et `.dockerignore` exclut les secrets (`.env`), les données, les modèles et les fichiers locaux de développement.

## 7. Questions de compréhension

1. **Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.**
   Dans l'image : Linux + Python 3.11 (`FROM`), bibliothèques figées (`COPY requirements-docker.txt` + `RUN pip install`), code `maintai/` et `ui/` (`COPY`). Au lancement : modèle (`volumes` / `-v ./models:/app/models:ro`), données (`-v ./data:/app/data:ro`), clé API (`env_file` / `--env-file .env`), URL de l'API (`environment: MAINTAI_API_URL`).
2. **Pourquoi la clé API n'est-elle jamais dans l'image ?**
   Parce qu'une image Docker peut être partagée et inspectée couche par couche. Garder `.env` hors de l'image (via `.dockerignore`) et le passer au lancement évite toute fuite et permet d'utiliser une clé différente selon l'environnement.
3. **Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?**
   En plus du code, du modèle et de ses dépendances enregistrées, Docker fige l'environnement complet d'exécution (OS, version exacte de Python et paquets installés) pour que l'API et l'interface tournent de façon identique partout.

## 8. Le rendu Git

Branche `tp6-moad` sur `Anas-7bx/maintai-g1`. `.env`, `models/` et `data/*.csv` restent exclus de Git grâce au `.gitignore`.

## 9. Ce qui reste flou

Comment réduire la taille finale de l'image (1,17 Go sur le disque) et comment attendre automatiquement que `/health` renvoie `model_loaded: true` avant de démarrer le service `ui` (healthcheck Compose).
