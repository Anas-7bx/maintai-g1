# ADR 005 : le modèle hors de l'image Docker, apporté par un volume

Date : 09/12/2026 · Auteurs : Habbaz Adnane

## Contexte
MaintAI doit tourner sur un serveur sans `.venv` préparé : on l'emballe dans une image `maintai:0.4.0`.
Il faut décider ce qui entre dans l'image et ce qui arrive au lancement (modèle, données, clé API).

## Options étudiées
1. **Modèle dans l'image** (`COPY models`) : une seule chose à livrer, l'image marche seule.
   Mais chaque nouveau modèle impose un rebuild et une nouvelle image ; l'image grossit ; code et modèle sont liés.
2. **Modèle par volume** (`-v ./models:/app/models:ro`) : on change de modèle sans reconstruire (MLOps, séance 7),
   l'image reste légère et réutilisable. Mais il faut fournir le dossier `models/` au lancement, sinon 503.

## Décision
Option 2 : le modèle et les données arrivent par volume (lecture seule), la clé par `--env-file .env`.
Raison : le modèle et les données changent sans nouveau code, le code et les bibliothèques changent à chaque version.

`.dockerignore` laisse dehors :
- `.venv/`, `__pycache__/`, `.git/`, `tests/`, `dist/`, `build/` : lourds ou inutiles pour servir ; les mettre grossirait l'image.
- `data/`, `models/` : apportés par volume ; les mettre lierait l'image à une version du modèle.
- `.env` : secret ; dans l'image, toute personne qui récupère l'image lirait la clé.
- `mlflow.db`, `mlruns/`, `.dvc/` : outils d'entraînement et de suivi, inutiles pour servir.

Ce que l'autre choix ferait gagner : une image autonome (aucun volume à oublier). Perdre : rebuild à chaque modèle, image plus lourde, risque de fuite du secret.

## Conséquences
- Facilite : changer de modèle = remplacer `models/` et redémarrer le conteneur ; image partageable sans secret.
- Plus difficile : oublier `-v` donne `model_loaded: false` puis 503 ; il faut lancer `python -m maintai.train` avant.
- À surveiller : la version de scikit-learn de l'image (`==1.8.0`) doit rester celle qui a écrit le modèle.
