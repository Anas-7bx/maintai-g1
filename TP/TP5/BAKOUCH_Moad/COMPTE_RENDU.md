# Compte rendu · TP5 : suivre les entraînements (MLflow) et versionner les données (DVC)

**Groupe :** G1  ·  **Membres :** BAKOUCH Moad  ·  **Date :** 23/12/2026

---

## 1. Mise en place (dans `TP/TP5`)

Dernière ligne de `python -m pytest` après `pip install -r requirements.txt` et `pip install -e .` :

```
5 failed, 27 passed
```

Quels tests échouent, et pourquoi ?

Les 5 tests de `tests/test_tracking.py` échouent (`test_training_creates_a_run`, `test_run_records_metrics`, `test_run_records_data_version`, `test_run_stores_the_model`, `test_options_change_the_run`) car `log_run` dans `maintai/tracking.py` n'est pas encore implémentée et n'enregistre aucun run dans MLflow. Les autres tests passent car ils ne dépendent pas du suivi MLflow.

Avant `pip install -e .`, où pointait le package `maintai` installé dans l'environnement ? Et après ?

Avant, `maintai` pointait vers l'ancien dossier (TP4) dans le `.venv`. Après `pip install -e .` dans le dossier du TP5, `pip show maintai` pointe en mode éditable (`Editable project location`) vers le dossier du TP5.

## 2. Sprint 1 : MLflow

Votre fonction `log_run` (`maintai/tracking.py`) :

```python
def log_run(params: dict, metrics: dict, model, X_example, data_path: Path) -> str:
    """Enregistre un entraînement : paramètres, version des données, métriques et modèle. Renvoie l'id du run."""
    mlflow.set_experiment(EXPERIMENT)
    with mlflow.start_run() as run:
        mlflow.log_params(params)
        mlflow.log_param("data_md5", file_md5(data_path))
        mlflow.log_metrics(metrics)
        mlflow.sklearn.log_model(
            model,
            name="model",
            input_example=X_example,
            skops_trusted_types=TRUSTED_TYPES,
        )
    return run.info.run_id
```

Dernière ligne de `python -m pytest tests/test_tracking.py` après implémentation :

```
5 passed
```

Vos runs (au moins quatre), relevés dans MLflow :

| Commande | recall | precision | accuracy | run_id (8 car.) |
|---|---|---|---|---|
| `python -m maintai.train` | 0.750 | 0.622 | 0.904 | `bf02a272` |
| `python -m maintai.train --C 0.01` | 0.691 | 0.653 | 0.908 | `2ed743d9` |
| `python -m maintai.train --threshold 0.2` | 0.838 | 0.543 | 0.882 | `4c11eb8d` |
| `python -m maintai.train --model forest` | 0.728 | 0.562 | 0.886 | `4563749e` |
| `python -m maintai.train --threshold 0.15` | 0.875 | 0.500 | 0.864 | `f7b584f4` |

Tous ces runs utilisent le même `data_md5` (`b7fec427`) et `n_train = 4000` (baseline : recall `0.0`, accuracy `0.864`).

