# Programmation

https://github.com/user-attachments/assets/a54edc5c-ee85-419e-8144-f4cb0547071f

https://github.com/user-attachments/assets/fb7f3965-366f-40ec-9a10-866ca9b9cc03

https://github.com/user-attachments/assets/f7479b18-895d-4c1b-8421-cd546ce38861

Méthodes utilisées : VScode / Firebase, 
________________________________________________________

### **Architecture du code :**

| Fichier | Rôle | Interagit avec |
|---|---|---|
| `index.html` | Structure de l'interface, définit les 4 écrans du jeu | charge `style.css`, `firebase-config.js`, `main.js` |
| `style.css` | Mise en forme visuelle (écrans, boutons, grilles) | appliqué à `index.html` et `board.html` |
| `firebase.js` | Initialise Firebase (Auth + Firestore) | consommé par `main.js` |
| `firebase-config.js` | Contient tes clés de configuration Firebase (non versionné, créé à la main) | lu par `firebase.js` via `window.firebaseConfig` |
| `game.js` | Logique pure du jeu : constantes, thèmes, règles, fonctions de calcul | importé par `main.js`, `ui.js`, `board.js` |
| `state.js` | État local du client, références DOM, helpers UI | importé par `main.js`, `ui.js`, `timers.js` |
| `main.js` | Chef d'orchestre : listeners Firestore, gestionnaires d'événements, transactions | importe `firebase.js`, `game.js`, `state.js`, `ui.js`, `timers.js` |
| `ui.js` | Rendu visuel des écrans selon l'état (lobby, jeu, vote…) | importe `state.js` et `game.js` |
| `table.html` / `board.js` | Fenêtre séparée ouverte par l'ode | lit le code via `sessionStorage`, écoute le salon via `onSnapshot` |
| `timers.js` | Timers visuels du jeu (tour 20 s, vote 60 s) | importé par `main.js`, utilisé avec `state.js` |

### Vue d'ensemble du déroulement d'une partie

Avant de plonger dans le code, voici le parcours complet d'une session, du point
de vue de l'utilisateur. Chaque étape correspond à du code détaillé plus bas.

1. **Création** — L'hôte clique sur « Créer une session ». Le code génère un code
   à 5 chiffres disponible, crée le document Firestore, puis ouvre la fenêtre
   d'affichage (`board.html`). L'hôte supervise la partie sans y jouer.
2. **Connexion** — Chaque visiteur est authentifié anonymement par Firebase : il
   reçoit un identifiant unique (`uid`) qui servira d'identité de joueur.
3. **Rejoindre** — Le joueur saisit le code de session, vérifie qu'elle existe
   et n'est pas pleine, puis choisit son nom et sa couleur.
4. **Salon** — Les joueurs cochent « Je suis prêt ». Quand les 4 joueurs minimum
   sont prêts, la partie démarre automatiquement : un mot secret est tiré, un
   imposteur est désigné, l'ordre des tours est mélangé.
5. **Phase 1 : Écriture** — Les joueurs écrivent un indice **à tour de rôle**
   (20 secondes chacun), dans un ordre aléatoire. Personne ne connaît le mot sauf
   l'imposteur.
6. **Phase 2 : Délibération** — Les mots s'affichent, les joueurs discutent pour
   identifier qui semblait ne pas connaître le mot.
7. **Phase 3 : Vote** — Chacun vote pour exclure un suspect (60 secondes).
8. **Résultat** — Si l'imposteur est exclu : victoire des enquêteurs. Si un
   innocent est exclu alors qu'il ne reste que 2 joueurs actifs : victoire de
   l'imposteur. Sinon, une nouvelle manche recommence avec un nouveau mot.

---

### Principes techniques fondamentaux

Deux mécanismes Firestore portent toute l'application :

| Mécanisme | Rôle |
|---|---|
| `onSnapshot` | Écoute en temps réel du document du salon : à chaque modification, tous les clients re-render automatiquement |
| `runTransaction` | Modifications atomiques : si deux joueurs écrivent en même temps, Firestore rejoue l'opération avec les données à jour |

