# Programmation

Méthodes utilisées : VScode / Firebase, 
________________________________________________________

**Architecture du code :**

| Fichier | Rôle | Interagit avec |
|---|---|---|
| `index.html` | Structure de l'interface, définit les 4 écrans du jeu | charge `style.css`, `firebase-config.js`, `main.js` |
| `style.css` | Mise en forme visuelle (écrans, boutons, grilles) | appliqué à `index.html` et `board.html` |
| `firebase.js` | Initialise Firebase (Auth + Firestore), fournit `getSalonRef()`, `initAnonymousSession()` | consommé par `main.js` |
| `firebase-config.js` | Contient tes clés de configuration Firebase (non versionné, créé à la main) | lu par `firebase.js` via `window.firebaseConfig` |
| `game.js` | Logique pure du jeu : constantes, thèmes, règles, fonctions de calcul | importé par `main.js`, `ui.js`, `board.js` |
| `state.js` | État local du client, références DOM, helpers UI (`showScreen`, `showError`…) | importé par `main.js`, `ui.js`, `timers.js` |
| `main.js` | Chef d'orchestre : listeners Firestore, gestionnaires d'événements, transactions | importe `firebase.js`, `game.js`, `state.js`, `ui.js`, `timers.js` |
| `ui.js` | Rendu visuel des écrans selon l'état (lobby, jeu, vote…) | importe `state.js` et `game.js` |
| `table.html` / `board.js` | Fenêtre séparée ouverte par l'ode | lit le code via `sessionStorage`, écoute le salon via `onSnapshot` |
| `timers.js` | Timers visuels du jeu (tour 20 s, vote 60 s) | importé par `main.js`, utilisé avec `state.js` |

<iframe width="560" height="315"
  src="https://www.youtube.com/embed/ABWCq8j8qys?si=prydXi1QfvX2tqLw"
  title="YouTube video"
  frameborder="0"
  allowfullscreen>
</iframe>