Quel run choisiriez-vous pour MaintAI, et pourquoi ? (Rappel : une panne manquée coûte plus cher qu'une fausse alerte.)

Je choisis `python -m maintai.train --threshold 0.2` (run `4c11eb8d`). Le recall monte à 0.838 contre 0.750 par défaut, ce qui réduit fortement le nombre de pannes ratées, tout en gardant une precision de 0.543. À `--threshold 0.15`, on monte à 0.875 de recall mais la precision tombe à 0.500 (une fausse alerte sur deux) et l'accuracy retombe au niveau du baseline (0.864). `--C 0.01` fait baisser le recall à 0.691 et `--model forest` est moins bon sur les deux critères (0.728 / 0.562).

Dans `mlflow ui`, ouvrez le modèle d'un run. Quelle version de scikit-learn est indiquée dans son `requirements.txt` ? Quel problème du TP4 cela règle-t-il ?

Le `requirements.txt` du modèle indique `scikit-learn==1.8.0` (avec `numpy==2.4.4`, `pandas==3.0.2`, `scipy==1.18.1`, `skops==0.16.0`, `mlflow==3.18.0`). Au TP4, le modèle `model.joblib` était sauvegardé sans indiquer les versions exactes utilisées pour l'entraîner. Avec MLflow, chaque modèle embarque ses dépendances exactes pour pouvoir être rechargé sans mauvaise surprise.

Où MLflow enregistre-t-il les runs sur votre disque ? Ces fichiers vont-ils dans Git ? Pourquoi ?

MLflow écrit dans `mlflow.db` (base SQLite pour les paramètres et métriques) et `mlruns/` (artefacts et modèles sauvegardés). Ils ne vont pas dans Git (exclus dans `.gitignore`) car ce sont des fichiers binaires et générés qui grossissent à chaque essai et sont locaux à chaque machine.

## 3. Sprint 2 : DVC

Contenu de `data/sensors.csv.dvc` après `dvc add data/sensors.csv` :

```yaml
outs:
- md5: b7fec4274774842dc1f48202c6013490
  size: 121814
  hash: md5
  path: sensors.csv
```

Comparez la valeur `md5` de ce fichier au paramètre `data_md5` de votre dernier run MLflow. Que constatez-vous ?

C'est exactement la même empreinte (`b7fec4274774842dc1f48202c6013490`). Ça permet de retrouver avec certitude quelles données exactes ont servi à entraîner un run MLflow donné.

Pourquoi `data/sensors.csv` ne va pas dans Git, alors que `data/sensors.csv.dvc` y va ?

`data/sensors.csv` est un fichier de données qui peut devenir très lourd ; Git n'est pas fait pour stocker de gros fichiers qui changent souvent. À l'inverse, `data/sensors.csv.dvc` ne fait que quelques lignes (md5, taille, nom du fichier) et sert de pointeur versionné dans Git.

Après `python -m maintai.dataset --n 8000 --seed 7`, que dit `dvc status` ?

```
data/sensors.csv.dvc:
	changed outs:
		modified:           data/sensors.csv
```

DVC détecte que `data/sensors.csv` a changé par rapport au md5 enregistré dans le fichier `.dvc`.

| Version | Commit Git (`git log --oneline`) | md5 (8 premiers caractères) | Nombre de lignes |
|---|---|---|---|
| v1 | `bc324ff Données v1` | `b7fec427` | 5000 |
| v2 | `73120da Données v2` | `31ef5ebb` | 8000 |

Revenez à la v1 (`git checkout <commit> -- data/sensors.csv.dvc`, puis `dvc checkout`). Combien de lignes contient `data/sensors.csv` ? Puis revenez à la v2.

En revenant au commit v1 puis `dvc checkout`, `data/sensors.csv` repasse à 5000 relevés. En revenant sur `HEAD` puis `dvc checkout`, on retrouve les 8000 relevés de la v2.

Supprimez `data/sensors.csv` et le dossier `.dvc/cache`, puis lancez `dvc pull`. Que se passe-t-il ?

```
A       data/sensors.csv
1 file fetched and 1 file added
```

DVC lit `data/sensors.csv.dvc`, récupère le fichier correspondant depuis le stockage distant configuré, le remet dans le cache puis restaure `data/sensors.csv` (8000 relevés).

## 4. Relier modèle et données

Entraînez un modèle sur la v2. Dans `mlflow ui`, comparez ce run à celui de la v1 avec les mêmes réglages :

| Run | data_md5 (8 caractères) | n_train | recall | precision |
|---|---|---|---|---|
| v1 (`bf02a272`) | `b7fec427` | 4000 | 0.750 | 0.622 |
| v2 (`d1d2b652`) | `31ef5ebb` | 6400 | 0.741 | 0.650 |

Peut-on dire que le modèle v2 est « meilleur » ? Pourquoi faut-il être prudent en comparant deux runs entraînés sur des données différentes ?

Non. Le recall baisse un peu (0.741 contre 0.750) pendant que la precision monte (0.650 contre 0.622). Surtout, les deux modèles n'ont pas été évalués sur le même jeu de test (1000 relevés avec 13,6 % de pannes pour v1, contre 1600 relevés avec 12,8 % de pannes pour v2). Pour comparer deux modèles proprement, il faut un jeu de test identique.

## 5. Décision : l'ADR 004

Voir `docs/adr/004-choix-du-modele.md` (régression logistique `C = 1.0`, seuil `0.2`, run `4c11eb8d`, données v1 `b7fec427`).

## 6. Questions de compréhension

1. **Quelle différence entre Git, DVC et MLflow ? Que versionne chacun ?**
   Git versionne le code source et les fichiers `.dvc`. DVC versionne les fichiers de données lourds (stockés hors de Git dans un cache et un stockage partagé). MLflow suit les entraînements (paramètres, `data_md5`, métriques, modèles et versions de bibliothèques).
2. **Pourquoi le stockage DVC est-il ajouté avec `--local` dans ce TP ? Que faudrait-il pour que tout le groupe partage les mêmes données ?**
   Parce que le stockage est un chemin local propre à mon ordinateur, donc il est écrit dans `.dvc/config.local` (ignoré par Git). Pour le partager en équipe, il faut configurer un stockage commun (S3, Google Drive, serveur partagé) sans `--local` afin que `.dvc/config` soit commité dans Git.
3. **Livrer un modèle, c'est trois choses (TP4). Lesquelles, et où sont-elles maintenant ?**
   Le code (dans Git), le modèle entraîné (dans MLflow via son `run_id`) et les versions exactes des bibliothèques (dans le `requirements.txt` enregistré avec le modèle dans MLflow), reliés aux données versionnées par DVC grâce au `data_md5`.

## 7. Le rendu Git

Branche `tp5-moad` sur `Anas-7bx/maintai-g1`. `mlflow.db`, `mlruns/`, `data/sensors.csv` et `.dvc/cache` n'apparaissent pas dans `git status` grâce au `.gitignore`.

## 8. Ce qui reste flou

Comment choisir le meilleur stockage DVC en équipe (S3, Drive, serveur) et gérer les droits d'accès sans conflit quand plusieurs personnes mettent à jour les données.
