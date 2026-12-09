# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G1 ·  **Membres :** Habbaz Adnane  ·  **Date :** 09/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP6.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP6`)

Sortie de `docker run hello-world` (première ligne) et de `docker version` (lignes Client et Server) :

```
Hello from Docker!
Client: 29.8.2
Server: Docker Desktop 4.95.0 (242831) · Engine 29.8.2
```

Dernière ligne de `python -m pytest` après la mise en place :

```
5 failed, 33 passed
```

## 2. Image et conteneur (pendant le premier build)

1. Quelle différence entre une image et un conteneur ?
   L'image est le paquet figé (la recette construite) ; le conteneur est une copie de l'image qui tourne.
2. Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?
   Pour que l'étape lente `pip install` reste en cache quand seul le code change.
3. Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?
   C'est la version qui a écrit le modèle : une autre version pourrait ne pas le relire.
4. Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?
   L'image sert seulement à prédire : on n'y entraîne pas et on n'y teste pas, donc image plus légère.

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
| premier build | 246 s (≈ 4 min) | 1,13 GB |
| après une modification de `maintai/predict.py` | 37 s | 1,13 GB |

Que signifie `CACHED` dans le journal du second build ?

La couche n'a pas changé : Docker la réutilise au lieu de la refaire (ici `pip install`).

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` :

```
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "%cd%\models:/app/models:ro" maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | 401 `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | 200 `{"failure_probability":0.9475,"alert":true,"threshold":0.3,...}` |

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

`"model_loaded":false` puis 503 « Modèle non chargé » : le modèle n'est pas dans l'image, seul le volume l'apporte.

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

Logs : « Uvicorn running on http://127.0.0.1:8000 », mais réponse vide : 127.0.0.1 = le conteneur seul, injoignable depuis le PC.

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
NAME        IMAGE           COMMAND                  SERVICE   CREATED         STATUS        PORTS
tp6-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       5 seconds ago   Up 1 second   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        1 second ago    Up 1 second   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

`http://api:8000`, lue dans la variable `MAINTAI_API_URL` définie par `compose.yaml`.

Prédiction dans l'interface (clé saisie, « Prédire ») : 95 %, « ALERTE : au-dessus du seuil 0.3 ».

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```
{"status":"ok","model_loaded":true}
httpx.ConnectError: [Errno 111] Connection refused
```

Dans le conteneur ui, localhost = ui lui-même, où aucune API ne tourne.

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
38 passed, 4 warnings in 66.88s (0:01:06)
```

**`docker compose down`, que supprime-t-elle ?** Les conteneurs et le réseau `tp6_default` ; ni l'image, ni `models/`, ni `data/`.

## 6. Décision : l'ADR 005

Dans `docs/adr/005-image-docker.md`. Résumez ici votre décision en deux phrases :

Le modèle et les données restent hors de l'image et arrivent par volume, la clé par `--env-file`.
On change ainsi de modèle sans reconstruire l'image, et aucun secret n'est partagé.

## 7. Questions de compréhension

1. Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.
   Dans l'image (`docker build`) : Python, bibliothèques, `maintai/`, `ui/` ; au lancement : modèle et données (`-v`), clé (`--env-file`).
2. Pourquoi la clé API n'est-elle jamais dans l'image ?
   Une image se partage : quiconque l'obtient pourrait lire la clé.
3. Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?
   Le système et Python figés avec les bibliothèques : l'application tourne pareil sur tout PC ou serveur.

## 8. Le rendu Git

- Lien de la pull request : …
- Le tag `tp6` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? non (ignorés par `.gitignore`)

## 9. Ce qui reste flou

…
