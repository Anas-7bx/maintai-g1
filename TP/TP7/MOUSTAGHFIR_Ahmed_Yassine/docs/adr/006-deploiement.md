# ADR 006 : déployer MaintAI par une image Docker taguée

Date : 16/12/2026 · Auteurs : MOUSTAGHFIR Ahmed Yassine

## Contexte

Le code de `main` doit rester testé, et la version qui tourne chez un camarade doit être une version déjà testée. On doit pouvoir remettre la version précédente en une minute, sans réinstaller Python ni recopier le code source. Le PC de déploiement n'a que Docker.

## Options étudiées

1. Copier le dépôt sur le PC de déploiement et lancer `uvicorn` : simple sur le PC de développement, mais il faut Python, les bibliothèques et le code. Revenir en arrière veut dire changer de commit et tout réinstaller.
2. Publier l'image sur ghcr.io seulement pour un tag `v*`, puis la lancer avec `deploy/compose.yaml`. Le modèle et les données d'entraînement arrivent à part, dans l'artefact `maintai-modele` de la CI, montés en volumes. La version se choisit par la ligne `MAINTAI_IMAGE` du `.env`.

## Décision

On retient l'option 2. L'image est construite par le job `image` uniquement si le job `test` est vert (`needs: test`). Elle n'est poussée sur ghcr.io que si le commit est un tag `v*` (`startsWith(github.ref, 'refs/tags/v')`). Le mot de passe du registre est `secrets.GITHUB_TOKEN`, déjà fourni par GitHub : il n'est pas écrit dans le fichier.

Sur le PC de déploiement on copie `deploy/` (compose, `.env` écrit à la main), on dézippe l'artefact pour avoir `models/` et `data/` à côté du compose, puis `docker compose up -d`. Revenir en arrière : remettre `MAINTAI_IMAGE=ghcr.io/<compte>/maintai:v0.5.0` dans `.env` et relancer `docker compose up -d`. Le code et Python ne sont pas sur cette machine.

## Conséquences

Ce choix sépare trois choses : le code (dans l'image), le modèle (dans le volume, le même run que les tests) et le secret (le `.env`, jamais dans git). Changer de version ne reconstruit rien. En échange, il faut Docker, un paquet rendu public, et les deux dossiers `models` et `data` au bon endroit : sans eux, `/health` répond `model_loaded: false`. La CI ne voit pas le Wi-Fi, le pare-feu, ni un `.env` manquant. Ce sont ces points que la préproduction vérifie.
