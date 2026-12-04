# Naonedoku — Documentation technique du dépôt

**Naonedoku** est une application web de type *Metrodoku* appliquée au réseau de transports en commun nantais (**Naolib / TAN** : Tramway, Busway et Chronobus).  
Le joueur doit remplir une grille **3 × 3** en trouvant, pour chaque case, une station qui satisfait simultanément le critère de sa ligne et celui de sa colonne, **sans jamais réutiliser deux fois la même station** et avec un maximum de **3 erreurs**.

---

## Stack technique

- **Interface** : React 19 + TypeScript (`strict`)
- **Build & Dev Server** : Vite 8 (`vite.config.ts`, port `3000`)
- **Styles** : Tailwind CSS v4 (`@tailwindcss/vite`, importé via `src/index.css`)
- **Icônes & effets** : `lucide-react`, `canvas-confetti`
- **Persistance** : `localStorage` côté navigateur (aucun backend requis en fonctionnement courant)

---

## Structure et contenu des dossiers

```text
.
├── index.html                  # Point d'entrée HTML, polices Google Fonts et métadonnées SEO
├── metadata.json               # Métadonnées descriptives de l'application
├── package.json                # Dépendances et scripts npm (dev, build, lint, preview)
├── tsconfig.json               # Configuration du compilateur TypeScript
├── vite.config.ts              # Configuration Vite (plugins React et Tailwind CSS)
├── .env.example                # Exemple de variables d'environnement
├── public/                     # Ressources statiques brutes
│   └── assets/
│       └── aistudio/           # Fichiers sources GTFS/Naolib bruts utilisés pour constituer le jeu de données
└── src/                        # Code source de l'application React
    ├── main.tsx                # Montage de l'arbre React dans #root
    ├── index.css               # Point d'entrée CSS (Tailwind CSS)
    ├── App.tsx                 # Composant racine et orchestrateur de l'état d'une partie
    ├── types/                  # Contrats TypeScript du domaine métier
    ├── data/                   # Référentiel des stations Naolib et catalogue des critères
    ├── utils/                  # Génération/validation de grilles et stockage local
    └── components/             # Composants d'interface utilisateur et modales
```

### 1. Racine du dépôt (`/`)
Contient la configuration globale du projet :
- `index.html` : définit la langue (`fr`), le titre, les balises OpenGraph et charge les polices `Plus Jakarta Sans` et `JetBrains Mono`.
- `package.json` : déclare les scripts :
  - `npm run dev` : lance Vite sur le port `3000`
  - `npm run build` : compile le bundle de production dans `dist/`
  - `npm run preview` : prévisualise le build de production
  - `npm run lint` : exécute la vérification de types TypeScript (`tsc --noEmit`)
- `vite.config.ts` : configure `@vitejs/plugin-react`, `@tailwindcss/vite`, l'alias `@` et la gestion du HMR.
- `tsconfig.json` & `metadata.json` : configuration TypeScript et métadonnées applicatives.

### 2. `public/` et `public/assets/aistudio/`
Contient les fichiers statiques et les jeux de données bruts issus du réseau Naolib/TAN :
- `arrets_naolib_5bb07305.txt` : export brut des arrêts Naolib
- `routes_92664b00.txt` : définition GTFS des lignes (couleurs, types, identifiants)
- `stops_17da62ec.txt` : coordonnées géographiques et arrêts GTFS

Ces fichiers servent de source de référence pour la base embarquée dans `src/data/nantesTransit.ts`.

### 3. `src/types/`
Contient le fichier `game.ts`, qui centralise toutes les interfaces et unions TypeScript du jeu :
- `LineId` : identifiants des **14 lignes** couvertes (`1`, `2`, `3`, `4`, `5`, `C1`, `C2`, `C3`, `C4`, `C6`, `C7`, `C8`, `C9`, `C20`).
- `Commune` & `GeographicZone` : communes de Nantes Métropole et zones géographiques (`Nord Loire`, `Sud Loire`, `Île de Nantes`).
- `Station` : modèle complet d'une station (nom, commune, zone, lignes desservies, attributs booléens `isTerminus`, `hasParkAndRide`, `hasTerConnection`, `hasUniversity`, `nearWater`, `isHistoricPerson`, coordonnées `lat`/`lon`).
- `Criterion` & `CriterionCategory` : définition d'un critère (`line`, `color`, `commune`, `zone`, `feature`, `letter`), apparence de son badge et prédicat `matches(station)`.
- `GridCell`, `CellAnswer`, `GameMode` (`'daily' | 'random'`), `GameState` et `UserStats`.

