# ADR 006 : déployer MaintAI à partir de l'image publiée par la CI

Date : 23/12/2026 · Auteurs : Anass Habachi

## Contexte
Le chef de projet veut que la version en service soit une version **testée**, et qu'on puisse la remplacer par la
précédente en une minute. Depuis le TP6, l'image n'existe que sur le PC qui l'a construite, et le modèle n'est pas
dans l'image (ADR 005 : il arrive par un volume). Il faut donc décider comment l'image et le modèle arrivent sur le
PC de déploiement, et comment on revient en arrière.

## Décision 1 : l'image vient de ghcr.io, publiée par la CI sur un tag `v*`

### Options étudiées
1. **Construire l'image sur le PC de déploiement** (copier le code, `docker compose up --build`)
   - Gain : rien à publier, pas de registre ni de droits à gérer.
   - Perte : il faut le code source et un build sur la machine de production ; l'image qui tourne n'est pas celle
     que la CI a testée (bibliothèques retéléchargées, fichiers locaux modifiés) ; un retour arrière impose de
     reconstruire l'ancienne version.
2. **Image publiée sur ghcr.io par GitHub Actions, seulement pour un tag `v*`**
   - Gain : l'image est construite une seule fois, après 50 tests verts (`needs: test`) ; chaque version a un nom
     fixe (`ghcr.io/anas-7bx/maintai:v0.5.0`) ; le PC de déploiement n'a besoin ni de Python ni du code ; aucun mot
     de passe écrit (`secrets.GITHUB_TOKEN`, `packages: write`).
   - Perte : il faut un registre, des droits sur le paquet et une visibilité publique (sinon `unauthorized` au
     `docker pull`) ; le premier téléchargement est long (186 s mesurées pour la v0.5.1).

### Décision
**Option 2.** C'est la seule qui garantit que ce qui tourne est exactement ce qui a été testé. Le tag `v*` est un
choix volontaire de livrer : on ne publie pas à chaque push.

## Décision 2 : le modèle vient de l'artefact du même run

Le modèle (`models/`) et les données de référence (`data/sensors.csv`, utilisées par `drift`) sont téléchargés
depuis l'artefact `maintai-modele` du run du tag, dézippés **à côté** de `compose.yaml`, et montés par des volumes
(`./models:/app/models:ro`, `./data:/app/data:ro`). On garde ainsi la règle de l'ADR 005 (le modèle n'est pas dans
l'image), tout en associant chaque image au modèle produit par le même run. Le journal `logs/` reste sur le PC de
déploiement : c'est lui qui alimente la surveillance de la dérive.

## Décision 3 : la version en service est une ligne du `.env`

`compose.yaml` ne contient pas de `build:` mais `image: ${MAINTAI_IMAGE}`. Le `.env`, écrit à la main sur le PC de
déploiement et jamais versionné, donne l'image et la clé API :

```
MAINTAI_IMAGE=ghcr.io/anas-7bx/maintai:v0.5.0
MAINTAI_API_KEY=...
```

- **Mettre à jour** : remplacer le tag par `v0.5.1`, puis `docker compose up -d`.
- **Revenir en arrière** : remettre `v0.5.0`, puis `docker compose up -d`. Mesuré : 7,7 s pour `up -d` et 20 s
  jusqu'à la première réponse de l'API, car l'image précédente est encore sur le PC et Docker ne télécharge rien.
- **Vérifier** : `docker compose ps` (l'image en service), `/docs` (la version), `/health` (`model_loaded: true`).

`restart: unless-stopped` relance les conteneurs après un plantage ou un redémarrage du PC.

## Conséquences
- Facilite : un déploiement sans Python ni code ; un retour arrière en moins d'une minute, sans rien reconstruire ;
  la version en service est lisible dans `.env` et dans `docker compose ps`.
- Coûte : le paquet doit rester public (ou il faut un `docker login` sur le PC de déploiement) ; l'artefact doit
  être téléchargé à la main depuis la page du run (compte GitHub nécessaire) ; les artefacts expirent après 90 jours,
  il faut donc conserver le modèle d'une version qu'on veut pouvoir restaurer.
- À surveiller : la cohérence entre l'image et le modèle (même run, même version de scikit-learn) ; après chaque
  bascule, `/health` et `python -m maintai.drift` dans le conteneur ; les anciennes images, qui occupent de la place
  sur le PC mais permettent le retour arrière.