Aucun code applicatif n'est déployé côté serveur. L'application repose entièrement sur du code client (JavaScript exécuté dans le navigateur) qui communique directement avec deux services de Firebase : Authentication (identités) et Firestore (base de données temps réel). Le seul contrôle exécuté côté serveur hors de notre développement est celui des security rules Firestore, qui encadrent les accès à la base. (Aucun PHP, Python ou Node.js) :

```
salons/{12345} = {
  hostId: "uid de l'hôte",
  themeId: "espace",
  players: [ { id, name, color, ready, eliminated } ],
  game: {
    status, phase, round,
    secretWord,        // le mot à deviner
    impostorId,        // l'uid de l'imposteur
    turnOrder: [...],  // ordre mélangé des tours d'écriture
    currentTurnIndex,
    turnDeadline,      // timestamp de fin du tour (20 s)
    voteDeadline,      // timestamp de fin du vote (60 s)
    words: {},         // uid → mot écrit
    votes: {},         // uid → uid du joueur voté
    lastResult: null
  },
  createdAt, updatedAt
}
```

---

### `firebase.js` — Initialisation et authentification

Ce module est le point d'entrée technique : il configure Firebase et exporte
les fonctions utilisées par le reste de l'application.

```js
const app = initializeApp(window.firebaseConfig); // clés venant de firebase-config.js
export const auth = getAuth(app);
export const db = getFirestore(app);

export function getSalonRef(code) {
  return doc(db, "salons", code); // référence vers salons/{code}
}
```

L'authentification anonyme attribue une identité stable à chaque joueur, sans
inscription ni mot de passe :

```js
export function initAnonymousSession(onUserReady, onAuthError) {
  onAuthStateChanged(auth, async (user) => {
    if (user) {
      onUserReady(user.uid); // déjà connecté : on transmet l'uid
    } else {
      await signInAnonymously(auth); // sinon : connexion silencieuse
    }
  });
}
```

<!-- TODO : ajoute ici la gestion d'erreur telle que tu l'as écrite -->

---

### `game.js` — Logique pure du jeu

Ce module ne touche **jamais** à Firestore ni au DOM : ce sont des fonctions
pures, facilement testables. C'est un choix de conception volontaire pour
séparer les règles du jeu de leur exécution.

#### Structure des données : thèmes et mots

```js
export const THEMES = {
  espace: {
    id: "espace",
    label: "Espace",
    words: ["Télescope", "Éclipse", /* ... 10 mots par thème */ ]
  },
  // ... 5 thèmes au total
};
```

#### Tirage du mot secret

```js
export function pickSecretWord(themeId, previousWord = null) {
  const pool = THEMES[normalizeThemeId(themeId)].words;
  // On exclut le mot précédent pour éviter de retomber dessus
  const candidates = previousWord
    ? pool.filter((w) => w !== previousWord)
    : pool;
  return candidates[Math.floor(Math.random() * candidates.length)];
}
```

#### Création de l'état initial

C'est la fonction qui « lance » la partie : elle tire le mot, désigne
l'imposteur et mélange l'ordre des tours (algorithme de Fisher-Yates).

```js
export function createInitialGameState(players, themeId, nowMs) {
  return {
    status: "playing",
    phase: "write",
    secretWord: pickSecretWord(themeId, null),
    impostorId: players[Math.floor(Math.random() * players.length)].id,
    turnOrder: buildTurnOrder(players), // ordre mélangé des uids actifs
    currentTurnIndex: 0,
    turnDeadline: nowMs + TURN_SECONDS * 1000, // 20 s
    words: {}, votes: {}, lastResult: null
    // ...
  };
}

export function buildTurnOrder(players) {
  const activeIds = players.filter((p) => !p.eliminated).map((p) => p.id);
  // Mélange de Fisher-Yates : on parcourt le tableau à l'envers
  for (let i = activeIds.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [activeIds[i], activeIds[j]] = [activeIds[j], activeIds[i]];
  }
  return activeIds;
}
```

#### Résolution des votes

