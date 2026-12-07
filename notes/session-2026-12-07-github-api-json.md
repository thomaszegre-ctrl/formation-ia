# Session du 7 décembre 2026 — GitHub, API et JSON

## Acquis de la session

- Un **repo** = un classeur de projet versionné (Git = l'outil, GitHub = l'hébergement).
- Une **étoile** (star) = le « j'aime » de GitHub, mesure de popularité d'un repo.
- Un **CLI** = piloter un outil par lignes de commande tapées, sans boutons.
- Un **appel API GET** peut se faire dans un navigateur (testé sur api.github.com).

## Lire du JSON

| Type | Ressemble à | Exemple |
|---|---|---|
| Texte (string) | guillemets | "name": "Linus Torvalds" |
| Nombre | sans guillemets | "followers": 334187 |
| Booléen | true / false | "site_admin": false |
| Vide | null | "email": null |

- Fiche unique = accolades { } ; liste = crochets [ ].
- Les champs `*_url` pointent vers d'autres fiches : on navigue d'appel en appel.
- Lien avec mon vécu AODocs : métadonnées typées, conditions obligatoires, workflows conditionnels (personne physique/morale).

## Codes d'erreur rencontrés en vrai

- **Timeout / ERR_CONNECTION_TIMED_OUT** : serveur injoignable (Jikan en panne ce jour-là).
- **403** : bien identifié, mais le badge ne couvre pas cette action (connecteur en lecture seule).
- **401** : pas identifié. **404** : ressource inexistante ou cachée. **5xx** : problème serveur.
- Principe du **moindre privilège** : chaque badge/clé n'a que les permissions nécessaires.

## Prochains chapitres

- Clés API et projets GCP côté Gemini.
- Mini-projet animes : re-tester l'API Jikan (https://api.jikan.moe/v4/top/anime).
