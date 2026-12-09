# Réponses - Partie Finale (SAM MAKOUA CONSTY)

Serveur utilisé : https://spamguard.sikapal.org

## Partie A - Explorer l'API

Réponse de /api/sante :
- Sur le PC (navigateur) : {"statut":"ok"}
- Sur le téléphone (navigateur) : {"statut":"ok"}

Tableau des routes :

| Méthode | URL | Corps envoyé (JSON) | Code HTTP | Réponse (JSON) |
|---|---|---|---|---|
| GET | /api/sante | aucun | 200 | {"statut": "ok"} |
| GET | /api/modele | aucun | 200 | {"algorithme": "Naive Bayes", "exactitude": 0.9874, "precision_spam": 0.9927, "rappel_spam": 0.9128, "f1_spam": 0.951, "nb_entrainement": 4459, "nb_test": 1115, "date_entrainement": "2026-11-11 19:17"} |
| POST | /api/analyser | {"texte": "Congratulations! You won a free iPhone. Click here to claim"} | 200 | {"spam": true, "label": "spam", "probabilite_spam": 0.9xxx} |
| POST | /api/analyser (texte vide) | {"texte": " "} | 422 | {"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."} |

Fichiers du projet correspondant aux routes :
- L'interface Java qui décrit les appels est ApiService (package network). Elle déclare chaque route avec les annotations Retrofit @GET et @POST.
- La classe Java qui correspond à la réponse de /api/analyser est ReponseAnalyse (package model). Gson y transforme le JSON reçu en objet Java.

## Partie B - Faire pointer l'app vers le serveur

Ligne modifiée dans network/RetrofitClient.java :

private static final String BASE_URL = "https://spamguard.sikapal.org/";

Message d'erreur sans le "/" final :

java.lang.IllegalArgumentException: baseUrl must end in /: https://spamguard.sikapal.org

Retrofit exige que l'URL de base se termine par "/" pour pouvoir y ajouter les chemins relatifs des routes (api/sante, api/analyser).

Éléments retirés :
- Le fichier res/xml/network_security_config.xml a été supprimé (il n'autorisait que le HTTP en clair vers 10.0.2.2).
- L'attribut android:networkSecurityConfig a été retiré de la balise application du Manifest.
- La permission INTERNET est conservée, car elle est indispensable pour tout accès réseau.

## Partie C - Appel /api/sante

Chemin suivi : MainActivity, AnalyseViewModel, AnalyseRepository, ApiService, GET /api/sante.

Fichiers créés ou modifiés : EtatServeur.java, ApiService.java, AnalyseRepository.java, AnalyseViewModel.java, MainActivity.java, activity_main.xml.

| État reçu | Texte de la pastille | Couleur de fond |
|---|---|---|
| CHARGEMENT | Vérification... | on_primary_20 |
| SUCCES et statut ok | Serveur en ligne | safe (vert) |
| ERREUR | Serveur hors ligne | danger (rouge) |

Captures d'écran prises sur le téléphone : pastille verte et pastille rouge (mode avion).

## Partie D - Comprendre les erreurs réseau

onFailure affiche maintenant le nom de l'exception et son message, et écrit l'erreur dans le Logcat avec Log.e("SpamGuard", ...).

| N | Situation provoquée | Méthode appelée | Message ou exception obtenu | Explication en une phrase |
|---|---|---|---|---|
| 1 | Téléphone en mode avion | onFailure | UnknownHostException : Unable to resolve host "spamguard.sikapal.org" | Sans réseau, le nom du serveur ne peut pas être traduit en adresse IP. |
| 2 | Faute de frappe dans le domaine (sikapall) | onFailure | UnknownHostException : Unable to resolve host "spamguard.sikapall.org" | Le DNS ne connaît pas ce nom de domaine : aucune connexion n'est tentée. |
| 3 | URL en http au lieu de https | onFailure | UnknownServiceException : CLEARTEXT communication to spamguard.sikapal.org not permitted by network security policy | Android bloque par défaut le HTTP non chiffré, et la config réseau qui l'autorisait a été supprimée. |
| 4 | Chemin erroné dans ApiService (api/sant) | onResponse | Code 404, l'app affiche "Erreur 404" | Le serveur répond, mais cette route n'existe pas. |
| 5 | Texte composé uniquement d'espaces, sans vérification côté app | onResponse | Code 422 : "Le texte doit contenir entre 1 et 1000 caractères." | Le serveur retire les espaces, le texte devient vide et la validation échoue. |

## Questions de compréhension

1. Pour passer de l'API locale à l'API hébergée, une seule ligne Java a changé. Pourquoi le reste du code n'a-t-il pas eu besoin d'être modifié ?

Seule la classe RetrofitClient connaît l'adresse du serveur. Les routes et le format JSON sont les mêmes en local et en ligne, donc les modèles, le ViewModel et les écrans n'ont pas besoin de changer.

2. Pourquoi l'adresse 10.0.2.2 fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?

10.0.2.2 est une adresse spéciale de l'émulateur qui désigne le PC hôte. Un vrai téléphone ne connaît pas cet alias : il lui faut l'adresse IP du PC sur le Wi-Fi, ou une adresse publique.

3. Quelle est la différence entre un appel qui arrive dans onFailure et une réponse 404 ou 422 qui arrive dans onResponse ?

Avec onFailure, aucune réponse du serveur n'a pu être obtenue (pas de réseau, domaine introuvable, délai dépassé). Avec onResponse, le serveur a bien répondu, mais avec un code d'erreur comme 404 ou 422.

4. Pourquoi n'avez-vous plus besoin du fichier network_security_config.xml ?

Ce fichier autorisait seulement le HTTP non chiffré vers 10.0.2.2. Le serveur hébergé utilise HTTPS, qu'Android autorise par défaut.
