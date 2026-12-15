# Guide du code Thermia Terrain

Ce guide explique comment fonctionne le dépôt, pour quelqu'un qui n'a jamais fait de TypeScript (**comme nous 3**). Il part de ce qui est écrit dans le code (dossiers `mobile/` et `api/`) et le relie au besoin du client et aux règles de gestion.

Il a été rédigé à partir d'une lecture du dépôt, sans lancer l'application ni les tests. Les écrans ont été lus par leur en-tête et par `RecapScreen`, les autres fichiers (services, domaine, store, serveur) plus en détail. Ce qui est incertain est signalé.

---

## 1. La vue d'ensemble en un schéma

```
  TÉLÉPHONE (mobile/)                                ORDINATEUR (api/)
  ┌─────────────────────────────────┐               ┌──────────────────────┐
  │ Écrans  (screens/)              │               │ server.js            │
  │   │ appellent                   │               │  json-server + routes│
  │   ▼                             │   HTTP/JSON   │  métier              │
  │ AppContext (store/)  ───────────┼──────────────►│  /auth/login         │
  │   │ utilise                     │  fetch()      │  /journee            │
  │   ├─► domain/  (règles pures)   │◄──────────────┤  /sync               │
  │   └─► services/ (api, storage,  │               │  ...                 │
  │        sync, auth...)           │               │ db.json (en mémoire) │
  │            │                    │               └──────────────────────┘
  │            ▼                    │
  │  AsyncStorage (mémoire du       │
  │  téléphone, survit à la coupure)│
  └─────────────────────────────────┘
```

L'idée centrale de l'exercice est le travail sans réseau (caves, chaufferies). L'application ne parle jamais directement à l'API depuis un écran. Chaque action du technicien est d'abord enregistrée sur le téléphone, puis placée dans une file d'attente, puis envoyée quand le réseau est là.

Les deux dossiers sont deux programmes séparés.

| Dossier | Langage | Rôle |
|---|---|---|
| `api/` | JavaScript (Node.js) | Simule le back-office des planificateurs. Aucune interface, il répond seulement aux requêtes. |
| `mobile/` | TypeScript (React Native + Expo) | L'application du technicien. |

---

## 2. TypeScript en 15 minutes, avec des exemples du dépôt

TypeScript est du JavaScript auquel on ajoute des types. Un type dit quelle forme a une donnée. Le compilateur signale une erreur avant même de lancer l'app (c'est ce que fait `npm run typecheck`).

### 2.1 Un type simple et une union

Fichier `mobile/src/domain/models.ts`.

```ts
export type Statut = 'planifiee' | 'en_route' | 'sur_place' | 'terminee' | 'client_absent';
```

Un `Statut` ne peut valoir que l'une de ces cinq chaînes. Écrire `'termine'` (faute) provoque une erreur. Le `|` se lit « ou ».

### 2.2 Une interface (la forme d'un objet)

```ts
export interface Client {
  id: string;
  nom: string;
  prenom: string;
  telephone: string;
  email?: string;        // le ? veut dire optionnel
  typeClient: TypeClient;
}
```

### 2.3 Les mots utiles à reconnaître

| Syntaxe | Sens | Exemple du dépôt |
|---|---|---|
| `export` / `import` | partager ou récupérer du code entre fichiers | `import { colors } from '../theme'` |
| `import type { ... }` | importer un type seulement, il disparaît à l'exécution | `import type { Statut } from './models'` |
| `Record<string, unknown>` | objet dont les clés sont des chaînes et les valeurs de type inconnu | `payload` d'une `Mutation` |
| `Partial<Intervention>` | tous les champs deviennent optionnels | `mettreAJourLocales(id, patch)` |
| `Pick<T, 'a' \| 'b'>` | ne garder que certains champs | `Pick<Photo, 'type'>` dans `validatePhotos` |
| `Promise<T>` | une valeur qui arrivera plus tard (réseau, disque) | `Promise<Session>` |
| `async` / `await` | écrire du code asynchrone comme du code ligne par ligne | `const journee = await fetchJournee(...)` |
| `<T>` (générique) | un type qui s'adapte | `request<LoginResponse>(...)` |
| `as const` | figer les valeurs d'un objet | `KEYS` dans `storage.ts` |
| `keyof` | la liste des clés d'un type | `keyof RootStackParamList` |
| `?.` et `??` | lire sans planter si absent, valeur de secours | `intervention.photos ?? []` |
| `{ ...a, b: 1 }` | copier un objet en changeant un champ | partout dans le store |

