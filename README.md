# LIFE ADMIN AI — MVP 0.1

## Démarrer
1. Décompressez `life_admin_ai_mvp.zip`.
2. Ouvrez `index.html` dans un navigateur moderne.
3. Ajoutez un document, une catégorie, une date et éventuellement une pièce jointe.
4. Le bouton EN/FR change la langue.

## Fonctionnalités
- Interface responsive iPad / mobile / ordinateur.
- Français et anglais.
- Ajout, recherche, filtrage et suppression de documents.
- Catégories : factures, garanties, identité, logement, santé, autre.
- Dates d'échéance et compteur des échéances dans les 30 jours.
- Pièces jointes conservées dans IndexedDB du navigateur.
- Métadonnées conservées dans localStorage.

## Limites importantes de cette première version
- Données locales à ce navigateur et à cet appareil : pas de compte, pas de synchronisation cloud.
- Ne stockez pas de documents hautement sensibles dans ce prototype.
- Les données du navigateur peuvent être effacées si vous videz les données du site ou changez de navigateur.
- Les rappels ne sont pas encore des notifications automatiques; les dates sont affichées dans le tableau de bord.
- Aucune extraction IA/OCR ni paiement n'est activé.
- Faites une sauvegarde indépendante des documents importants.

## Publication gratuite
La version peut être publiée comme site statique sur Cloudflare Pages. Pour un déploiement via Git :
1. Créez un dépôt GitHub et téléversez les trois fichiers.
2. Dans Cloudflare, ouvrez Workers & Pages > Create > Pages > Connect to Git.
3. Sélectionnez le dépôt. Framework preset : None. Build command : vide. Build output directory : `/`.
4. Déployez. Vous obtiendrez une URL publique HTTPS.

L'application reste locale même après publication. Un futur backend (authentification, base de données et stockage cloud) devra être ajouté avant de promettre une synchronisation multi-appareils ou une conservation cloud sécurisée.
