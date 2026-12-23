# ADR 006 : Déploiement de MaintAI à partir de l'image CI

Date : 23/12/2026 · Auteurs : BAKOUCH Moad

## Contexte
MaintAI doit être déployé uniquement à partir d'une version qui passe tous les tests automatisés, sans installer Python ni cloner le code sur la machine cible, et avec la possibilité de revenir à la version précédente rapidement en cas de problème. Le modèle n'étant pas dans l'image (ADR 005), il faut aussi définir comment il rejoint le serveur.

## Options étudiées
1. **Reconstruire l'image sur la machine de déploiement** (`git pull` puis `docker compose up --build`) :
   Simple à mettre en place, mais la machine de production a besoin du dépôt et du code, le build peut installer des paquets différents de ceux testés en CI, et un retour arrière oblige à reconstruire.
2. **Publier l'image depuis GitHub Actions sur `ghcr.io` uniquement sur tag `v*`**, et livrer le modèle via l'artefact `maintai-modele` du même run :
   Le job `image` dépend du job `test` (`needs: test`), donc aucune image n'est publiée si un test échoue. Chaque version est identifiée par son tag (`v0.5.0`, `v0.5.1`...), et le serveur n'a besoin que de Docker, `compose.yaml`, `.env`, `models/` et `data/sensors.csv`.

## Décision
On retient **l'option 2** :
- GitHub Actions lance `ruff`, entraîne le modèle, exécute `pytest`, sauvegarde `models/` et `data/sensors.csv` en artefact (`maintai-modele`), puis construit l'image Docker.
- La publication sur `ghcr.io` se déclenche uniquement sur un tag `v*` avec `secrets.GITHUB_TOKEN` (`packages: write`).
- Sur le poste de déploiement, `compose.yaml` référence `image: ${MAINTAI_IMAGE}` lu depuis `.env` (avec `restart: unless-stopped`), et monte `./models`, `./data` et `./logs`.
- Pour mettre à jour ou revenir en arrière, on change simplement la ligne `MAINTAI_IMAGE` dans `.env` puis on lance `docker compose up -d`.

## Conséquences
Le déploiement ne demande ni Python ni code source sur le serveur, et un retour arrière vers une image déjà présente localement ne prend que quelques secondes (pas de rebuild ni de téléchargement). En contrepartie, il faut garder le paquet `ghcr.io` accessible (public ou authentifié), conserver les artefacts `maintai-modele` des versions qu'on veut pouvoir restaurer (GitHub les supprime après 90 jours), et vérifier `/health` et `python -m maintai.drift` après chaque mise à jour.
