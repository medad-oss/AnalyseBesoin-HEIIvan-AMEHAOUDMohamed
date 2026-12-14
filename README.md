# Thermia Terrain (TH)

Application mobile React Native destinée aux techniciens de Thermia Services, pour remplacer le papier et le téléphone par un suivi numérique des interventions. 

- --> Le technicien consulte sa journée;--> fait avancer le statut de chaque intervention;--> saisit son compte rendu et ajoute des pièces et des photos;--> fait signer le client (**même sans réseau**);--> puis clôture. 

- Le back-office des planificateurs est simulé par une API.

## Contexte

Thermia Services est une PME de Seine-Saint-Denis qui installe et entretient des chaudières, des pompes à chaleur et des climatisations. Elle emploie 28 techniciens et 3 planificateurs, et réalise environ 9 000 interventions par an chez des particuliers et des syndics.

Aujourd'hui, tout passe par le papier et le téléphone.

- Le planning de la journée est envoyé chaque soir par SMS.
- Le bon d'intervention est rempli à la main en trois exemplaires, puis signé par le client.
- Les bons sont déposés au bureau le vendredi et ressaisis par l'assistante.
- Les photos de chantier restent sur les téléphones personnels.

## Problèmes à résoudre

- Les factures partent avec 10 à 15 jours de retard.
- Des bons sont perdus ou illisibles.
- Les clients ne savent pas quand le technicien arrive.
- Il n'y a aucune trace fiable en cas de litige.

## Besoin exprimé par le client

Karim Benali, directeur des opérations, souhaite une application qui permette au technicien de

- consulter ses interventions du jour, avec l'adresse et les tâches à réaliser
- signaler son arrivée et suivre le statut de l'intervention
- rédiger son compte rendu et noter les pièces utilisées
- prendre des photos
- faire signer le client sur l'écran

Contraintes exprimées

- fonctionnement sans réseau (caves et chaufferies)
- utilisation simple, si possible avec des gants
- Android et iPhone
- première version pour le printemps

Souhaits secondaires

- suivi en temps réel pour les planificateurs
- message au client quand le technicien est en route

## Périmètre du MVP

Dans le périmètre:

- connexion du technicien
- liste des interventions du jour et fiche détaillée
- changement de statut (en route, sur place, terminée, client absent)
- compte rendu et pièces utilisées
- photos et signature du client
- mode hors ligne avec synchronisation

Hors du périmètre:

- facturation, gestion des stocks, back-office web, paiement en ligne
- envoi réel des SMS (appel simulé)

## Acteurs

| Acteur | Rôle | Utilise l'appli |
|---|---|---|
| Technicien | Réalise les interventions | Oui |
| Planificateur | Crée, affecte et suit les interventions | Non (back-office simulé) |
| Client | Reçoit le technicien et signe le bon | Non |
| Système de notification | Prévient le client par SMS | Non |

## Équipe

- Mohamed Amehaoud
- Imane Aitouhmane
- Ivan Raphaël Hei

## Organisation du dépôt

```
README.md                      A LIRE !
docs/                          étape 1 à étape 3
├─ analyse/                    étape 1: questions, compte rendu, personas, user stories, règles de gestion
├─ maquette/                   étape 2: wireframes, charte, lien Figma 
└─ uml/                        étape 3: sources des diagrammes

```
## Avancement
[X] Fait [-] En cours [ ] Pas réalisé

- [x] Étape 1, analyse du besoin
- [X] Étape 2, maquette
- [X] Étape 3, diagrammes UML
- [ ] Étape 4, développement


## Démarrage rapide

Prérequis : **Node 20+**, npm, l'application **Expo Go** sur le téléphone (Android ou iOS), et le téléphone sur le même réseau Wi-Fi que l'ordinateur.

### API factice

```bash
cd api
npm install
npm start
```

L'API écoute sur `http://127.0.0.1:3000` (port modifiable avec `THERMIA_API_PORT`). Elle écoute aussi sur le réseau local (`0.0.0.0`, adresse modifiable avec `THERMIA_API_HOST`) : c'est indispensable pour que le téléphone la joigne. Au démarrage, elle affiche ses adresses locales, par exemple `http://192.168.1.25:3000`. Les dates du jeu de données sont **relatives au jour de lancement** : les interventions sont toujours « aujourd'hui », hier ou demain. Les données sont en mémoire : un redémarrage remet le jeu de démonstration à zéro.

Comptes de démonstration (matricule / code PIN) :

| Matricule | Technicien | Code PIN | Journée |
| --- | --- | --- | --- |
| `T-018` | Daniel Moreau | `1842` | 6 interventions aujourd'hui |
| `T-027` | Yanis Belkacem | `2718` | 3 interventions |
| `T-004` | Sophie Renard | `4004` | 2 interventions |
| `T-031` | Marc Lefeuvre | `3131` | 1 intervention |

Vérification rapide : `curl http://127.0.0.1:3000/health`.

### Application mobile

```bash
cd mobile
npm install
npx expo start
```

Puis scanner le QR code avec Expo Go. L'application déduit l'adresse de l'API depuis le serveur Expo (même machine). Si le téléphone ne la trouve pas, forcer l'URL :

```bash
EXPO_PUBLIC_API_URL=http://192.168.1.25:3000 npx expo start
```

Notes :
- **Émulateur Android** : l'URL par défaut est `http://10.0.2.2:3000`.
- **iOS Simulator** (macOS) : `http://127.0.0.1:3000`.
- La **première connexion nécessite le réseau** (le jeton vient de l'API). Ensuite, la journée et les saisies restent disponibles hors ligne.
- La signature tactile utilise `react-native-signature-canvas`. Sur le **web**, un bouton « signature de démonstration » remplace le pad (pas de WebView).
- **Connexion refusée sur le téléphone** : la ligne `Serveur : …` en bas de l'écran de connexion doit afficher l'adresse du poste sur le Wi-Fi (`http://192.168.x.x:3000`), jamais `127.0.0.1` ni `10.0.2.2`. Vérifier que l'API tourne et que le téléphone est sur le même réseau, puis forcer l'URL avec `EXPO_PUBLIC_API_URL`.

### Tests

```bash
cd mobile
npm run typecheck   # TypeScript strict, 0 erreur
npm test            # 29 tests unitaires (domaine et file de synchronisation)
```

Le parcours complet de l'API (connexion, journées, règles de gestion, idempotence, clôture) a été vérifié avec un script de bout en bout (18 contrôles) : voir la section « Ce qui a été vérifié ».

---


