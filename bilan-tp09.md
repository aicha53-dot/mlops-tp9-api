# TP09 - Bilan

## Mesures (etapes 6 et 7)

| Mesure | req/s | Mediane (ms) | P95 (ms) |
|---|---:|---:|---:|
| Modele charge une seule fois | 19 | 45.7 | 89.9 |
| Modele recharge a chaque appel | 10 | 97.4 | 124.7 |
| 1 processus, 20 clients | 18 | 1096.3 | 1567.9 |
| 2 processus, 20 clients | 47 | 372.5 | 892.3 |

## Analyse des performances

- Nombre de processeurs logiques : 20.
- Le chargement unique reduit la latence mediane de 53.08 %.
- La version lente presente une latence mediane 2.13 fois plus elevee.
- Deux workers multiplient le debit observe par 2.61.
- La latence mediane diminue de 66 % avec deux workers.
- La probabilite de reference reste 0.8899.

## Securite (etapes 9 a 16)

| Pratique | Attaque | Brouillon | Version securisee |
|---|---|---|---|
| 1 HTTPS | Espion local | Cle et JSON lisibles | Donnees applicatives chiffrees |
| 2 Cle API | Dictionnaire | Cle admin trouvee en 11 essais | 14 refus HTTP 401 |
| 3 Secrets | Docker history | Cle de demonstration visible | Aucune API_KEY integree |
| 4 Validation | Six entrees piegees | 3 HTTP 200 et 3 HTTP 500 | 6 HTTP 422 |
| 5 Limite de debit | 100 requetes | 100 HTTP 200 en 1.8 s | 60 HTTP 200 et 40 HTTP 429 en 0.9 s |
| 6 Erreurs discretes | montant = abc | HTTP 500, 5674 caracteres avec debug | HTTP 422, 151 caracteres |
| 7 Sans privileges | Creation de fichier dans models/ | root : ecriture autorisee | app : Permission denied |
| 8 Journal | Lecture des logs | Cle et transaction visibles | ID, version, probabilite et duree |

## Tests fonctionnels

- 5 tests Pytest reussis sur 5.
- Aucun test echoue.
- Duree en mode detaille : 4.61 s.
- Prediction dans Docker : 0.8899.
- Code HTTP de la prediction : 200.

## Difficultes rencontrees et solutions

1. Conflit du port 8000 (WinError 10048).
   Solution : arret de l'ancien serveur.

2. Latence excessive avec localhost.
   Mediane localhost : 2085.8 ms.
   Mediane IPv4 : 42.4 ms.
   Solution : utilisation de 127.0.0.1.
   Cause probable : tentative IPv6 avant IPv4.

3. Connexion refusee (WinError 10061).
   Solution : redemarrage du serveur et verification de /health.

4. Probleme de guillemets PowerShell avec docker run sh -c.
   Solution : verification de la variable avec Python dans le conteneur.

5. Divulgation des erreurs avec debug=True.
   Solution : debug=False.
   Taille de la reponse apres correction : 21 caracteres.

## Limites et ameliorations

- Rate limiting en memoire, non partage entre les workers.
- Les cles invalides ne sont pas comptabilisees par le quota.
- Certificats TLS locaux reserves aux tests.
- Utilisation de HTTP dans les conteneurs du laboratoire.
- En production : Redis, API Gateway, gestionnaire de secrets,
  certificats TLS reconnus et centralisation des journaux.

## Conclusion

L'API REST de detection de fraude a ete construite, testee,
optimisee et securisee dans un environnement local.

Les huit bonnes pratiques de securite ont ete experimentees.
Le modele conserve sa probabilite de reference de 0.8899.
