# TP09 - Deploiement et securisation d'une API REST

## Objectif

Construire, tester, optimiser et securiser une API REST
de detection de fraude bancaire utilisant un modele
Random Forest issu du TP02.

## Technologies

- Python 3.13.13
- FastAPI et Flask
- Uvicorn
- Scikit-learn 1.9.1
- Pydantic
- Pytest
- Docker
- HTTPS / TLS
- Git et GitHub

## Architecture

- flask_app.py : API Flask initiale.
- fastapi_app.py : API FastAPI initiale.
- api/main.py : API optimisee.
- api/main_lent.py : comparaison des performances.
- api/brouillon.py : API volontairement vulnerable.
- api/main_securisee.py : API avec protections.
- tests/ : tests fonctionnels et tests de charge.
- attaques/ : experiences pedagogiques locales.
- bilan-tp09.md : resultats experimentaux.

## Installation

Creer un environnement virtuel Python.

    python -m venv .venv

Activer l'environnement sous Windows PowerShell.

    .\.venv\Scripts\Activate.ps1

Installer les dependances.

    python -m pip install -r requirements-dev.txt

Creer le dossier models/ et y placer le fichier model.pkl
issu du TP02.

## Tests fonctionnels

    python -m pytest -v

Resultat observe : 5 tests reussis sur 5.

## Lancement de l'API standard

    uvicorn api.main:app --host 127.0.0.1 --port 8000

Documentation Swagger :

    http://127.0.0.1:8000/docs

## Configuration de la securite

Generer une cle aleatoire dans le fichier .env.

    python -c "import secrets; open('.env','w').write('API_KEY='+secrets.token_urlsafe(32))"

Generer les certificats TLS locaux.

    python -m trustme -d certs

Demarrer l'API securisee.

    uvicorn api.main_securisee:app --host 127.0.0.1 --port 8443 --env-file .env --ssl-certfile certs/server.pem --ssl-keyfile certs/server.key

## Deploiement Docker

    docker build -t fraude-api:securisee .

    docker run --rm -p 127.0.0.1:8082:8000 --env-file .env fraude-api:securisee

Ce deploiement Docker local utilise HTTP.
Le chiffrement TLS reste necessaire en production.

## Resultats experimentaux

| Configuration | req/s | Mediane (ms) | P95 (ms) |
|---|---:|---:|---:|
| Chargement unique | 19 | 45.7 | 89.9 |
| Rechargement du modele | 10 | 97.4 | 124.7 |
| 1 worker | 18 | 1096.3 | 1567.9 |
| 2 workers | 47 | 372.5 | 892.3 |

## Securite

Huit pratiques experimentees :

1. HTTPS et TLS.
2. Authentification par cle API.
3. Gestion des secrets.
4. Validation des entrees.
5. Rate limiting.
6. Gestion des erreurs.
7. Principe du moindre privilege.
8. Journalisation.

## Limites

Le projet constitue un laboratoire pedagogique et non
une architecture bancaire prete pour la production.

Les API vulnerables et les scripts de simulation doivent
etre utilises exclusivement dans un environnement local
autorise, avec des donnees fictives.

## Conclusion

Le modele conserve sa probabilite de reference de 0.8899.
Les mesures et observations detaillees sont disponibles
dans bilan-tp09.md.