### 2.3 bis Lire une fonction typée

```ts
export function canTransition(depuis: Statut, vers: Statut): boolean {
  return TRANSITIONS.some((t) => t.depuis === depuis && t.vers === vers);
}
```

Elle reçoit deux `Statut`, renvoie `true` ou `false`. `TRANSITIONS.some(...)` demande « existe-t-il au moins une transition qui correspond ». La flèche `(t) => ...` est une petite fonction anonyme.

### 2.4 Les notions React utilisées

React décrit l'écran comme une fonction qui renvoie des composants. Quand une donnée change, l'écran se redessine.

| Notion | À quoi ça sert | Où le voir |
|---|---|---|
| Composant | une fonction qui renvoie de l'affichage (`<View>`, `<Text>`) | `components/Button.tsx` |
| `useState` | une donnée qui, en changeant, redessine l'écran | `AppContext.tsx` (session, interventions, queue) |
| `useRef` | une valeur qui survit aux redessins sans en provoquer | `interventionsRef`, `flushing` |
| `useEffect` | exécuter du code au démarrage ou quand une valeur change | abonnement au réseau (NetInfo) |
| `useCallback` | garder la même fonction entre deux redessins | toutes les actions du store |
| Context | partager des données avec tous les écrans sans les passer à la main | `AppProvider` et `useApp()` |

La raison des `useRef` en double (`interventionsRef` et `interventions`) est pratique. Dans une fonction asynchrone longue, la valeur d'un `useState` peut être périmée. La `ref` contient toujours la version la plus récente.

---

## 3. L'API (`api/`)

### 3.1 Les fichiers

| Fichier | Rôle |
|---|---|
| `server.js` | tout le serveur (environ 410 lignes) |
| `db.json` | données de départ (techniciens, clients, adresses, équipements, pièces, interventions, signatures) |
| `enrichir-db.js` | script d'aide pour compléter la base (usage à confirmer) |
| `scripts/generer-signature-demo.js` | fabrique l'image de signature de démonstration (`npm run seed`) |
| `seed/signature-demo.png` | cette image |

Lancement avec `cd api && npm install && npm start`, ce qui exécute `node server.js`.

### 3.2 Principes

1. Le serveur utilise **json-server**, une librairie qui transforme un fichier JSON en API. Autour, `server.js` ajoute des routes métier écrites à la main.
2. Les données vivent **en mémoire**. Redémarrer remet tout à zéro.
3. Les dates de `db.json` sont des décalages (`jourOffset`). La fonction `normaliser` les convertit en vraies dates au lancement, donc la démonstration affiche toujours « aujourd'hui ».
4. Le serveur écoute sur `0.0.0.0` pour que le téléphone, sur le même Wi-Fi, puisse le joindre.

### 3.3 Les routes

| Route | Rôle |
|---|---|
| `GET /health` | vérifier que l'API tourne |
| `POST /auth/login` | matricule + code PIN, renvoie un jeton |
| `GET /journee?date=AAAA-MM-JJ` | interventions du technicien connecté pour ce jour, plus le catalogue de pièces |
| `GET /planning?depuis=...` | interventions des jours à venir (onglet Calendrier) |
| `GET /interventions/:id` | une intervention |
| `GET /pieces` | catalogue de pièces |
| `GET /notifications`, `GET /planificateur` | côté bureau, pour la démonstration |
| `POST /sync` | reçoit un lot d'actions (mutations) du téléphone |

### 3.4 Le jeton de connexion

À la connexion réussie, le serveur fabrique un jeton `contenu.signature`. Le contenu est encodé en base64, la signature est un HMAC-SHA256 calculé avec un secret du serveur (`THERMIA_SECRET`). Le téléphone renvoie ce jeton à chaque requête dans l'en-tête `Authorization: Bearer ...`. Le serveur recalcule la signature, et si elle ne correspond pas, il refuse (401). C'est une version simplifiée de ce que font les jetons JWT.

