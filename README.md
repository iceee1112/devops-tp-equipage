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