### 4. `src/data/`
Contient les données métier du jeu :
- **`nantesTransit.ts`** :
  - `LINES_META` : métadonnées officielles des 14 lignes (nom, type `tram` / `busway` / `chronobus`, couleurs de fond, bordure et texte).
  - `NANTES_STATIONS` : tableau des **329 stations** du réseau filtré, avec leurs lignes, leur commune, leur zone et leurs attributs vérifiés.
- **`criteria.ts`** :
  - `ALL_CRITERIA` : catalogue de **67 critères** répartis en 6 catégories :
    - `line` (20) : lignes individuelles, regroupements de Tramway/Busway, Chronobus.
    - `color` (6) : regroupements par couleur officielle multi-lignes (Verte, Vert anis, Bleue, Bleu clair, Jaune, Orange) avec badges des lignes correspondantes.
    - `commune` (6) : Nantes, hors Nantes, Rezé, Saint-Herblain, Orvault, Vertou.
    - `zone` (3) : Nord Loire, Sud Loire, Île de Nantes.
    - `feature` (14) : Terminus, P+R, Gare TER, Bord de l'eau (≤ 300 m), Personnalité, Campus/Écoles, nombre de lignes à l'arrêt (`1`, `2`, `3`, `3+`, `4`, `4+`), parité du numéro de ligne (`Ligne paire`, `Ligne impaire`).
    - `letter` (18) : voyelle initiale, trait d'union, un seul mot, initiales B/C/M, dernière lettre (`L`, `S`, `N`, `T`, `E`) et lettres contenues (`B`, `C`, `M`, `G`, `P`, `V`, `Y`, `Z`, `X`).

### 5. `src/utils/`
Regroupe la logique pure (sans dépendance React) :
- **`gridGenerator.ts`** : moteur de génération, validation et résolution des grilles 3×3.
- **`storage.ts`** : lecture/écriture des statistiques utilisateur dans `localStorage` (clé `nantodoku_user_stats`), calcul des séries de victoires (*streak*), formatage du chronomètre (`formatTime`) et génération du texte de partage avec grille d'emojis (`generateShareText`).

### 6. `src/components/`
Contient les **10 composants React** de l'interface :
- **`GameControls.tsx`** : barre de sélection du mode (`Grille du Jour` / `Aléatoire`) et bouton `Recommencer`.
- **`GridBoard.tsx`** : mise en page CSS Grid 4×4 regroupant le chronomètre (case en haut à gauche), les 3 en-têtes de colonnes, les 3 en-têtes de lignes et les 9 cases jouables.
- **`CriterionBadge.tsx`** : tuile d'en-tête d'une condition (titre court, pastilles de lignes colorées si applicable, infobulle avec le libellé complet au survol).
- **`GridCellComponent.tsx`** : affichage d'une case (nombre dynamique de possibilités restantes avant résolution, bordure rouge en cas d'échec tout en restant rejouable, nom de station + icônes Tram/Bus et pilules de lignes une fois validée, badge étoilé si solution unique).
- **`LinePill.tsx`** : pastille stylisée d'une ligne (`Tram`, `Busway` ou `Chronobus`) respectant sa couleur et sa forme officielle.
- **`StationSearchModal.tsx`** : modale de recherche de station avec rappel des deux critères de la case, navigation clavier (`↑`, `↓`, `Entrée`, `Échap`), normalisation des accents et **déclenchement de la recherche dynamique à partir de 3 caractères saisis**.
- **`CellSolutionsModal.tsx`** : modale affichée en fin de partie (ou après révélation des réponses) listant par ordre alphabétique toutes les stations acceptées pour une case, avec liste déroulante et sélecteur rapide 3×3 pour naviguer entre les cases.
- **`GameOverModal.tsx`** : modale de bilan de fin de partie (score, erreurs, temps écoulé, mini-aperçu 3×3, confettis en cas de victoire, bouton de copie pour le partage, accès aux solutions).
- **`HelpRulesModal.tsx`** : modale rappelant les règles du jeu.
- **`StatsModal.tsx`** : modale affichant les statistiques cumulées (parties jouées, taux de victoire, série actuelle, grilles immaculées 9/9, historique des 5 dernières parties).

