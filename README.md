# Spy – jeu de l'intrus

Jeu d'ambiance et de déduction sociale à jouer sur un seul téléphone qu'on se passe de main en main.
Tout le monde reçoit le même mot secret… sauf l'intrus, qui doit bluffer pour ne pas se faire démasquer.

## Contenu

- 2 modes : **Undercover** (l'intrus a un mot proche sans le savoir) et **Espion** (l'intrus ne connaît que le thème)
- **Mr White** en option (aucun mot, peut gagner en devinant celui des civils)
- **24 thèmes, 501 paires de mots**, tous débloqués, et vos propres mots en plus
- Mise en place étape par étape, chrono de débat, vote, scores cumulés
- Fonctionne hors connexion une fois installé

## Installer sur le téléphone

1. Sur GitHub : **Settings → Pages → Source : Deploy from a branch → `main` / `(root)`** → Save.
2. Après une minute, le jeu est en ligne sur `https://atolane.github.io/spy/`.
3. Ouvrir cette adresse sur le téléphone :
   - **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**.
   - **Android (Chrome)** : menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).

L'icône Spy apparaît alors comme une vraie application, en plein écran.

## Fichiers

- `index.html` : tout le jeu (interface, règles, mots)
- `manifest.webmanifest`, `sw.js`, `icons/` : installation sur téléphone et mode hors ligne
