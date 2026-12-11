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
app/                           code React Native
```
## Avancement
[X] Fait [-] En cours [ ] Pas réalisé

- [x] Étape 1, analyse du besoin
- [X] Étape 2, maquette
- [-] Étape 3, diagrammes UML
- [ ] Étape 4, développement