---

## Fonctionnement détaillé du code

### 1. Génération d'une grille 100 % solvable (`gridGenerator.ts`)

Lors de l'appel à `generateMetrodokuGrid(mode, difficulty, seedKey)` :

1. **Graine déterministe ou aléatoire** :
   - En mode `'daily'`, la graine par défaut est la date du jour au format `YYYY-MM-DD`, convertie en entier via `stringToSeed` pour alimenter un générateur pseudo-aléatoire **Mulberry32** (`createRng`). Tous les joueurs obtiennent ainsi la même grille quotidienne.
   - En mode `'random'`, une graine unique basée sur `Date.now()` et `Math.random()` est utilisée.
2. **Cache des stations par critère** :
   - `getStationsForCriterion` met en cache (`criteriaStationsCache`) les stations correspondant à chaque critère afin d'accélérer les tests combinatoires.
3. **Tirage et filtrage des axes (jusqu'à 500 tentatives)** :
   - On pioche 3 critères en ligne (`rowCand`) et 3 critères en colonne (`colCand`) sans doublon d'identifiant.
   - `hasDuplicateStationSets` vérifie qu'aucun axe ne contient deux critères ciblant exactement le même ensemble de stations.
4. **Validation stricte de chacune des 9 cases (`isValidCriteriaPair`)** :
   Pour chaque intersection `(ligne, colonne)`, l'ensemble `matches` doit vérifier :
   - Au moins 1 station commune (`matches.length > 0`).
   - **Au maximum 50 solutions** (`matches.length <= 50`).
   - **Non-inclusion mutuelle** : les solutions d'un critère ne doivent pas être entièrement incluses dans l'autre (`matches.length < s1.length` et `matches.length < s2.length`), afin d'éviter des conditions redondantes ou triviales.
5. **Garantie d'existence de 9 stations distinctes (`canSolveWithoutDuplicates`)** :
   - Utilise un algorithme de **couplage biparti maximal** (entre les 9 cases et les identifiants de stations) pour prouver qu'il existe au moins une solution complète assignant **9 stations différentes** aux 9 cases.
6. **Grilles de secours (`CURATED_GRIDS`)** :
   - Si aucune combinaison aléatoire ne satisfait toutes les contraintes au bout de 500 essais, le générateur sélectionne l'une des grilles pré-validées respectant également les bornes de solutions.

### 2. Cycle d'une partie (`App.tsx`)

1. **Initialisation (`startNewGame`)** :
   - Génère la grille, initialise la matrice `3×3` de `GridCell`, remet à zéro les erreurs (`0/3`), les stations déjà utilisées (`usedStationIds`) et démarre le chronomètre (`startTime`).
   - Un `useEffect` met à jour `elapsedTime` chaque seconde tant que `isFinished === false`.
2. **Sélection d'une case (`handleSelectCell`)** :
   - En cours de partie, ouvre `StationSearchModal`.
   - Une fois la partie terminée ou les solutions révélées, ouvre `CellSolutionsModal` pour inspecter toutes les réponses valides.
3. **Soumission d'une station (`handleSelectStation`)** :
   - Vérifie si la station satisfait `rowCrit.matches(station) && colCrit.matches(station)`.
   - **Si valide** : ajoute la station à `usedStationIds` (elle devient non sélectionnable pour les autres cases), enregistre la réponse dans `grid`, et vérifie si `score === 9`. Si oui, stoppe le chronomètre, marque la victoire (et `isPerfect` si `mistakes === 0`), sauvegarde les statistiques via `saveGameResult` et ouvre `GameOverModal`.
   - **Si invalide** : incrémente `mistakes` et passe la bordure de la case en rouge (la case reste jouable tant que `mistakes < 3`). À 3 erreurs, termine la partie en défaite, stoppe le chronomètre, enregistre le résultat et ouvre `GameOverModal`.
4. **Révélation des solutions (`handleRevealSolutions`)** :
   - Stoppe le chronomètre, passe la grille en mode consultation (`solutionsRevealed = true`) et permet de cliquer sur chaque case pour parcourir la liste complète de ses stations acceptées.
