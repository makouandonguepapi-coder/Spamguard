
|------------|--------------|
|SAM MAKOUA CONSTY| RC|


# SpamGuard

Application de détection de SMS frauduleux (Machine Learning + FastAPI + Android MVVM).

## Dataset

- **Source :** Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository (Licence CC BY 4.0).
- **Volume :** 5 574 SMS en anglais (~87 % `ham`, ~13 % `spam`).

## Résultats d'entraînement (classe `spam`)

| Modèle | Précision | Rappel | F1-score |
| :--- | :---: | :---: | :---: |
| Naive Bayes | 0.993 | 0.913 | 0.951 |
| Régression logistique | 0.939 | 0.933 | 0.936 |

**Modèle retenu :** Naive Bayes (`exactitude` : 0.9874, `f1_spam` : 0.951).

## Questions de cours (Étape 1)

1. **Exactitude d'un modèle qui répond toujours `ham` :**  
   Comme environ **86,6 %** des messages du dataset sont des `ham`, un modèle qui prédit systématiquement `ham` obtiendrait ~86,6 % d'exactitude sans détecter le moindre spam. L'exactitude seule est donc trompeuse sur un dataset déséquilibré.

2. **Faux positif vs Faux négatif dans un filtre anti-arnaque :**  
   - Un **faux négatif (FN)** laisse passer une arnaque vers l'utilisateur (risque financier ou vol de données) : pour réduire les FN, on surveille le **rappel (recall)** sur la classe `spam`.  
   - Un **faux positif (FP)** bloque un message légitime important (ex. code bancaire, urgence) : pour limiter les FP, on surveille la **précision**.  
   En pratique, on choisit un compromis adapté (souvent en surveillant le **rappel** si la priorité est de ne laisser passer aucune arnaque, ou le **F1-score** pour équilibrer les deux).