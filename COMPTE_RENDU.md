# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** HAITAM salah-eddine · Heure : ·  **Date :** 03/12/2026

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`, à la racine du dépôt https://github.com/Salah-Haitam/session9.
Dans ce dépôt, le projet est lui-même à la racine (pas de sous-dossier `TP/TP7`) : nous avons donc
retiré `working-directory: TP/TP7` du workflow et écrit les chemins `requirements.txt`, `models/`
et `data/sensors.csv` sans préfixe.

Dernière ligne de `python -m pytest` après la mise en place :

```
ERROR tests/test_api.py::test_health - ImportError: DLL load failed while importing _immutabledict_cy: An Application Control policy has blocked this file.
=============================================================== 10 failed, 39 passed, 1 warning, 1 error in 7.90s ================================================================
```

Sur notre PC, Windows (Smart App Control / politique de contrôle des applications) bloque
certains fichiers compilés installés dans le `.venv` : ici `_immutabledict_cy`, une extension
de SQLAlchemy chargée par MLflow. Ce n'est pas une erreur du code : les tests qui en dépendent
échouent en plus des tests du sprint 2 (d'où 10 failed + 1 error au lieu des 8 failed attendus).
Sur la machine Linux de GitHub Actions, sans ce blocage, la même suite donne `5 failed, 45 passed`
après le sprint 1 (voir le run ci-dessous) : c'est l'intérêt de la CI, qui teste sur une machine neuve.

## 2. Sprint 1 : le fichier ci.yml

Le fichier `ci.yml` (les deux jobs) :

```yaml
# Intégration continue de MaintAI (TP7).
# GitHub ne lit ce fichier qu'à la racine du dépôt : .github/workflows/ci.yml
# À chaque push sur main et à chaque pull request : lint, entraînement, tests, image Docker.
# À chaque tag v* (v0.5.0, v0.5.1...) : l'image est en plus publiée sur ghcr.io.

name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

# Le projet est à la racine du dépôt session9 : pas de working-directory à indiquer.

jobs:
  test:
    runs-on: ubuntu-latest             # une machine Linux neuve, prêtée par GitHub
    steps:
      - uses: actions/checkout@v5      # 1. récupérer le code du commit
      - uses: actions/setup-python@v6  # 2. installer Python, comme sur nos PC
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: requirements.txt
      - run: pip install -r requirements.txt   # 3. les bibliothèques, versions figées
      - run: pip install -e .                  #    puis le package maintai (mode éditable)
      - run: ruff check maintai tests ui       # 4. le style
      - run: python -m maintai.dataset         # 5. les données
      - run: python -m maintai.train           #    puis le modèle
      - run: python -m pytest                  # 6. les tests
      - uses: actions/upload-artifact@v6       # 7. le modèle produit, téléchargeable depuis la page du run
        with:
          name: maintai-modele
          path: |
            models/
            data/sensors.csv

  image:
    needs: test                        # ne démarre que si le job test est vert
    runs-on: ubuntu-latest
    permissions:
      contents: read                   # lire le code du dépôt
      packages: write                  # publier l'image sur ghcr.io
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')   # github.ref vaut refs/tags/v0.5.0 pour un tag
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run de la pull request (pull request n°1, `tp7` → `main`) :


