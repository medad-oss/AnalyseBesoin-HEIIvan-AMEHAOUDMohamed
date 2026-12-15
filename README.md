# Thermia Terrain (TH)

Application mobile pour les techniciens de **Thermia Services**. Elle remplace le papier et le téléphone par un suivi numérique des interventions, utilisable **sans réseau**.

> Projet réalisé dans le cadre du titre CDA, en équipe de trois. Le client et son besoin sont fictifs.

## Ce que fait l'application

Le technicien

1. se connecte et consulte sa journée
2. fait avancer le statut de chaque intervention (en route, sur place, terminée, client absent)
3. prend une photo avant et une photo après
4. rédige son compte rendu et note les pièces utilisées
5. fait signer le client sur l'écran
6. clôture l'intervention, même sans réseau. L'envoi se fait tout seul au retour du réseau.

Le back-office des planificateurs est remplacé par une API factice (`api/`).

<!-- TODO ajouter 2 ou 3 captures d'écran de l'app ici (dossier docs/images) -->

## Démarrage rapide

Prérequis : **Node 20+**, npm, l'application **Expo Go** sur le téléphone, et le téléphone sur le même Wi-Fi que l'ordinateur.

**1. Lancer l'API** (premier terminal)

```bash
cd api
npm install
npm start
```

Vérification : `curl http://127.0.0.1:3000/health`

**2. Lancer l'application** (second terminal)

```bash
cd mobile
npm install
npx expo start
```

Scanner le QR code avec Expo Go. Si le téléphone ne trouve pas l'API, forcer son adresse.

```bash
EXPO_PUBLIC_API_URL=http://192.168.1.25:3000 npx expo start
```

**3. Se connecter** avec un compte de démonstration

| Matricule | Technicien | Code PIN |
|---|---|---|
| `T-018` | Daniel Moreau | `1842` |
| `T-027` | Yanis Berger  | `2718` |
| `T-004` | Sophie Renard | `4004` |
| `T-031` | Marc Lefeuvre | `3131` |

<details>
<summary>Problèmes fréquents</summary>

- **Erreur ERESOLVE à `npm install`** dans `mobile/`. Ajouter `"react-dom": "19.3.0"` (version exacte) dans `package.json`, ou lancer `npm install --legacy-peer-deps`.
- **Connexion refusée sur le téléphone.** La ligne `Serveur : ...` de l'écran de connexion doit afficher l'adresse de l'ordinateur sur le Wi-Fi (`http://192.168.x.x:3000`), jamais `127.0.0.1` ni `10.0.2.2`.
- **Émulateur Android.** L'adresse de l'API est `http://10.0.2.2:3000`.
- **Simulateur iOS.** L'adresse est `http://127.0.0.1:3000`.
- **Première connexion.** Elle exige le réseau, car le jeton vient de l'API. Ensuite tout reste disponible hors ligne.
- **Données de démonstration.** Elles sont en mémoire. Redémarrer l'API les remet à zéro. Les dates sont relatives au jour de lancement.

</details>

## Tests

```bash
cd mobile
npm run typecheck   # vérification TypeScript
npm test            # tests unitaires de la logique métier
```

<!-- TODO indiquer le nombre de tests après une exécution réelle -->

## Documentation

| Dossier | Contenu |
|---|---|
| `docs/analyse/` | étape 1, entretien, personas, user stories, règles de gestion |
| `docs/maquette/` | étape 2, wireframes, charte, maquette haute fidélité (PDF) |
| `docs/uml/` | étape 3, diagrammes (cas d'utilisation, activité) |
| `docs/guide-du-code.md` | comment fonctionne le code, pour comprendre et reprendre le projet |

## Organisation du dépôt

```
README.md
api/                    API factice (json-server + routes métier), Node.js
├─ server.js
├─ db.json              données de démonstration
└─ scripts/, seed/
mobile/                 application React Native (Expo), TypeScript
└─ src/
   ├─ domain/           règles métier pures et leurs tests
   ├─ services/         réseau, stockage local, synchronisation, photos, GPS
   ├─ store/            état global (AppContext)
   ├─ navigation/       onglets et piles d'écrans
   ├─ screens/          écrans
   ├─ components/       composants réutilisables
   └─ theme/            couleurs, espacements, tailles tactiles
docs/                   analyse, maquette, UML
```

## Technologies

| Partie | Outils |
|---|---|
| Application | React Native, Expo SDK 58, TypeScript, React Navigation |
| Stockage local et réseau | AsyncStorage, NetInfo, `fetch` |
| Capteurs | expo-image-picker (photos), expo-location (position), react-native-signature-canvas (signature) |
| API factice | Node.js, json-server |
| Tests | Jest, jest-expo |
| Maquettes | Figma |

## Contexte

Thermia Services est une PME de Seine-Saint-Denis qui installe et entretient des chaudières, des pompes à chaleur et des climatisations. Elle emploie 28 techniciens et 3 planificateurs, et réalise environ 9 000 interventions par an chez des particuliers et des syndics.

Aujourd'hui, tout passe par le papier et le téléphone.

- Le planning de la journée est envoyé chaque soir par SMS.
- Le bon d'intervention est rempli à la main en trois exemplaires, puis signé par le client.
- Les bons sont déposés au bureau le vendredi et ressaisis par l'assistante.
- Les photos de chantier restent sur les téléphones personnels.

### Problèmes à résoudre

- Les factures partent avec 10 à 15 jours de retard.
- Des bons sont perdus ou illisibles.
- Les clients ne savent pas quand le technicien arrive.
- Il n'y a aucune trace fiable en cas de litige.

### Besoin exprimé par le client

Karim Benali, directeur des opérations, souhaite une application qui permette au technicien de

- consulter ses interventions du jour, avec l'adresse et les tâches à réaliser
- signaler son arrivée et suivre le statut de l'intervention
- rédiger son compte rendu et noter les pièces utilisées
- prendre des photos
- faire signer le client sur l'écran

Contraintes

- fonctionnement sans réseau (caves et chaufferies)
- utilisation simple, si possible avec des gants
- Android et iPhone
- première version pour le printemps

Souhaits secondaires

- suivi en temps réel pour les planificateurs
- message au client quand le technicien est en route

## Périmètre du MVP

Dans le périmètre

- connexion du technicien
- liste des interventions du jour et fiche détaillée
- changement de statut
- compte rendu et pièces utilisées
- photos et signature du client
- mode hors ligne avec synchronisation

Hors périmètre

- facturation, gestion des stocks, back-office web, paiement en ligne
- envoi réel des SMS (l'appel est simulé)

## Acteurs

| Acteur | Rôle | Utilise l'appli |
|---|---|---|
| Technicien | Réalise les interventions | Oui |
| Planificateur | Crée, affecte et suit les interventions | Non (back-office simulé) |
| Client | Reçoit le technicien et signe le bon | Non |
| Système de notification | Prévient le client par SMS | Non |

## Écarts connus entre le besoin et la version actuelle

- Les SMS et e-mails au client sont simulés.
- Les photos sont envoyées en base64 avec la mutation, l'API ne stocke pas de fichier.
- Les données de l'API sont en mémoire.
- TODO le suivi en temps réel pour les planificateurs n'est pas fait (souhait secondaire).

## Avancement

- [x] Étape 1, analyse du besoin
- [x] Étape 2, maquette
- [x] Étape 3, diagrammes UML
- [ ] Étape 4, développement (en cours)

## Équipe

- Mohamed Amehaoud
- Imane Aitouhmane
- Ivan Raphaël Hei