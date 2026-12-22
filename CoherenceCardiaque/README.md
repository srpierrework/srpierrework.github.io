# Cohérence cardiaque pour GitHub Pages

Application web statique de cohérence cardiaque :

- inspiration 5 secondes, expiration 5 secondes ;
- durée réglable, 5 minutes par défaut ;
- sinusoïde animée ;
- gong grave en bas de la courbe et gong aigu en haut ;
- musique d'ambiance générée dans le navigateur, sans fichier audio externe ;
- réglages du son, de la musique, de la vibration et du volume.

Aucun serveur ni base de données n'est nécessaire. Une connexion Internet permet de charger les polices Google Fonts ; sans connexion, le navigateur utilise ses polices de remplacement et l'application continue de fonctionner.

## Option 1 : sous-page du site principal

1. Décompresser l'archive.
2. Dans le dépôt `ton-identifiant.github.io`, déposer le dossier `coherence-cardiaque` à la racine du dépôt.
3. Le fichier doit donc se trouver à cet emplacement dans le dépôt : `coherence-cardiaque/index.html`.
4. Valider le dépôt des fichiers (commit).
5. L'application sera accessible à l'adresse `https://ton-identifiant.github.io/coherence-cardiaque/`, une fois GitHub Pages publié.

## Option 2 : dépôt séparé

1. Créer un dépôt public nommé par exemple `coherence-cardiaque`.
2. Déposer le contenu du dossier `coherence-cardiaque` à la racine de ce nouveau dépôt : `index.html` doit être à la racine.
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, la branche `main` et le dossier `/ (root)`, puis enregistrer.
4. L'application sera accessible à l'adresse `https://ton-identifiant.github.io/coherence-cardiaque/`, une fois la publication terminée.

Avec un compte GitHub gratuit, le dépôt et la page sont publics. Ne pas y déposer de données personnelles, de mot de passe ou de clé d'accès.
