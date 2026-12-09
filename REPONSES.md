# Réponses - Partie Finale (SAM MAKOUA CONSTY)

Serveur utilisé : `https://spamguard.sikapal.org`

Application testée : `com.supptic.spamguard` (activité `MainActivity`), lancée sur un téléphone Android, tests de l'API réalisés le 09/12/2026.

---

## Partie A - Explorer l'API

### A.1 Réponse de `/api/sante`

- Ouverte dans le navigateur du PC : `{"statut":"ok"}`
- Ouverte dans le navigateur du téléphone : `{"statut":"ok"}`

Le même résultat des deux côtés montre que le serveur est joignable depuis n'importe quel appareil connecté à Internet.

### A.2 Ce que l'on voit dans l'interface `/docs` (Swagger UI)

La page `/docs` est une documentation générée automatiquement à partir du fichier `/openapi.json`. On y voit :

- **En-tête** : le titre « SpamGuard API » avec sa version `1.0`, le badge `OAS 3.1` (norme OpenAPI utilisée), le lien vers `/openapi.json` et la description « Détection de SMS frauduleux (TP Sup'Ptic) ».
- **Trois routes**, regroupées sous l'étiquette `default` :
  - `GET /api/sante` (« Sante ») : aucun paramètre, réponse 200 de type JSON.
  - `GET /api/modele` (« Infos Modele ») : aucun paramètre, réponse 200 de type JSON.
  - `POST /api/analyser` (« Analyser ») : aucun paramètre dans l'URL, mais un corps de requête JSON de la forme `{"texte": "string"}`.
- **Pour chaque route** : le bouton **Try it out**, qui permet d'envoyer une vraie requête depuis le navigateur, puis le bouton **Execute**. Le résultat affiche alors la commande `curl` équivalente, l'URL appelée, le code de réponse, le corps et les en-têtes.
- **Réponses documentées pour `/api/analyser`** :
  - 200 : `{"spam": true, "label": "string", "probabilite_spam": 0}`
  - 422 « Validation Error » : un objet avec une liste `detail` (champs `loc`, `msg`, `type`, `input`, `ctx`).
- **Section Schemas** en bas de page, avec quatre modèles : `RequeteAnalyse`, `ReponseAnalyse`, `HTTPValidationError` et `ValidationError`.

Cette page sert donc à la fois de mode d'emploi de l'API et d'outil de test, sans avoir besoin de l'application Android.

### A.3 Tableau des routes

| Méthode | URL | Corps envoyé (JSON) | Code HTTP | Réponse (JSON) |
|---|---|---|---|---|
| GET | `/api/sante` | aucun | 200 | `{"statut": "ok"}` |
| GET | `/api/modele` | aucun | 200 | `{"algorithme": "Naive Bayes", "exactitude": 0.9874, "precision_spam": 0.9927, "rappel_spam": 0.9128, "f1_spam": 0.951, "nb_entrainement": [À VÉRIFIER], "nb_test": [À VÉRIFIER], "date_entrainement": "2026-11-11 19:17"}` |
| POST | `/api/analyser` | `{"texte": "Congratulations! You won a free iPhone. Click here..."}` | 200 | `{"spam": true, "label": "spam", "probabilite_spam": [VOTRE VALEUR]}` |
| POST | `/api/analyser` (texte vide) | `{"texte": " "}` | 422 | `{"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."}` |

Détails relevés pendant le test du texte vide dans `/docs` (Try it out, puis Execute) :

- Requête équivalente en curl : `curl -X 'POST' 'https://spamguard.sikapal.org/api/analyser' -H 'Content-Type: application/json' -d '{ "texte": " "}'`
- Réponse reçue : code 422, corps de 78 octets, au format `application/json`.
- En-têtes notables : `server: uvicorn` et `via: 1.1 Caddy`. L'API tourne donc sous uvicorn, derrière un proxy Caddy qui gère le HTTPS.
- Le schéma de `/docs` annonce pour l'erreur 422 un format avec `detail`, mais la réponse réelle contient `status` et `message` : le serveur renvoie donc son propre message d'erreur, plus lisible.

> Les valeurs entre crochets sont à recopier depuis `/docs` (Try it out, puis Execute).

### A.4 Fichiers du projet liés aux routes

- Les appels HTTP sont décrits dans l'interface Java **`ApiService`** (package `network`). Chaque route y est déclarée avec les annotations Retrofit (`@GET`, `@POST`).
- La réponse de `/api/analyser` correspond à la classe **`ReponseAnalyse`** (package `model`). Gson s'en sert pour transformer le JSON reçu en objet Java. Ses champs suivent ceux du schéma `ReponseAnalyse` de `/docs` : `spam`, `label` et `probabilite_spam`. Dans l'autre sens, le corps envoyé `{"texte": "..."}` correspond au schéma `RequeteAnalyse`.

---

## Partie B - Faire pointer l'application vers le serveur

### B.1 Ligne modifiée

Dans le fichier `network/RetrofitClient.java` :

```java
private static final String BASE_URL = "https://spamguard.sikapal.org/";
```

### B.1 Erreur obtenue sans le `/` final

Avec `BASE_URL = "https://spamguard.sikapal.org"` (sans `/` à la fin), l'application plante au démarrage avec :

```
java.lang.IllegalArgumentException: baseUrl must end in /: https://spamguard.sikapal.org
```

Retrofit exige une URL de base terminée par `/` pour y ajouter les chemins relatifs des routes (`api/sante`, `api/analyser`).

### B.2 Éléments retirés

- Le fichier `res/xml/network_security_config.xml` est supprimé : il n'autorisait que le HTTP en clair vers `10.0.2.2`.
- L'attribut `android:networkSecurityConfig` est retiré de la balise `<application>` du Manifest.
- La permission `INTERNET` est gardée, car sans elle l'application n'a aucun accès réseau.

### B.3 Vérification au lancement

Le Logcat du démarrage de `com.supptic.spamguard` ne contient aucun crash : `MainActivity` s'ouvre normalement (`onCreate` en environ 700 ms) et la bibliothèque OkHttp, utilisée par Retrofit, est bien chargée. Cela confirme que l'URL de base est acceptée par Retrofit.

---

## Partie D - Comprendre les erreurs réseau

Dans `onFailure`, l'application affiche maintenant le nom de l'exception et son message, et les écrit dans le Logcat avec `Log.e("SpamGuard", ...)`.

### Tableau des 5 situations

| # | Situation provoquée | Méthode appelée | Message / exception observé | Explication en une phrase |
|---|---|---|---|---|
| 1 | Téléphone en mode avion | onFailure | [À REMPLIR : message affiché + exception du Logcat] | Sans réseau, le nom du serveur ne peut pas être converti en adresse IP. |
| 2 | Faute de frappe dans le domaine (`sikapall`) | onFailure | [À REMPLIR] | Le DNS ne connaît pas ce domaine, donc aucune connexion n'est tentée. |
| 3 | URL en `http://` au lieu de `https://` | [À REMPLIR] | [À REMPLIR] | Android bloque le HTTP non chiffré par défaut, et la configuration qui l'autorisait a été supprimée. |
| 4 | Chemin erroné dans ApiService (`api/sant`) | onResponse | [À REMPLIR : code observé, 404 attendu] | Le serveur répond, mais cette route n'existe pas. |
| 5 | Texte fait uniquement d'espaces, sans contrôle côté application | onResponse | 422 : « Le texte doit contenir entre 1 et 1000 caractères. » (identique au test fait dans `/docs`) | Le serveur retire les espaces, le texte devient vide et la validation échoue. |

> Remplacez chaque `[À REMPLIR]` par ce que vous avez réellement vu à l'écran et dans le Logcat (filtre `SpamGuard`). Si votre résultat diffère, corrigez la colonne « Méthode » ou l'explication.