Les codes PIN sont écrits en clair dans `db.json`. C'est acceptable pour une démonstration, pas pour de la production (exigences NF11 à NF14 du dossier).

### 3.5 La route la plus importante, `POST /sync`

Le téléphone envoie un tableau de mutations. Chaque mutation contient un identifiant unique `clientMutationId`, un type (`statut`, `client_absent`, `photo`, `signature`, `cloture`, `sos`), l'identifiant de l'intervention, un contenu (`payload`) et l'heure de création.

Pour chacune, `traiterMutation` applique ces contrôles dans l'ordre.

1. L'identifiant a déjà été traité ? Le serveur répond 200 avec le résultat du premier envoi, sans rien refaire. C'est l'**idempotence** (envoyer deux fois ne crée pas de doublon).
2. L'intervention existe ? Sinon 404.
3. Elle est affectée à ce technicien ? Sinon 403.
4. Elle est déjà terminée ? Sinon 409 (conflit, règle RG01 « une intervention terminée ne se modifie plus »).
5. Pour un changement de statut, la transition est-elle autorisée ? Sinon 409.
6. Puis il applique selon le type et enregistre l'historique avec l'heure locale (du téléphone) et l'heure serveur.

La réponse est un tableau `results`, un résultat par mutation, avec `status`, un `message` éventuel et l'intervention mise à jour.

---

## 4. L'application mobile (`mobile/`)

### 4.1 Arborescence

```
mobile/
├─ index.ts            point d'entrée (enregistre App)
├─ App.tsx             enveloppe l'app : SafeAreaProvider > AppProvider > RootNavigator
├─ package.json        dépendances et scripts (start, test, typecheck)
└─ src/
   ├─ domain/          LA LOGIQUE MÉTIER PURE (aucun code d'écran, testable seule)
   │   ├─ models.ts      les types (Intervention, Client, Mutation, Session...)
   │   ├─ statuts.ts     statuts, libellés, icônes, transitions autorisées
   │   ├─ rules.ts       règles de gestion (validation de clôture, photos, absence...)
   │   ├─ file.ts        logique de la file de synchronisation
   │   ├─ format.ts      formatage (dates, durées...)
   │   └─ __tests__/     les 4 fichiers de tests
   ├─ services/        tout ce qui parle à l'extérieur du code (réseau, disque, GPS...)
   │   ├─ api.ts         appels HTTP vers l'API
   │   ├─ config.ts      adresse de l'API
   │   ├─ auth.ts        connexion, verrouillage, validité de la session
   │   ├─ storage.ts     lecture/écriture dans AsyncStorage
   │   ├─ sync.ts        relie la file (domain/file.ts) à l'API
   │   ├─ photos.ts      prise de photo et stockage privé
   │   ├─ localisation.ts position GPS ponctuelle
   │   ├─ notifications.ts message client SIMULÉ
   │   └─ bureau.ts      contact du planificateur
   ├─ store/AppContext.tsx   l'état global et toutes les actions (654 lignes)
   ├─ navigation/      RootNavigator.tsx et types.ts (routes typées)
   ├─ screens/         14 écrans
   ├─ components/      13 composants réutilisables (Button, Card, StatusBadge...)
   └─ theme/index.ts   couleurs, espacements, tailles tactiles
```

### 4.2 Le démarrage, étape par étape

1. `index.ts` appelle `registerRootComponent(App)`. C'est la porte d'entrée d'Expo.
2. `App.tsx` rend trois couches imbriquées. `SafeAreaProvider` gère les zones sûres (encoche, barre du bas). `AppProvider` fournit l'état global. `RootNavigator` choisit quoi afficher.
3. `RootNavigator` lit `session` et `pret` dans l'état global.
   - `pret` faux, il affiche l'écran de chargement (logo, « Chargement de votre journée »).
   - pas de session, il affiche seulement `LoginScreen`.
   - session valide, il affiche la barre du bas à 5 onglets.

### 4.3 La navigation

Deux bibliothèques de React Navigation se combinent.