`resolveVotes()` comptabilise les votes et décide de l'issue. Trois issues
possibles :

```js
// 1. Égalité → personne n'est éliminé
if (topCandidates.length !== 1) {
  return { nextPhase: "result", resultData: { message: "Égalité…" } };
}

// 2. L'imposteur est trouvé → fin de partie, victoire des enquêteurs
if (wasImpostor) {
  return { nextPhase: "finished", resultData: { winner: "detectives", ... } };
}

// 3. Un innocent est éliminé, il ne reste que 2 joueurs → victoire de l'imposteur
if (remainingActive.length <= 2) {
  return { nextPhase: "finished", resultData: { winner: "impostor", ... } };
}

// 4. Sinon → nouvelle manche
return { nextPhase: "result", resultData: { message: "...ce n'était pas l'imposteur !" } };
```

#### Validation des données entrantes

Comme n'importe quel client peut écrire dans Firestore, la liste des joueurs est
systématiquement « nettoyée » avant utilisation :

```js
export function sanitizePlayersList(rawPlayers) {
  return rawPlayers
    .filter((p) =>
      p &&
      typeof p.id === "string" &&
      typeof p.name === "string" &&
      ALLOWED_HEX_SET.has(p.color))  // couleur uniquement depuis la palette
    .slice(0, MAX_PLAYERS)
    .map((p) => ({
      id: p.id,
      name: p.name.trim().slice(0, 20) || "Joueur",
      color: p.color,
      ready: Boolean(p.ready),
      eliminated: Boolean(p.eliminated),
    }));
}
```

---

### `state.js` — État local et références DOM

Ce module centralise :

- **`state`** : l'état local du client (code de session, `playerId`, liste des
  joueurs, état du jeu, fonction de désabonnement du listener…) ;
- **`dom`** : toutes les références aux éléments HTML, récupérées une seule fois
  au chargement plutôt qu'à chaque rendu ;
- des helpers d'interface :

```js
export function showScreen(name) {
  // Masque les 4 écrans, puis affiche celui demandé
  Object.values(screens).forEach((s) => s.classList.remove("active"));
  screens[name]?.classList.add("active");
}
```

Le code de session est aussi mémorisé dans `sessionStorage` pour être transmis à
la fenêtre d'affichage (`board.html`) ouverte par l'hôte.

---

### `main.js` — Chef d'orchestre

C'est le plus gros module : il relie les événements utilisateur, Firestore et le
rendu. Toutes les actions destructrices passent par un helper commun :

#### Le helper de transaction

```js
async function updateSalonTransaction(callback) {
  const salonRef = getSalonRef(state.sessionCode);
  return runTransaction(db, async (transaction) => {
    const snap = await transaction.get(salonRef); // lecture fraîche
    if (!snap.exists()) return null;              // salon supprimé entre-temps
    return callback(transaction, salonRef, snap.data());
  });
}
```

Chaque action (voter, écrire un mot, rejoindre…) fournit un `callback` qui
lit l'état le plus récent, **vérifie les règles du jeu**, puis écrit. Exemple
avec le vote :

```js
await updateSalonTransaction((transaction, salonRef, data) => {
  const game = data.game;
  if (!game || game.phase !== "vote") return;        // on ne vote qu'en phase vote
  if (Date.now() > game.voteDeadline + 250) {        // deadline dépassée (tolérance réseau 250 ms)
    throw new Error("VOTE_TIME_EXPIRED");
  }

  const me = sanitizePlayersList(data.players).find((p) => p.id === state.playerId);
  if (!me || me.eliminated) return;                  // un éliminé ne vote pas

  // Enregistre le vote : { uidDuVotant: uidDeLaCible }
  const updatedVotes = { ...(game.votes || {}), [state.playerId]: targetId };

  // Tous les joueurs actifs ont voté ? Alors on résout immédiatement
  const allVoted = activePlayers.every((p) => Boolean(updatedVotes[p.id]));
  if (allVoted) {
    const outcome = resolveVotes(players, { ...game, votes: updatedVotes });
    transaction.update(salonRef, {
      players: outcome.updatedPlayers,
      game: { ...game, phase: outcome.nextPhase, lastResult: outcome.resultData },
    });
  } else {
    transaction.update(salonRef, { game: { ...game, votes: updatedVotes } });
  }
});
```

