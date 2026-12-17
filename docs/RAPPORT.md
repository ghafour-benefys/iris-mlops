# Compte rendu : déploiement automatisé d'un système intelligent

## 1. État d'avancement

| Partie | État |
|---|---|
| 1 à 4. Projet, entraînement, API, qualité et tests | Réalisé et vérifié |
| 5. Performances JMeter | Réalisé et vérifié |
| 6. Azure | **À compléter** : ressource non créée |
| 7. Workflow GitHub Actions | Écrit et contrôlé avec actionlint |
| 8. Exécution sur GitHub | Pipeline actif, **déploiement à compléter** |
| 9 et 10. Prometheus et Grafana | Vérifié sur l'API locale, **à refaire sur Azure** |
| 11. Expérimentations | Vérifié localement, sauf celles qui dépendent d'Azure |

Les étapes des cinq premiers jobs ont été exécutées localement le 17/12/2026 : Python 3.11 sous Docker, SonarQube Community 26.12, JMeter 5.6.3. Le pipeline tourne aussi sur GitHub (section 6).

## 2. Entraînement (partie 2)

| Expérimentation | Accuracy | F1 macro |
|---|---|---|
| **LogisticRegression** | **0,9667** | **0,9666** |
| RandomForest | 0,9000 | 0,8997 |

- Les deux expérimentations apparaissent dans MLflow, dans `Iris-MLOps`.
- LogisticRegression est sélectionnée : son F1 est le plus élevé et dépasse le seuil de 0,90. RandomForest seul aurait été refusé de peu.
- `model.joblib` est bien créé (environ 1 Ko).
- Le jeu de validation ne compte que 30 fleurs : une erreur de plus coûte environ 3 points d'accuracy. L'écart entre les modèles reste donc fragile, d'où l'intérêt d'une validation croisée.

![Expérimentations MLflow](mlflow.png)

### Correction apportée au script

Avec MLflow 3.18.2, le script de l'énoncé échoue à l'enregistrement du RandomForest :

```text
UntrustedTypesFoundException: Untrusted types found in the file: ['sklearn.tree._tree.Tree']
```

MLflow enregistre désormais les modèles avec skops, qui refuse les types non déclarés fiables. Le paramètre `skops_trusted_types=["sklearn.tree._tree.Tree"]` a été ajouté à `log_model`. C'est acceptable ici, car le modèle vient d'être entraîné par le script lui-même.

## 3. API (partie 3)

Le package `release/` a été lancé dans un conteneur Python 3.11 neuf, avec `requirements.txt` seul et la commande de démarrage prévue pour Azure. `/`, `/docs`, `/health` et `/metrics` répondent 200. L'exemple de l'énoncé renvoie `{"prediction": 0}`.

## 4. Qualité et tests (partie 4)

| Contrôle | Résultat |
|---|---|
| Ruff, Black | Aucun problème |
| Pytest | 5 tests réussis sur 5 |
| Couverture de `app/main.py` | 97 % |
| SonarQube | 0 bug, 0 vulnérabilité, 0 % de duplication, Quality Gate réussi |

La seule ligne non couverte est `joblib.load`, puisque les tests simulent le modèle.

## 5. Performances (partie 5)

20 utilisateurs, montée en charge de 5 s, 10 itérations, soit 200 requêtes :

| Indicateur | Mesure | Seuil |
|---|---|---|
| Taux d'erreur | 0 % | ≤ 1 % |
| P95 | 44 ms | ≤ 500 ms |

Ces temps sont mesurés en local. Ils ne préjugent pas de ceux du plan gratuit d'Azure.

## 6. Pipeline (parties 7 et 8)

- **Jobs en parallèle** : `quality` et `tests`, qui n'ont pas de `needs`.
- **Dépendances** : `sonarqube` attend `quality` et `tests`, puis `training`, `performance` et `deploy` s'enchaînent.
- **Artefacts** : `test-reports`, `trained-model`, `mlflow-reports`, `performance-reports` et `application`. Le modèle déployé est donc celui qui a passé les tests de charge.