- Onglets du bas (`createBottomTabNavigator`). Accueil, Calendrier, SOS, Synchronisation, Compte.
- Piles (`createNativeStackNavigator`). Chaque onglet a sa pile, où l'on avance (`navigate`) et revient (`goBack`).

L'onglet Accueil contient la pile `Today` puis le parcours d'une intervention. Ce parcours est défini dans `ecransIntervention()`, une fonction qui renvoie les écrans `Intervention`, `Report`, `Photos`, `Signature`, `Recap`, `ClientAbsent`, `Success`. Elle est réutilisée dans les piles Accueil et Calendrier, pour ne pas écrire les écrans deux fois.

`navigation/types.ts` liste chaque route et les paramètres qu'elle attend. Par exemple `Intervention: { id: string }` oblige à passer un `id`. Si on oublie, TypeScript le signale.

### 4.4 Les trois couches qui font le travail

**`domain/` (le cerveau).** Ce sont des fonctions simples qui prennent des données et en renvoient d'autres. Elles ne connaissent ni React, ni le réseau. C'est pour cela qu'elles se testent facilement (29 tests annoncés). Exemples.

- `canTransition(depuis, vers)` répond oui ou non selon la table `TRANSITIONS`.
- `isModifiable(statut)` renvoie faux pour `terminee` et `client_absent` (RG01).
- `validateCloture({compteRendu, signature})` renvoie la liste de ce qui manque (travaux d'au moins 10 caractères, durée supérieure à zéro, signature ou refus motivé).
- `validatePhotos(photos)` exige une photo `avant` et une photo `apres`.
- `traiterFile(queue, envoyer)` parcourt la file de synchronisation (voir 4.6).

**`services/` (les mains).** Ils font les actions concrètes. `api.ts` contient une fonction centrale `request` qui ajoute le jeton, un délai maximum de 8 secondes (`AbortController`), lit la réponse JSON et transforme les échecs en `ApiError`. Les fonctions `login`, `fetchJournee`, `pushMutations`... sont de fines enveloppes autour d'elle. `storage.ts` écrit et lit du JSON dans `AsyncStorage` avec des clés préfixées `therma.` (session, cache des interventions, file, brouillons...).

**`store/AppContext.tsx` (le chef d'orchestre).** Il garde l'état et expose des actions aux écrans via `useApp()`. Un écran n'appelle jamais l'API, il appelle par exemple `changerStatut(id, 'en_route')`.

### 4.5 Ce que fait vraiment `changerStatut` (modèle de toutes les actions)

1. Retrouve l'intervention. Absente, erreur `RegleError`.
2. Vérifie `isModifiable` puis `peutChangerStatut` (règles RG01 et RG04). Sinon, `RegleError` avec un message en français.
3. Prépare un patch local (nouveau statut, historique avec l'heure du téléphone, drapeau `aEnvoyer`).
4. Si le statut devient `en_route` et que le client n'a pas encore été prévenu, simule le SMS (`notifierDepart`).
5. **Met à jour l'écran tout de suite** (`mettreAJourLocales`), ce qui écrit aussi dans le cache disque.
6. **Empile une mutation** (`creerMutation` puis `empiler`) dans la file, sauvegardée sur le disque.
7. Si le réseau est là, lance `synchroniser()`.

L'écran n'a donc jamais à attendre le réseau. `cloturer`, `declarerAbsent`, `ajouterPhoto`, `envoyerSos` suivent le même schéma.

### 4.6 La synchronisation hors ligne, pas à pas

Scénario, un technicien en cave sans réseau.

1. Il appuie sur « Je suis sur place ». L'écran change, une mutation `en_attente` est ajoutée à la file et enregistrée dans `therma.sync.queue`. Le badge de l'onglet Synchronisation affiche `1`.
2. Il remplit son compte rendu. Un brouillon est enregistré tout seul (`draftStore`), donc rien ne se perd s'il quitte l'écran.
3. Il clôture, ce qui ajoute une mutation `cloture`. La file contient maintenant 2 éléments.
4. Le téléphone retrouve le réseau. `NetInfo` (abonnement dans `AppContext`) le détecte et appelle `synchroniser()`.
5. `traiterFile` parcourt la file **dans l'ordre**, un élément à la fois, grâce à `creerEnvoyeurApi`, qui appelle `POST /sync`.
6. Selon la réponse du serveur.

| Réponse | Décision | Conséquence |
|---|---|---|
| 200 à 299 | `ok` | l'élément sort de la file |
| 0 (pas de réseau), 401, 500 et plus | `retryable` | la file s'arrête, l'ordre est conservé, on réessaiera (3 tentatives maximum) |
| autre 4xx (par exemple 409) | erreur métier | l'élément passe en `echec` (quarantaine), les suivants continuent |

7. Les éléments en `echec` restent visibles dans l'onglet Synchronisation, avec un bouton pour relancer (`relancerMutation`).

Le verrou `flushing` empêche deux synchronisations en même temps. L'identifiant `clientMutationId` permet au serveur d'ignorer un envoi répété si la réponse s'est perdue en route.

### 4.7 La connexion (`services/auth.ts`)

- Matricule en majuscules + code PIN, envoyés à `POST /auth/login`.
- Après 5 mauvais codes, le compte est verrouillé 5 minutes (le compteur est gardé dans `AsyncStorage`).
- Seule une réponse 401 compte comme « code incorrect ». Une panne réseau ou serveur ne compte pas comme un essai raté.
- La session dure 12 heures. Un jeton expiré renvoie à la connexion, mais les données locales restent.
- La première connexion exige du réseau, puisque le jeton vient du serveur.

### 4.8 Le parcours d'une intervention (écrans dans l'ordre)

| Étape | Écran | Ce qui s'y passe |
|---|---|---|
| Liste du jour | `TodayScreen` | interventions triées par heure, état vide |
| Fiche | `InterventionDetailScreen` | adresse, consignes, équipe (responsable + assistants), bouton « Je pars » ou « Je suis sur place » |
| 1 | `PhotoScreen` (type `avant`) | photo avant |
| 2 | `ReportScreen` | compte rendu et pièces, sauvegarde automatique |
| 3 | `PhotoScreen` (type `apres`) | photo après |
| 4 | `SignatureScreen` | signature du client, ou refus motivé |
| 5 | `RecapScreen` | récapitulatif, bouton « Terminer » grisé tant qu'il manque quelque chose |
| fin | `SuccessScreen` | intervention terminée, en attente de validation du planificateur |
| cas particulier | `ClientAbsentScreen` | motif et commentaire obligatoires |
| onglet SOS | `SosScreen` | signaler une panne, position envoyée une seule fois |
| onglet Synchronisation | `SyncQueueScreen` | file d'attente et relance |
| onglet Calendrier | `CalendrierScreen` | jours à venir, cache hors ligne |
| onglet Compte | `CompteScreen`, `HelpScreen` | identité, aide, déconnexion |

Dans `RecapScreen`, la ligne suivante fabrique la liste de ce qui manque.

```ts
const manques = [...validateCloture({ compteRendu, signature }), ...validatePhotos(photos)];
```

Le bouton « Terminer l'intervention » est désactivé (`desactive={manques.length > 0}`) et affiche le premier message manquant. Les deux photos sont donc bien bloquantes à l'écran.

### 4.9 Thème et composants

`theme/index.ts` est l'unique source des couleurs (bleu `#0F4C81`, fond crème `#FAF7F2`, une couleur et un fond par statut), espacements et tailles tactiles. Les composants (`Button`, `Card`, `StatusBadge`, `Field`, `Banner`, `OfflineBanner`, `Stepper`...) utilisent ce thème, ce qui garde un style cohérent (NF05 à NF08, zones de 48 px minimum, statut jamais indiqué par la couleur seule).

---

## 5. Où se trouve chaque règle de gestion

Les numéros ci-dessous sont ceux du **code**. Ils ne correspondent pas toujours à ceux de `docs/analyse/regle_gestion.md` (voir section 7).

| Besoin ou règle | Où dans le code |
|---|---|
| Intervention terminée non modifiable | `isModifiable` (`statuts.ts`), contrôle côté serveur (409) |
| Ordre des statuts | `TRANSITIONS` dans `statuts.ts` et dans `server.js` |
| Un technicien ne voit que ses interventions | `/journee` filtré par jeton, 403 dans `/sync` |
| Heure locale de chaque changement | `horodatageLocal` dans `changerStatut` |
| Compte rendu obligatoire | `validateCloture`, `isReportValid` |
| Signature ou refus motivé | `validateCloture`, `SignatureScreen` |
| 2 photos obligatoires | `validatePhotos` appelée dans `RecapScreen` |
| Client absent avec motif | `validateAbsence`, `ClientAbsentScreen` |
| Travail hors ligne, ordre chronologique, pas de doublon | `file.ts`, `sync.ts`, `clientMutationId` |
| Verrouillage après 5 essais | `auth.ts` |
| SMS « en route » une seule fois | `notificationEnvoyee` dans `changerStatut` (simulé) |
| Équipe responsable + assistants | `Intervention.equipe`, `populate` côté API |
| Position envoyée sans suivi continu | `localisation.ts`, `SosScreen` |
| Photos dans l'espace privé de l'app | `photos.ts` |

---

## 6. Les tests

Quatre fichiers dans `mobile/src/domain/__tests__/` : `file.test.ts`, `photos.test.ts`, `rules.test.ts`, `statuts.test.ts`. Ils ne testent que le domaine (logique pure), pas les écrans ni l'API. Lancement avec `cd mobile && npm test`. `npm run typecheck` lance le compilateur TypeScript sans produire de fichier.

---

## 7. Écarts et points à vérifier (constatés à la lecture)

1. **Numérotation des règles.** Les commentaires du code et le fichier `regle_gestion.md` n'utilisent pas les mêmes numéros (RG05, RG06, RG07, RG09, RG11, RG14, RG15 notamment). À harmoniser.
2. **Chemins de documents cités dans le code** (`docs/01-analyse/...`, `docs/03-uml/...`) qui n'existent pas dans le dépôt.
3. **Client absent depuis « Planifiée ».** Le code et l'API l'autorisent, le document RG02 ne le prévoit que depuis « En route » ou « Sur place ».
4. **Photos.** Elles sont bloquantes dans `RecapScreen`, mais ni `cloturer` (store) ni l'API ne le revérifient. Un contournement de l'écran passerait. Les commentaires de `validateCloture` mentionnent une « revue client #5 » qui assouplit cette règle, ce qui prête à confusion.
5. **README.** Nom du technicien T-027 (« Yanis Belkacem » dans le README, « Yanis Berger » dans `db.json`). Le README annonce un script de bout en bout de 18 contrôles, je n'en ai pas trouvé dans `api/scripts/`.
6. **Non vérifié.** Je n'ai pas exécuté les tests, ni l'API, ni l'application. Les chiffres (29 tests, 6 interventions pour T-018) viennent du README.

---

## 8. Pistes de recherche pour aller plus loin

À taper dans un moteur de recherche ou dans la documentation officielle.

**TypeScript**
- « TypeScript handbook » (everyday types, narrowing, generics, utility types)
- « union types littéraux », `Partial`, `Pick`, `Record`
- « tsconfig strict »

**React et React Native**
- « React hooks useState useEffect useRef useCallback »
- « React Context API »
- « React Native core components View Text FlatList StyleSheet »
- « Expo documentation SDK 58 », « Expo Router vs React Navigation »
- « React Navigation native stack bottom tabs »

**Hors ligne et synchronisation**
- « offline-first architecture », « sync queue pattern », « outbox pattern »
- « idempotency key API » (c'est le rôle de `clientMutationId`)
- « optimistic UI update »
- « conflict resolution 409 optimistic locking » (le champ `version`)
- « NetInfo react native », « AsyncStorage »

**API**
- « json-server 0.17 custom routes middleware »
- « HMAC SHA-256 token », « JWT bearer authentication »
- « HTTP status codes 401 403 404 409 »
- « REST API design »

**Tests et qualité**
- « Jest unit testing », « jest-expo »
- « pure functions testing », « separation of concerns »
- « cohérence conception code UML » pour relier le diagramme de classes à `models.ts`

**Pour la soutenance du titre CDA**
- « architecture en couches mobile », « clean architecture domain layer »
- « RGPD stockage local données personnelles », « minimisation des données »
- « accessibilité mobile touch target 48dp » (WCAG, Material)