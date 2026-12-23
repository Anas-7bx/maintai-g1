# ADR 005 : Contenu de l'image Docker de MaintAI

Date : 23/12/2026 · Auteurs : BAKOUCH Moad

## Contexte
MaintAI doit pouvoir être lancé sur n'importe quelle machine disposant de Docker sans recréer un environnement Python. Il faut décider ce qu'on embarque dans l'image `maintai:0.4.0` et ce qu'on fournit au démarrage, sachant que le modèle est réentraîné régulièrement sans changer le code et que la clé API ne doit jamais être exposée dans une image partagée.

## Options étudiées

1. **Inclure le modèle et tous les fichiers dans l'image** (`COPY models ./models`, sans `.dockerignore`) :
   Le lancement est plus simple (pas besoin de `-v`), mais chaque réentraînement oblige à reconstruire une image de 1,17 Go, le cache saute dès qu'un fichier local change, et `.env` risque de se retrouver dans une couche de l'image.
2. **Monter le modèle par volume et filtrer avec `.dockerignore`** (`-v ./models:/app/models:ro` et `volumes:` dans `compose.yaml`) :
   L'image ne contient que Python 3.11, les bibliothèques figées de `requirements-docker.txt` (dont `scikit-learn==1.8.0`) et le code (`maintai/`, `ui/`). On peut remplacer le modèle sans rebuild, et `.env`, `models/`, `data/`, `mlruns/`, `mlflow.db`, `.dvc/` et `.venv/` restent en dehors de l'image. En contrepartie, oublier le montage `-v` provoque un `model_loaded: false` sur `/health` et un HTTP 503 sur `/v1/predict`.

## Décision
On retient **l'option 2** : le modèle arrive par un volume en lecture seule (`./models:/app/models:ro`), la clé API arrive via `--env-file .env` (`env_file:` dans `compose.yaml`), et `.dockerignore` exclut tout ce qui est secret, local ou lourd.

## Conséquences
Les réentraînements ne demandent plus de reconstruire l'image et les rebuilds après modification du code prennent environ 2 s grâce au cache Docker (contre 76 s au premier build). Il faut en revanche toujours fournir `models/`, `data/` et `.env` au démarrage (ce que centralise `compose.yaml`), et veiller à garder la même version de `scikit-learn` (1.8.0) entre l'entraînement et l'image.