### Première exécution sur GitHub

[Exécution n° 1](https://github.com/ghafour-benefys/iris-mlops/actions/runs/50063297756) : `quality` et `tests` réussissent, `sonarqube` échoue car `SONAR_TOKEN` n'était pas encore configuré. `training`, `performance` et `deploy` ont été ignorés : un échec bloque bien le déploiement.

À compléter : capture de l'onglet Actions et URL de l'application Azure.

## 7. Monitoring (parties 9 et 10)

Prometheus collecte les métriques toutes les 15 s. La cible locale `iris-api-local` est à l'état `UP`. Après l'envoi de prédictions, les compteurs évoluent et les huit visualisations affichent des données.

![Tableau de bord Grafana](grafana.png)

Test de l'alerte « Cible indisponible », en arrêtant puis redémarrant l'API (heures UTC) :

| Heure | Événement |
|---|---|
| 11:37:39 | Arrêt de l'API |
| 11:37:50 | Alerte `Pending` |
| 11:38:50 | Alerte `Alerting`, après la minute prévue |
| 11:39:04 | Redémarrage de l'API |
| 11:40:50 | Retour à `Normal` |

Les alertes de latence et d'erreurs sont configurées, mais n'ont pas été déclenchées.

### Limite du P95 affiché

Grafana affiche un P95 d'environ 95 ms alors que la moyenne est d'environ 3 ms. Par défaut, l'instrumentateur n'utilise que les intervalles 0,1 s, 0,5 s et 1 s pour cette métrique. Quand presque toutes les requêtes durent moins de 100 ms, `histogram_quantile` interpole entre 0 et 100 ms et donne toujours environ 95 ms. L'alerte à 500 ms reste valable, car 0,5 s est une borne exacte. Pour un P95 précis, il faudrait des intervalles plus fins.

## 8. Expérimentations (partie 11)

| Modification | Résultat observé | Déploiement |
|---|---|---|
| Import inutilisé | Échec de Ruff (`import os`) | Bloqué |
| Formatage seul | Ruff réussit, Black échoue | Bloqué |
| Assertion incorrecte | Échec de Pytest (1 échec, 4 réussites) | Bloqué |
| Quality Gate non respecté | Échec de SonarQube (3 nouvelles violations, 0 admise) | Bloqué |
| Seuil F1 à 1,01 | `Model validation failed`, pas de `model.joblib` | Bloqué |
| Seuil P95 à 1 ms | `Performance validation failed` | Bloqué |
| Hyperparamètres modifiés | Nouvel entraînement : RandomForest sélectionné (F1 = 0,933) | À vérifier sur Azure |
| Erreurs corrigées | Les contrôles locaux réussissent | À vérifier sur Azure |
| Arrêt de l'application | Détecté par Prometheus, alerte déclenchée | Fait en local |
| Envoi de prédictions | Métriques mises à jour dans Grafana | Fait en local |

« Bloqué » se déduit du code de sortie non nul de la commande et des dépendances `needs` du workflow. À confirmer par les exécutions sur GitHub.

## 9. Écarts par rapport à l'énoncé

- `skops_trusted_types` dans `app/train.py` (section 2).
- `sonarqube-scan-action` en `v6` au lieu de `v5` : GitHub signale une faille de sécurité dans la `v5`.
- `sonar.organization` et clé de projet propres à SonarQube Cloud.
- Source de données, tableau de bord et alertes Grafana décrits dans des fichiers au lieu d'être créés à la main : la configuration est versionnée et reproductible.
- `docker-compose.local.yml` et `prometheus.local.yml` : surveillance de l'API sans Azure.
- Taux d'erreur : ajout de `or vector(0)` pour afficher 0 % quand aucune erreur 5xx n'existe encore.

## 10. Conclusion

Chaque contrôle arrête la chaîne lorsqu'il échoue, et le modèle déployé est exactement celui qui a été validé. Les limites principales sont l'absence de rollback automatique, un jeu de validation très réduit et des dépendances sans version fixée, comme l'a montré l'échec dû à MLflow.
