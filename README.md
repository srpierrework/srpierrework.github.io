# Premier site GitHub Pages de Stephane

Site statique simple et responsive, en HTML, CSS et JavaScript.
Aucun outil de génération n'est nécessaire : la page est un document
HTML complet (`index.html`), sans dépendance à Jekyll.

## Fichiers

- `index.html` : page d'accueil complète (titre, langue, affichage mobile).
- `assets/style.css` : présentation, y compris le mode sombre automatique.
- `assets/script.js` : petit script qui affiche automatiquement l'année dans le pied de page.

## Aperçu local

Décompresse l'archive et ouvre `index.html` dans ton navigateur :
l'aperçu est fidèle, sans rien installer.

## Publication sur GitHub Pages

1. Crée un nouveau dépôt **public** nommé exactement `TON-IDENTIFIANT.github.io`, en remplaçant `TON-IDENTIFIANT` par ton identifiant GitHub en minuscules.
2. Dépose le contenu de cette archive à la racine du dépôt. Le fichier `index.html` et le dossier `assets` doivent se trouver à la racine, pas dans un sous-dossier supplémentaire.
3. Ouvre **Settings > Pages** dans le dépôt.
4. Dans **Source**, choisis **Deploy from a branch**.
5. Choisis la branche `main` et le dossier `/ (root)`, puis enregistre.
6. Après quelques minutes (jusqu'à 10), le site sera disponible à l'adresse `https://TON-IDENTIFIANT.github.io/`.

## Personnalisation

Modifie les textes et les liens dans `index.html`. Évite de publier une adresse personnelle, un mot de passe, une clé API ou toute autre donnée sensible : le dépôt et le site sont publics avec GitHub Free.
