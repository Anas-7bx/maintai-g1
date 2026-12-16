# ADR 005 : ce qui entre dans l'image Docker

Date : 16/12/2026 · Auteurs : MOUSTAGHFIR Ahmed Yassine

## Contexte

On veut lancer MaintAI sur une machine qui n'a pas Python. L'image doit être reproductible. Le modèle entraîné et la clé API ne doivent pas être figés dedans : le modèle change sans changer le code, et une clé écrite dans l'image finit par être copiée partout.

## Options étudiées

1. Tout mettre dans l'image : code, bibliothèques, `models/` et `.env`. Un seul `docker run`, mais chaque nouvel entraînement ou chaque nouvelle clé oblige à reconstruire, et le secret est dans l'image.
2. L'image contient le code et les bibliothèques en versions exactes (`requirements-docker.txt`). Au lancement, on monte `models/` et `data/` en lecture seule, et la clé arrive par `env_file: .env`.

## Décision

On retient l'option 2. Le Dockerfile part de `python:3.11-slim`, installe les bibliothèques avant de copier `maintai` et `ui` (le cache Docker garde l'étape lente), et lance `uvicorn` sur `0.0.0.0:8000`. Compose publie l'API sur le port 8000 et Streamlit sur le port 8501. L'interface appelle `http://api:8000`, le nom du service, pas `localhost`.

## Conséquences

Reconstruire est rapide tant que `requirements-docker.txt` ne change pas. Changer le modèle ne reconstruit pas l'image. La clé n'est ni dans Git ni dans l'image. En échange, sans le volume `./models:/app/models`, `/health` répond et `model_loaded` vaut faux, et une prédiction répond 503. Sans `.env`, la clé n'est pas configurée. `mlflow`, `dvc` et `pytest` restent hors de l'image : on n'entraîne pas et on ne teste pas dans le conteneur.