| Question                                    | Réponse                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| lien du run (onglet Actions)                | https://github.com/Salah-Haitam/session9/actions/runs/47081596889                                                                                                                                                                                                                                                                                                                                                                                                             |
| durée                                      | 1 min 21 s (job`test` : 1 min 18 s)                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| étape en échec                            | `python -m pytest` (étape 9 du job `test`), code de sortie 1                                                                                                                                                                                                                                                                                                                                                                                                                 |
| étapes et job « skipped »                | l'étape`actions/upload-artifact@v6` (pas d'artefact `maintai-modele`) et tout le job `image` (`needs: test`)                                                                                                                                                                                                                                                                                                                                                                 |
| tests en échec (journal de l'étape rouge) | `5 failed, 45 passed`, tous dans `tests/test_monitoring.py` (sprint 2) : `test_each_request_is_logged_with_its_status_and_duration` (StopIteration : aucune ligne de journal), `test_stats_count_requests_and_server_errors` (`assert 0 == (0 + 3)`), `test_each_prediction_is_written_to_the_log` (FileNotFoundError : `logs/predictions.jsonl` absent), `test_hotter_machines_drift_on_temperature_only` (`assert False`), `test_drift_command_exit_code` (`assert 0 == 1`) |

Les étapes précédentes sont vertes : installation (41 s), `pip install -e .`, `ruff check`,
génération des données et entraînement (7 s).

Remarque : le push du starter sur `main` (avant le sprint 1) avait déjà lancé un run
(https://github.com/Salah-Haitam/session9/actions/runs/47081455050). Le job `test` était vert
car il ne contenait aucune commande, et le job `image`, sans `needs` ni condition `if`, a tenté
de publier l'image avec le tag `main` : refus de ghcr.io (« installation not allowed to Create
organization package ») car le job n'avait pas la permission `packages: write`. C'est exactement
ce que les trois TODO du job `image` empêchent.

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet Actions reste vide : aucun run ne démarre après le push. GitHub ne cherche les workflows
que dans `.github/workflows/` à la racine du dépôt ; un `.github` placé dans un sous-dossier est un
dossier ordinaire, jamais lu. En local, `tests/test_ci.py` le signale (10 failed au lieu de 8, avec
le message « déplacez le dossier .github à la racine du dépôt »).

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Parce que `main` doit toujours passer les tests : c'est la branche dont on publie les versions
(les tags `v*`) et sur laquelle tout le groupe repart. Fusionner un run rouge y fait entrer du
code qui ne marche pas (ici, la surveillance non écrite), casse la CI pour tout le monde et
risque de publier puis déployer une image non vérifiée. On corrige sur la branche, on pousse,
et on ne fusionne que quand le run est vert.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
(collez ici)
```

Réponse de `GET /stats` après vos essais :

```
(collez ici)
```


| Relevés envoyés | Commande                                  | Sortie de`python -m maintai.drift` (variable, écart) | Code de sortie |
| ----------------- | ----------------------------------------- | ----------------------------------------------------- | -------------- |
| normaux           | `simulate --key ...`                      |                                                       |                |
| puis plus chauds  | `simulate --key ... --hotter 15 --seed 2` |                                                       |                |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

- lien : https://github.com/Salah-Haitam/session9/actions/runs/47090054661
- durée : 2 min 37 s (job `test` : 1 min 39 s, job `image` : 53 s)
- résultat : **vert**. `ruff check` : « All checks passed! » ; `python -m pytest` : `50 passed, 4 warnings in 14.29s` ;
  l'artefact `maintai-modele` est produit ; le job `image` construit l'image, et l'étape « Publier l'image »
  est **skipped**, comme prévu, car ce run n'est pas déclenché par un tag `v*`.

En local sur notre PC, la même suite donne `5 failed, 44 passed, 1 error` : les 6 tests de
`test_monitoring.py` passent, et les échecs restants (`test_tracking.py` et une erreur sur `test_health`)
viennent tous du blocage par Windows de `_immutabledict_cy` (SQLAlchemy, utilisé par MLflow), pas du code.

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/…/maintai:…
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
(collez ici)
```


| Essai, depuis un**autre** PC     | Adresse utilisée         | Réponse |
| -------------------------------- | ------------------------- | -------- |
| `GET /health`                    | `http://<IP>:8000/health` |          |
| l'interface Streamlit            | `http://<IP>:8501`        |          |
| `simulate --url ... --hotter 15` |                           |          |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
(collez ici)
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

…

Mise à jour puis retour arrière :


| Étape          | Valeur de`MAINTAI_IMAGE` | Version affichée dans`/docs` | Durée |
| --------------- | ------------------------ | ----------------------------- | ------ |
| version 1       |                          |                               |        |
| version 2       |                          |                               |        |
| retour arrière |                          |                               |        |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

…

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.


| Critère                           | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
| ---------------------------------- | -------------------------------------------- | -------- | -------- |
| Où ça tourne                     |                                              |          |          |
| Ce qu'il faut installer ou payer   |                                              |          |          |
| Suivi des expériences             |                                              |          |          |
| Pipeline d'entraînement planifié |                                              |          |          |
| Mise en service du modèle         |                                              |          |          |
| Surveillance                       |                                              |          |          |
| Quand ça vaut la complexité      |                                              |          |          |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

…

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

…

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   …
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   …
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   …
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   …

## 8. Le rendu Git

- Lien de la pull request : …
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? oui / non

## 9. Ce qui reste flou

…
