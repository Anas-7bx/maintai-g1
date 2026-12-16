# Compte rendu · TP5 : suivre les entraînements (MLflow) et versionner les données (DVC)

**Groupe :** G1  ·  **Membres :** MOUSTAGHFIR Ahmed Yassine  ·  **Date :** 16/12/2026

## 1. Mise en place (dans `TP/TP5`)

Dernière ligne de `python -m pytest` après `pip install -r requirements.txt` et `pip install -e .`, une fois `log_run` écrit :

```
32 passed, 4 warnings in 81.68s (0:01:21)
```

Avant cette fonction, les tests de `tests/test_tracking.py` échouent : `log_run` ne renvoyait rien et aucun run n'était enregistré. Le message du test est « aucun run MLflow : log_run n'a rien enregistré ».

`pip install -e .` pose un lien vers ce dossier. Avant, le package `maintai` n'était pas celui de TP5 (l'environnement ne le trouvait pas comme projet éditable). Après, `maintai` pointe vers `TP5` et la version lue est `0.3.0`.

## 2. Sprint 1 : MLflow

`maintai/tracking.py`, fonction `log_run` :

```python
def log_run(params, metrics, model, X_example, data_path) -> str:
    mlflow.set_experiment(EXPERIMENT)
    with mlflow.start_run() as run:
        mlflow.log_params(params)
        mlflow.log_param("data_md5", file_md5(data_path))
        mlflow.log_metrics(metrics)
        mlflow.sklearn.log_model(
            model, name="model", input_example=X_example,
            skops_trusted_types=TRUSTED_TYPES,
        )
    return run.info.run_id
```

Dernière ligne de pytest à la fin du sprint 1 : `32 passed`.

Runs mesurés sur `data/sensors.csv` (5 000 relevés, graine 42, taux de panne 13,6 %) :

| Commande | recall | precision | accuracy |
|---|---|---|---|
| `python -m maintai.train` | 0,750 | 0,622 | 0,904 |
| `python -m maintai.train --C 0.01` | 0,691 | 0,653 | 0,908 |
| `python -m maintai.train --threshold 0.2` | 0,838 | 0,543 | 0,882 |
| `python -m maintai.train --model forest` | 0,728 | 0,562 | 0,886 |
| `python -m maintai.train --threshold 0.15` | 0,875 | 0,500 | 0,864 |

Le baseline (toujours « pas de panne ») a un recall de 0 et une accuracy de 0,864.

Je choisis le run `5fa71eb61e874d85acfe5ce3e9d27073` : régression logistique, C = 1, seuil 0,2. Une panne manquée coûte plus cher qu'une fausse alerte. Le recall passe de 0,750 à 0,838. Le seuil 0,15 monte à 0,875 mais la precision tombe à 0,500.

Dans le `requirements.txt` enregistré avec le modèle, MLflow indique `scikit-learn==1.8.0`. Au TP4, un collègue qui n'avait pas cette version exacte ne pouvait pas relire le fichier `model.joblib`. Ici la version est écrite avec le run.

MLflow écrit `mlflow.db` et `mlruns/` dans le dossier du projet. Ces fichiers ne vont pas dans Git : le `.gitignore` les ignore. Ce sont des historiques locaux, lourds, qu'on peut refaire en relançant l'entraînement.

## 3. Sprint 2 : DVC

`data/sensors.csv.dvc` après `dvc add` sur la v1 (5 000 relevés) :

```
outs:
- md5: 73e0b7cb3c6f795c70c3ddf970b99c15
  size: 126815
  hash: md5
  path: sensors.csv
```

Ce md5 est exactement le paramètre `data_md5` des runs MLflow de la v1. Les deux outils calculent la même empreinte du fichier.

`data/sensors.csv` ne va pas dans Git : il est gros et le `.gitignore` ignore `data/*.csv`. `data/sensors.csv.dvc` est petit : il dit quelle empreinte est la bonne version. Git garde le pointeur, DVC garde le fichier.

Après `python -m maintai.dataset --n 8000 --seed 7` :

```
data\sensors.csv.dvc:
	changed outs:
		modified:           data\sensors.csv
```

| Version | Commit Git local | md5 (8 premiers caractères) | Lignes du fichier |
|---|---|---|---|
| v1 | `efc5d6f` | `73e0b7cb` | 5001 (5000 relevés + en-tête) |
| v2 | `66309d7` | `93fdeef2` | 8001 (8000 relevés + en-tête) |

Ces deux commits sont un Git local, créé seulement pour essayer DVC. Ils ne sont pas sur GitHub.

`git checkout efc5d6f -- data/sensors.csv.dvc` puis `dvc checkout` : le CSV revient à 5001 lignes. On revient ensuite à `66309d7` : 8001 lignes.

Premier essai de `dvc pull` après avoir effacé le CSV et `.dvc/cache`, sans avoir poussé la v2 : échec, fichier manquant sur le remote (`md5: 93fdeef2cac1893c4f720c16457eea75`). Après `dvc push` de la v2 vers `C:/dvc-stockage` : `1 file fetched and 1 file added`, et le CSV fait de nouveau 8001 lignes.

## 4. Relier modèle et données

| Run | data_md5 (8 caractères) | n_train | recall | precision |
|---|---|---|---|---|
| v1, seuil 0,2 | `73e0b7cb` | 4000 | 0,838 | 0,543 |
| v2, seuil 0,2 | `93fdeef2` | 6400 | 0,824 | 0,567 |

On ne peut pas dire que le modèle v2 est meilleur. Le jeu de test n'est pas le même (1 000 lignes contre 1 600, autres tirages). Un recall plus bas peut venir des données, pas du modèle.

## 5. Décision : l'ADR 004

Dans `docs/adr/004-choix-du-modele.md` : régression logistique, C = 1, seuil 0,2, run `5fa71eb61e874d85acfe5ce3e9d27073`, données `73e0b7cb3c6f795c70c3ddf970b99c15`.

## 6. Questions de compréhension

1. Git versionne le code et les petits pointeurs (`sensors.csv.dvc`). DVC versionne les fichiers de données. MLflow versionne les essais : réglages, métriques, modèle.
2. `--local` écrit le remote seulement sur ce PC (`.dvc/config.local`, pas dans Git). Pour que le groupe partage les données, il faut un remote commun (disque partagé ou cloud) sans `--local`, et chacun fait `dvc pull`.
3. Livrer un modèle, c'est le code (le wheel), le fichier `models/`, et les versions exactes des bibliothèques. MLflow range maintenant les versions avec le run, et DVC range l'empreinte des données.

## 7. Le rendu Git

- Les fichiers de ce TP sont poussés sur `main` de `Anas-7bx/maintai-g1`, dans `TP/TP5/MOUSTAGHFIR_Ahmed_Yassine/`. Pas de pull request : la consigne était un push direct, sans force-push.
- Le tag `tp5` n'a pas été créé.
- Avant le commit GitHub : `mlflow.db`, `mlruns/`, `data/sensors.csv` et `.dvc/cache` n'ont pas été ajoutés.

## 8. Ce qui reste flou

Le remote DVC de ce PC est `C:/dvc-stockage`. Un camarade ne le voit pas tant qu'on n'a pas un stockage partagé.
