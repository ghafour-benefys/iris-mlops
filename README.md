# Iris MLOps

API de classification des fleurs Iris (FastAPI, scikit-learn), entraînée, validée et déployée sur Azure App Service par GitHub Actions, puis surveillée avec Prometheus et Grafana.

Les résultats et les réponses aux questions du TP sont dans [docs/RAPPORT.md](docs/RAPPORT.md).

## Pipeline

```text
quality (Ruff, Black) ─┐
                       ├─> sonarqube ─> training ─> performance ─> deploy + smoke tests
tests (Pytest) ────────┘
```

Chaque `git push` sur `main` lance le pipeline. Un job en échec empêche tous les suivants, donc le déploiement.

## Exécution locale (Windows)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt

ruff check .
black --check .
python -m pytest -v

python -m app.train
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000
uvicorn app.main:app --port 8000
```

| Endpoint | Méthode | Rôle |
|---|---|---|
| `/` | GET | Accueil |
| `/health` | GET | État du service et du modèle |
| `/predict` | POST | Prédiction |
| `/metrics` | GET | Métriques Prometheus |
| `/docs` | GET | Swagger |

Test de charge, avec l'API démarrée (supprimer `results.jtl` et `jmeter-report` avant de relancer) :

```powershell
jmeter -n -t performance/test.jmx -l results.jtl -e -o jmeter-report
python performance/check_results.py
```

## Configuration de GitHub

Dans `Settings > Secrets and variables > Actions` :

| Type | Nom | Valeur |
|---|---|---|
| Secret | `SONAR_TOKEN` | Jeton SonarQube |
| Secret | `SONAR_HOST_URL` | Adresse du serveur (`https://sonarcloud.io` pour SonarQube Cloud) |
| Secret | `AZURE_CLIENT_ID` | Identité fédérée |
| Secret | `AZURE_TENANT_ID` | Tenant Microsoft Entra |
| Secret | `AZURE_SUBSCRIPTION_ID` | Abonnement |
| Variable | `AZURE_WEBAPP_NAME` | Nom de l'App Service |
| Variable | `AZURE_WEBAPP_URL` | URL HTTPS, sans `/` final |

Le projet est analysé par SonarQube Cloud : la clé du projet et l'organisation sont dans `sonar-project.properties`. L'analyse automatique doit être désactivée dans SonarQube Cloud, car elle est incompatible avec l'analyse lancée par le pipeline.

## Configuration d'Azure

App Service Linux, Python 3.11, groupe `rg-iris-mlops` :

- commande de démarrage : `python -m uvicorn app.main:app --host 0.0.0.0 --port 8000`
- variable d'environnement : `SCM_DO_BUILD_DURING_DEPLOYMENT=true`
- identité fédérée OIDC liée à ce dépôt et à la branche `main`, autorisée à déployer sur l'App Service

## Monitoring

Pour surveiller Azure, remplacer l'hôte dans `monitoring/prometheus.yml`, puis :

```powershell
cd monitoring
docker compose up -d
```

Pour surveiller l'API locale (port 8000) :

```powershell
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d
```

Prometheus : <http://localhost:9090>. Grafana : <http://localhost:3000> (`admin` / `admin`, à changer). La source de données, le tableau de bord et les trois alertes sont chargés automatiquement.
