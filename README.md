# Application Révision — générer un APK avec GitHub

## Construire l'APK sans installer Android Studio

1. Décompressez ce dossier.
2. Sur GitHub, créez un dépôt nommé `revision-apk`.
3. Importez tous les fichiers et dossiers de ce projet dans le dépôt (notamment `www/`, `package.json`, `capacitor.config.json` et `.github/workflows/build.yml`).
4. Dans GitHub, ouvrez l'onglet **Actions**.
5. Autorisez les workflows si GitHub le demande, puis lancez **Construire l'APK Android** avec **Run workflow**. Un push sur la branche `main` le lance aussi.
6. Attendez que le workflow soit terminé avec une coche verte.
7. Ouvrez l'exécution terminée, descendez à **Artifacts**, puis téléchargez `revision-apk`.
8. Décompressez l'archive téléchargée : elle contient `app-debug.apk`. Transférez ce fichier sur votre téléphone Android et ouvrez-le pour l'installer. Android peut demander d'autoriser l'installation depuis cette source.

## Notes
- Cet APK est une version **debug**, adaptée aux tests et à l'installation manuelle. Pour publier sur Google Play, il faut créer une version signée de production.
- Le site utilise encore le stockage local du navigateur/appareil : les points et les données locales ne sont pas automatiquement synchronisés entre plusieurs utilisateurs.
- Si le dépôt est public, le code source du site sera visible publiquement. Choisissez un dépôt privé si vous ne voulez pas publier le code.
