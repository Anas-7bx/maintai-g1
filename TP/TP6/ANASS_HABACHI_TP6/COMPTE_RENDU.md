# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G1  ·  **Membres :** Anass HABACHI  ·  **Date :** 09/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP6.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP6`)

Sortie de `docker run hello-world` (première ligne) et de `docker version` (lignes Client et Server) :

```
Hello from Docker!
Client:
 Version:           29.8.2
Server: Docker Desktop 4.95.0 (242831)
```

Dernière ligne de `python -m pytest` après la mise en place :

```
======== 5 failed, 33 passed, 6 warnings in 56.04s =========
```

Les 5 échecs sont dans `tests/test_docker.py` : ils lisent les fichiers Docker, encore à écrire.

## 2. Image et conteneur (pendant le premier build)

1. Quelle différence entre une image et un conteneur ?
   L'image est le paquet figé et nommé (`maintai:0.4.0`) produit par `docker build` à partir du Dockerfile : Linux, Python 3.11, les bibliothèques et le code. Le conteneur est une copie de cette image qui tourne (`docker run`), isolée avec ses propres fichiers, son réseau et ses processus. Une image peut donner autant de conteneurs qu'on veut, tous identiques.
2. Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?
   Chaque instruction crée une couche, et Docker réutilise les couches jusqu'à la première qui change. Les bibliothèques (lent, change rarement) passent donc avant le code (rapide, change souvent) : modifier le code ne relance pas le `pip install`.
3. Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?
   Le modèle (`model.joblib`) a été écrit par scikit-learn 1.8.0 ; une autre version peut refuser de le charger ou prédire différemment. Avec `>=1.5`, deux builds à des dates différentes pourraient installer des versions différentes : la version figée rend l'image reproductible.
4. Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?
   L'image sert seulement à prédire (API et interface). On n'y entraîne pas (mlflow), on n'y versionne pas les données (dvc), on n'y teste pas (pytest) : ces outils restent sur le PC de développement. Les enlever rend l'image plus légère, plus rapide à construire, et réduit ce qui peut casser.

## 3. Sprint 1 : le Dockerfile

Votre `Dockerfile` :

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt
COPY maintai ./maintai
COPY ui ./ui
ENV MAINTAI_MODELS_DIR=/app/models MAINTAI_DATA_PATH=/app/data/sensors.csv
EXPOSE 8000
CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Build | Durée | Taille de l'image (`docker images`) |
|---|---|---|
| premier build | 164,4 s (dont `pip install` 56,7 s) | 1,13 Go |
| après une modification de `maintai/predict.py` | 3,2 s | 1,13 Go |

Que signifie `CACHED` dans le journal du second build ?

Docker a réutilisé la couche déjà construite au lieu de refaire l'étape. Après la modification de `predict.py`, les étapes 2 à 4 (`WORKDIR`, `COPY requirements-docker.txt`, `RUN pip install`) sont `CACHED` ; seules les étapes 5 et 6 (`COPY maintai`, `COPY ui`) sont refaites, car `COPY maintai` est la première couche dont le contenu a changé, et tout ce qui suit est reconstruit. D'où 3 s au lieu de 164 s. (Un build sans aucune modification donne tout en `CACHED`, 2,6 s.)

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` (PowerShell : `${PWD}` remplace le `%cd%` de cmd) :

```
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "${PWD}\models:/app/models:ro" maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | 401 `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | 200 : `failure_probability` 0.9475, `alert` true, `threshold` 0.3, `model_version` 2026-12-09T17:08:52Z |

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

`/health` répond `{"status":"ok","model_loaded":false}` et `/v1/predict` (avec la clé) répond 503 `{"detail":"Modèle non chargé : lancez python -m maintai.train puis redémarrez l'API"}`. L'API démarre, mais `/app/models` est vide : le modèle n'est pas dans l'image (exclu par `.dockerignore`), il doit être monté au lancement par le volume.

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

`docker logs test` affiche `Uvicorn running on http://127.0.0.1:8000` : l'API pense tourner normalement. Mais `curl http://localhost:8002/health` répond `curl: (52) Empty reply from server`. Dans un conteneur, 127.0.0.1 veut dire « ce conteneur seulement » : uvicorn n'écoute pas sur l'interface réseau par laquelle Docker fait passer le port publié (`-p 8002:8000`). Avec `0.0.0.0` (toutes les interfaces), comme dans le `CMD` du Dockerfile, le PC peut joindre l'API.

## 5. Sprint 2 : Docker Compose

Votre `compose.yaml` :

```yaml
# MaintAI en deux conteneurs : l'API et l'interface Streamlit.
# Lancer : docker compose up --build      Arrêter : docker compose down

services:
  api:
    build: .
    image: maintai:0.4.0
    env_file: .env                     # MAINTAI_API_KEY, comme au TP2
    ports:
      - "8000:8000"                    # PC:conteneur
    volumes:
      - ./models:/app/models:ro        # le modèle vient du PC, pas de l'image

  # TODO TP6 sprint 2 : le service ui
  #   - la même image (maintai:0.4.0), avec une autre commande :
  #       ["python", "-m", "streamlit", "run", "ui/app.py",
  #        "--server.address=0.0.0.0", "--server.port=8501", "--server.headless=true"]
  #   - la variable MAINTAI_API_URL : l'adresse de l'API vue depuis ce conteneur (le nom du service, port 8000)
  #   - le port 8501 publié sur le PC
  #   - le dossier data du PC monté dans /app/data, en lecture seule
  #   - depends_on : api

  ui:
    image: maintai:0.4.0               # la même image, une autre commande
    command: ["python", "-m", "streamlit", "run", "ui/app.py",
              "--server.address=0.0.0.0", "--server.port=8501", "--server.headless=true"]
    environment:
      MAINTAI_API_URL: http://api:8000 # l'API vue depuis ce conteneur : le nom du service
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data:ro
    depends_on:
      - api
```

