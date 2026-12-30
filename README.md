# devops-tp-equipage

Application Flask de gestion de tâches, réalisée pendant l'atelier DevOps par l'équipe « equipage ».

## Équipe et rôles

| Étudiant | Rôle | Responsabilité | Compte GitHub |
| --- | --- | --- | --- |
| A | Le Capitaine | Application et dépôt Git | @iceee1112 |
| B | Le Maître des Conteneurs | Docker | @abderrahmane200577 |
| C | Le Gardien du Pipeline | CI (qualité et sécurité) | @mehdiHamdi-crypto |
| D | L'Architecte du Cloud | Terraform et déploiement | @Ahmedht69 |

## Routes

| Route | Méthode | Rôle |
| --- | --- | --- |
| `/health` | GET | Vérifie que l'application répond |
| `/tasks` | GET | Liste les tâches |
| `/tasks` | POST | Ajoute une tâche (`{"title": "..."}`) |
| `/tasks/<id>/done` | PUT | Marque une tâche comme terminée |
| `/metrics` | GET | Mesures pour Prometheus |
| `/about` | GET | Nom de l'équipe |

## Lancer l'application avec Python

Python 3.11 ou plus est nécessaire.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
python app.py
```

Dans un second terminal :

```bash
curl http://localhost:5000/health
```

L'application lit sa clé secrète dans la variable d'environnement `SECRET_KEY`.

## Vérifier le code

```bash
ruff check .
pytest --cov=app --cov-fail-under=70
bandit -r app.py
pip-audit -r requirements.txt
```

## Travailler sur le projet

1. Créer une branche à partir de `develop`.
2. Ouvrir une Pull Request vers `develop`.
3. Fusionner après l'approbation du relecteur.

## Docker et Prometheus (Abdou)

### Construire et démarrer en local

Depuis la racine du dépôt, avec Docker Desktop démarré :

```powershell
docker build -t tp-devops:local .
docker run --rm tp-devops:local whoami
```

La deuxième commande doit afficher `appuser`.

Démarrer l’application et Prometheus avec Compose :

```powershell
docker compose up --build -d
docker compose ps
```

L’application doit passer à l’état `healthy`. Vérifier sa route de santé :

```powershell
Invoke-RestMethod http://localhost:5000/health
```

Résultat attendu : `status` vaut `ok`.

### Vérifier Prometheus

Ouvrir [http://localhost:9090](http://localhost:9090) et exécuter la requête :

```promql
up{job="tp-app"}
```

La valeur attendue est `1`. La cible est configurée dans `prometheus.yml` avec le nom de service Compose `app`.

Arrêter les services après le test :

```powershell
docker compose down
```

### Tester l’image publiée sur GHCR

L’image versionnée testée pour la P7 :

```text
ghcr.io/iceee1112/devops-tp-equipage:875d2dc329e41d815c79b20928d2edf3d43695d0
```

La télécharger, puis lancer le conteneur sur le port local `5001` :

```powershell
docker pull ghcr.io/iceee1112/devops-tp-equipage:875d2dc329e41d815c79b20928d2edf3d43695d0
docker run --rm -d --name tp-devops-ghcr -p 5001:5000 ghcr.io/iceee1112/devops-tp-equipage:875d2dc329e41d815c79b20928d2edf3d43695d0
```

Le port `5001` côté ordinateur évite le conflit avec Compose, qui utilise `5000`. Vérifier le conteneur et l’application :

```powershell
docker ps
docker exec tp-devops-ghcr whoami
Invoke-RestMethod http://localhost:5001/health
Invoke-RestMethod http://localhost:5001/tasks
```

Résultats observés pour cette image : le conteneur est `healthy`, `whoami` affiche `appuser`, `/health` répond `{"status":"ok"}` et `/tasks` renvoie une liste vide `[]` au démarrage.

Arrêter le conteneur après le test :

```powershell
docker stop tp-devops-ghcr
```

## Infrastructure Terraform (Ahmed)

Le dossier `infra/` décrit un réseau, une image et un conteneur Docker. Il faut Terraform 1.5 ou plus et Docker démarré.

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `image` | Image à déployer | aucune, obligatoire |
| `environment` | Nom de l'environnement | `staging` |
| `external_port` | Port sur la machine | `8080` |

### Déployer en staging

```bash
cd infra
terraform init
terraform workspace select default
terraform plan -var "image=ghcr.io/iceee1112/devops-tp-equipage:latest"
terraform apply -var "image=ghcr.io/iceee1112/devops-tp-equipage:latest"
curl http://localhost:8080/health
```

Sous PowerShell, utilisez `curl.exe`. Résultat attendu : `{"status":"ok"}`.

### Ajouter la production

Un workspace séparé garde un état Terraform distinct, donc les deux environnements peuvent tourner en même temps.

```bash
terraform workspace new production
terraform apply -var "image=ghcr.io/iceee1112/devops-tp-equipage:latest" -var "environment=production" -var "external_port=8081"
curl http://localhost:8081/health
```

Si le workspace existe déjà : `terraform workspace select production`.

### Tout supprimer

```bash
terraform workspace select production
terraform destroy -var "image=ghcr.io/iceee1112/devops-tp-equipage:latest" -var "environment=production" -var "external_port=8081"
terraform workspace select default
terraform destroy -var "image=ghcr.io/iceee1112/devops-tp-equipage:latest"
```

### Revenir à une version précédente

Chaque image publiée porte l'identifiant complet du commit de `main`. Pour revenir en arrière, remplacez `latest` par cet identifiant dans la commande `terraform apply`.

Ne commitez jamais `terraform.tfstate` : ce fichier peut contenir des secrets et décrit l'état d'une seule machine. Il est exclu par `.gitignore`.

## Difficultés rencontrées

| Difficulté | Solution |
|---|---|
| Werkzeug 2.2.2 ne fonctionne pas avec Python 3.14 | Mise à jour de Flask et Werkzeug |
| Terraform et Docker échouent si Docker Desktop est arrêté | Démarrer Docker Desktop avant les commandes |
| La première installation de `pre-commit` prend plusieurs minutes à cause de Gitleaks | Attendre la fin : les lancements suivants sont rapides |


## Intégration continue

[![CI](https://github.com/iceee1112/devops-tp-equipage/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/iceee1112/devops-tp-equipage/actions/workflows/ci.yml?query=branch%3Adevelop)

Le flux de travail prévu pour les contributions passe par une branche et une pull request vers `develop`. Les vérifications automatiques donnent un retour sur la qualité du code et les tests. La revue et les résultats des vérifications sont à consulter avant la fusion.

```mermaid
flowchart LR
  A[Branche de travail] --> B[Pull request vers develop]
  B --> C[Vérifications automatiques]
  C --> D{Résultats conformes}
  D -->|Oui| E[Revue et fusion]
  D -->|Non| F[Correction sur la branche]
  F --> B
```

Les contrôles de style signalent les écarts de format ou les problèmes détectés par le linter. Les tests vérifient le comportement attendu de l’application et la couverture indique quelles parties du code ont été exercées. Les résultats des exécutions sont disponibles dans l’onglet [Actions](https://github.com/iceee1112/devops-tp-equipage/actions).

Pour une revue, consulter les fichiers modifiés et les résultats associés à la pull request. Si une correction est demandée, mettre à jour la branche de la contribution puis relancer la revue.