Le fait de **résoudre les votes dans la transaction du dernier votant** évite
d'avoir besoin d'un serveur qui surveille : c'est le client qui votait en
dernier qui clôt la phase, et Firestore garantit l'atomicité.

#### Le listener temps réel

Chaque client s'abonne au document du salon. À chaque modification, la fonction
de rappel rejoue la logique d'affichage :

```js
state.unsubscribeSalon = onSnapshot(getSalonRef(code), (snap) => {
  if (!snap.exists()) {
    // Le document a disparu → l'hôte a supprimé la session
    resetLocalSessionState("La session a été supprimée par l'hôte.");
    return;
  }

  const data = snap.data();
  state.players = sanitizePlayersList(data.players);
  state.game = data.game || null;

  // Détection d'expulsion : je ne suis plus dans la liste
  const meInRoom = state.players.some((p) => p.id === state.playerId);
  if (hadJoinedRoom && !amHost && !meInRoom) {
    resetLocalSessionState("Tu as été expulsé de la session par l'hôte.");
    return;
  }

  // Partie en cours → écran de jeu, sinon → salon
  if (state.game?.status === "playing") {
    showScreen("game");
    renderGame(castVote);
  } else if (screens.lobby.classList.contains("active")) {
    renderLobby(selectSessionTheme);
  }
});
```

#### Démarrage automatique de la partie

Aucun bouton « lancer la partie » n'existe : c'est le clic sur « Je suis prêt »
qui déclenche le démarrage, directement dans la transaction :

```js
dom.toggleReadyBtn.addEventListener("click", async () => {
  await updateSalonTransaction((transaction, salonRef, data) => {
    const updatedPlayers = sanitizePlayersList(data.players).map((p) =>
      p.id === state.playerId ? { ...p, ready: !p.ready } : p,
    );

    // 4 joueurs minimum, tous prêts → la partie démarre
    const nextGame = areAllPlayersReady(updatedPlayers)
      ? createInitialGameState(updatedPlayers, themeId, Date.now())
      : null;

    transaction.update(salonRef, { players: updatedPlayers, game: nextGame });
  });
});
```

#### Gestion des tours d'écriture

Pendant la phase d'écriture, un seul joueur peut écrire à la fois. La
transaction vérifie que le poste correspond bien :

```js
const order = game.turnOrder;
const currentIdx = game.currentTurnIndex;
if (order[currentIdx] !== state.playerId) throw new Error("NOT_YOUR_TURN");
if (Date.now() > game.turnDeadline + 250) throw new Error("TIME_EXPIRED");

// Mot enregistré → on passe au joueur suivant
transaction.update(salonRef, {
  game: advanceWriteTurn({ ...game, words: { ...game.words, [state.playerId]: word } }),
});
```

`advanceWriteTurn()` incrémente `currentTurnIndex` ; arrivé au dernier joueur,
il bascule la phase vers `discuss`.

---

### `ui.js` et `timers.js` — Rendu et chronomètres

<!-- TODO : à compléter avec ton code exact.
   ui.js : décris renderCounter, renderColorPicker, renderThemeSelector,
           renderLobby, renderGame — que dessinent-elles et à partir de quelles
           données de state ?
   timers.js : décris stopTurnTimer / stopVoteTimer et comment le compte à
           rebours affiché est synchronisé avec turnDeadline / voteDeadline. -->

---

### Schéma de flux de données

```
Utilisateur → événements DOM (main.js)
                 ↓
         runTransaction (main.js) ──→ Firestore : salons/{code}
                                           ↓
                                    onSnapshot (main.js)
                                           ↓
                          state (state.js) ──→ ui.js ──→ DOM
```

Toutes les modifications passent par Firestore : il n'existe qu'**une seule
source de vérité** (le document du salon), ce qui évite les désynchronisations
entre les clients.