Sortie de `docker compose ps` :

```
NAME                      IMAGE           COMMAND                  SERVICE   CREATED          STATUS          PORTS
anass_habachi_tp6-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       29 seconds ago   Up 28 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
anass_habachi_tp6-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        29 seconds ago   Up 27 seconds   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

`docker compose logs api` : `Uvicorn running on http://0.0.0.0:8000`.

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

`http://api:8000`. Elle vient de la variable d'environnement `MAINTAI_API_URL`, définie dans `compose.yaml` (service `ui`, `environment:`) et lue par `ui/app.py` avec `os.getenv("MAINTAI_API_URL", "http://localhost:8000")`. Hors de Compose, la variable n'existe pas et l'interface garde `http://localhost:8000`. Avec la clé, « Prédire » donne une probabilité de panne de 95 % (0.9475, alerte au-dessus du seuil 0.3).

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```
> httpx.get('http://api:8000/health')
{"status":"ok","model_loaded":true}
> httpx.get('http://localhost:8000/health')
httpx.ConnectError: [Errno 111] Connection refused
```

Chaque conteneur a son propre réseau : dans le conteneur `ui`, `localhost` désigne le conteneur `ui` lui-même, où rien n'écoute sur le port 8000 (seul Streamlit tourne, sur 8501). L'API est dans un autre conteneur. Compose place les deux services sur un même réseau (`anass_habachi_tp6_default`) où chacun se joint par son nom de service : `api`. Dans le navigateur, `localhost:8000` marche parce que `localhost` y désigne le PC, dont le port 8000 est publié vers le conteneur `api` (`ports: "8000:8000"`).

**`docker compose down`** arrête puis supprime les deux conteneurs (`anass_habachi_tp6-ui-1`, `anass_habachi_tp6-api-1`) et le réseau `anass_habachi_tp6_default`. Elle ne supprime ni l'image `maintai:0.4.0` (le prochain `up` repart sans rebuild), ni les dossiers `models/` et `data/` du PC (des montages, pas des données du conteneur), ni `.env`.

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
38 passed, 6 warnings in 81.55s (0:01:21)
```

## 6. Décision : l'ADR 005

Dans `docs/adr/005-image-docker.md`. Résumez ici votre décision en deux phrases :

Le modèle n'est pas dans l'image : il arrive au lancement par un volume en lecture seule, pour pouvoir réentraîner sans reconstruire l'image (au prix d'un 503 si on oublie le volume). Le `.dockerignore` laisse dehors tout ce qui est lourd, local ou secret (`.env`, `models/`, `data/`, MLflow, DVC, `.venv`) : l'image ne porte que Python, les bibliothèques figées et le code.

## 7. Questions de compréhension

1. Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.
   Dans l'image (`docker build`) : Linux et Python 3.11 (`FROM python:3.11-slim`), les bibliothèques figées (`COPY requirements-docker.txt` + `RUN pip install`), le code `maintai/` et `ui/` (`COPY`). Au lancement : le modèle (`-v ./models:/app/models:ro`, `volumes:` dans Compose), les données (`-v ./data:/app/data:ro`), la clé API (`--env-file .env`, `env_file:`), l'URL de l'API pour l'interface (`environment: MAINTAI_API_URL`).
2. Pourquoi la clé API n'est-elle jamais dans l'image ?
   Une image se partage (registre, collègues, serveur) et chacun peut lire ses couches : un secret copié dedans y reste, même supprimé dans une couche suivante. La clé arrive donc au lancement (`--env-file .env`), `.env` est exclu par `.dockerignore` et par `.gitignore`. Cela permet aussi une clé différente par environnement avec la même image.
3. Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?
   Au TP4 on livrait le code (wheel) et le modèle à part, au TP5 la trace de l'entraînement (MLflow) et la version des données (DVC). Docker ajoute l'environnement d'exécution : le système (Linux), la version de Python et les versions exactes des bibliothèques, figés dans une image identique sur tout PC ou serveur. Plus besoin de préparer un `.venv` ; on livre l'image (ou le `Dockerfile` pour la reconstruire) avec le `compose.yaml` qui dit comment la lancer.

## 8. Le rendu Git

- Lien de la pull request : https://github.com/Anas-7bx/maintai-g1/pull/15
- Le tag `tp6` existe sur GitHub : oui
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? **non** (exclus par `.gitignore` ; `mlflow.db` non plus)

## 9. Ce qui reste flou

- La taille de l'image : 1,13 Go sur le disque pour 260 Mo de contenu. Je ne vois pas encore bien comment la réduire (build en plusieurs étapes, image de base plus petite ?) ni si c'est gênant pour un serveur.
- Le déploiement réel : sur un serveur, comment l'image arrive-t-elle (registre comme Docker Hub, ou `docker build` sur place) et comment le dossier `models/` y est-il copié et mis à jour sans arrêter l'API trop longtemps ?
- `depends_on` : il attend que le conteneur `api` démarre, mais pas que le modèle soit chargé. Je ne sais pas encore comment attendre que `/health` réponde `model_loaded:true` avant de lancer l'interface.
- Les différences entre cmd et PowerShell (`%cd%` contre `${PWD}`, `activate.bat` contre `Activate.ps1`) m'ont fait perdre du temps : je dois mieux savoir dans quel terminal je travaille.
