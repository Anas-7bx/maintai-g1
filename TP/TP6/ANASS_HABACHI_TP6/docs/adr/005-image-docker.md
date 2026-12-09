# ADR 005 : le contenu de l'image Docker de MaintAI

Date : 09/12/2026 · Auteurs : Anass Habachi

## Contexte
MaintAI doit tourner sur un serveur où personne ne prépare de `.venv` : on livre donc une image Docker
(`maintai:0.4.0`, construite depuis le `Dockerfile`). Il faut décider ce qui entre dans cette image et ce qui arrive
au lancement. Deux contraintes du projet pèsent : le modèle est réentraîné sans changer le code (MLflow et DVC,
TP5), et la clé API est un secret qui ne doit jamais être partagé.

## Décision 1 : le modèle arrive par un volume, il n'est pas dans l'image

### Options étudiées
1. **Modèle dans l'image** (`COPY models ./models`)
   - Gain : l'image se suffit à elle-même ; un seul `docker run` sans `-v`, impossible d'oublier le modèle
     (pas de piège 1 : `model_loaded:false` puis 503) ; le couple code + modèle est figé, donc reproductible.
   - Perte : chaque réentraînement oblige à reconstruire et redistribuer l'image, alors que le code n'a pas changé ;
     l'image grossit à chaque version du modèle ; on mélange deux cycles de vie différents (le code évolue par
     versions, le modèle par réentraînements).
2. **Modèle monté par un volume** (`-v ./models:/app/models:ro`, et `volumes:` dans `compose.yaml`)
   - Gain : changer de modèle = remplacer le dossier et redémarrer le conteneur, sans rebuild ; une même image sert
     plusieurs modèles (comparaison, retour arrière) ; la lecture seule (`:ro`) empêche l'API de modifier le modèle.
   - Perte : le lancement dépend d'un dossier extérieur ; si on oublie le `-v`, l'API démarre mais répond 503
     (observé : `{"status":"ok","model_loaded":false}`) ; il faut documenter quel modèle accompagne quelle image.

### Décision
**Option 2, le volume.** C'est la même règle que le wheel du TP4 : le paquet porte le code, pas le modèle. Le modèle
change sans nouveau code (MLOps, séance 7) ; le mettre dans l'image obligerait à reconstruire une image de 1,13 Go
pour chaque réentraînement. L'oubli du volume est visible tout de suite (`/health` donne `model_loaded:false`), et
`compose.yaml` écrit le montage une fois pour toutes.

## Décision 2 : ce que `.dockerignore` laisse dehors

| Exclu | Pourquoi |
|---|---|
| `.env` | le secret (clé API) : une image se partage (registre, collègues), et un secret entré dans une couche y reste. La clé arrive au lancement par `--env-file .env` / `env_file:`. |
| `models/` | le modèle arrive par un volume (décision 1). |
| `data/` | les données sont lourdes et changent sans nouveau code ; l'interface les lit par un volume (`./data:/app/data:ro`). |
| `mlflow.db`, `mlruns/`, `.dvc/` | le suivi des expériences et le cache DVC servent au développement, pas à la prédiction ; ils sont lourds et propres au PC. |
| `.venv/`, `__pycache__/`, `.pytest_cache/`, `.git/`, `tests/`, `dist/`, `build/` | l'environnement Windows ne marche pas sous Linux (les bibliothèques sont installées par `pip` dans l'image), le reste n'est pas nécessaire pour servir l'API. |

### Option inverse : tout envoyer (pas de `.dockerignore`)
- Gain : rien à maintenir, aucun fichier oublié.
- Perte : la clé API se retrouve dans l'image (fuite dès qu'on la partage) ; contexte de build et image plus lourds,
  builds plus lents ; le cache saute dès qu'un fichier local change (base MLflow, données) ; un `.venv` Windows dans
  une image Linux.

### Décision
Exclure tout ce qui est **lourd, local ou secret**. L'image ne contient que Python 3.11, les bibliothèques figées de
`requirements-docker.txt` (dont `scikit-learn==1.8.0`, la version qui a écrit le modèle) et le code (`maintai/`, `ui/`).

## Conséquences
- Facilite : réentraîner sans rebuild ; partager l'image sans risque pour la clé ; builds rapides après une
  modification du code (3 s au lieu de 164 s grâce au cache des couches).
- Rend plus difficile : le lancement demande deux éléments extérieurs (dossier `models/`, fichier `.env`) ; d'où
  `compose.yaml`, qui les écrit une fois.
- À surveiller : la version de scikit-learn de l'image doit rester celle qui a entraîné le modèle monté ;
  `/health` (`model_loaded`) doit être vérifié après chaque déploiement.
