# BETA PRIME — Application Android 100 % Native (Kotlin + Jetpack Compose)

Application Android native (sans WebView) intégrant :
- Le jeu de données complet (`app/src/main/assets/realdata.txt`, 166 879 matchs)
- Le moteur statistique & pronostics Dixon-Coles + Elo + Forme récente + Splits domicile/extérieur + H2H (`PredictionEngine.kt`)
- Le dépôt hors ligne alimenté par les 166 000 résultats embarqués et la synchronisation ESPN native (`MatchRepository.kt`, sans blocage CORS)
- La synchronisation périodique Android toutes les 6 heures via WorkManager, avec une contrainte réseau
- Les fiches match avec forme séparée domicile/extérieur, dix derniers résultats par équipe et confrontations directes triées du plus récent au plus ancien
- Les combinés priorisant plus de 0,5 but, 1X, X2, 1, 2 et 12 selon les probabilités calculées
- L'assistant Qwen IA (`QwenClient.kt`)
- L'interface Jetpack Compose Material 3 (`BetaPrimeApp.kt`)

## Compiler l'APK sur GitHub Actions
1. Envoie tout le contenu de ce dossier sur un dépôt GitHub (y compris `.github/workflows/build-apk.yml`).
2. Ouvre l'onglet **Actions** sur GitHub et télécharge l'artefact **BETA-PRIME-Native-APK** (`app-debug.apk`).

Les matchs historiques restent consultables hors connexion. La synchronisation ESPN nécessite Internet. L'IA accepte une URL d'API compatible OpenAI, une clé et un nom de modèle configurés dans l'app. Le stockage Supabase et l'authentification par compte restent à configurer dans une étape dédiée; cette version ne prétend pas envoyer tes données vers un projet Supabase sans URL et clés fournies.

Le ZIP contient le code source Android, pas un APK installable. GitHub Actions doit compiler le projet et fournir `app-debug.apk`.
