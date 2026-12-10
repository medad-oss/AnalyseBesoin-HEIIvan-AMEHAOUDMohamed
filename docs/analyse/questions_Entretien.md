# Thermia Terrain — Étape 1.1 : Questions pour l'entretien client

- Interlocuteur : Karim Benali, directeur des opérations, Thermia Services
- Objectif : lever les zones floues du message initial avant de maquetter.

Légende de priorité : 🔴 bloquante (change l'architecture ou le périmètre) · 🟠 importante · 🟢 de confort

---

## 1. Métier

| # | Question | Pourquoi on la pose | Prio |
|---|----------|---------------------|------|
| M1 | Qui crée les interventions (planificateur, client par téléphone, contrat d'entretien automatique) et qui les affecte à un technicien ? | Définit l'origine des données. Le technicien peut-il créer une intervention sur place (ex. dépannage imprévu) ? | 🔴 |
| M2 | Quels statuts existent aujourd'hui et quel est le cycle de vie voulu ? (à planifier, en route, sur place, terminée, client absent, reportée, annulée…) | Base du diagramme états-transitions et des règles de gestion. | 🔴 |
| M3 | Que se passe-t-il si le client est absent ? Combien de temps attend-on ? Faut-il un motif, une photo de la porte, un appel au planificateur ? Qui reprogramme ? | Branche « client absent » de l'activité. | 🔴 |
| M4 | Une intervention peut-elle durer plusieurs jours ou être répartie sur plusieurs passages (pièce à commander, retour le lendemain) ? | Impacte le modèle de données (intervention vs visite) et le statut « à reprendre ». | 🔴 |
| M5 | Plusieurs techniciens peuvent-ils être affectés à la même intervention ? | Impacte la relation Technicien/Intervention (1-N ou N-N) et la signature. | 🟠 |
| M6 | Que contient précisément un bon d'intervention papier aujourd'hui ? Pouvez-vous nous en montrer un exemplaire vierge et un rempli ? | Source des champs du compte rendu. | 🟠 |
| M7 | Les pièces utilisées : liste libre ou catalogue de références ? Avec quantité, prix, référence ? | Saisie libre vs sélection dans un référentiel (fourni par l'API ?). | 🟠 |
| M8 | Le technicien peut-il modifier un compte rendu après clôture ? Qui peut corriger une erreur (planificateur uniquement) ? | Règle de gestion type RG01. | 🟠 |
| M9 | Le bon d'intervention doit-il être envoyé au client en PDF ? Par quel canal, et par l'appli ou par le back-office ? | Détermine si la génération de PDF est dans le MVP. | 🟠 |
| M10 | La signature du client est-elle obligatoire pour clôturer ? Que faire si le client refuse de signer ou si le signataire n'est pas le titulaire (syndic, locataire, gardien) ? | Règle de clôture, champ « nom du signataire ». | 🔴 |

## 2. Utilisateurs

| # | Question | Pourquoi on la pose | Prio |
|---|----------|---------------------|------|
| U1 | Pouvez-vous décrire un technicien « typique » : âge, ancienneté, équipement actuel, aisance avec le smartphone ? | Construction des deux personas. | 🟠 |
| U2 | Les téléphones sont-ils fournis par l'entreprise ou personnels (BYOD) ? Quelles versions d'Android et d'iOS minimum ? | Compatibilité, politique de sécurité, stockage des photos. | 🔴 |
| U3 | Quelles sont les conditions d'usage : gants (lesquels ?), mains sales ou mouillées, plein soleil, bruit ? | Taille des zones tactiles, contrastes, retours sonores/vibrations. | 🟠 |
| U4 | Des techniciens ont-ils des difficultés particulières (vue, lecture, langue française) ? | Accessibilité : taille de texte, pictogrammes, vocabulaire. | 🟠 |
| U5 | Un technicien partage-t-il son téléphone ou plusieurs techniciens utilisent-ils le même appareil ? | Gestion de la session et des données locales. | 🟠 |
| U6 | Quelle formation est prévue au déploiement ? Quel niveau de simplicité attendez-vous (nombre de touches pour clôturer une intervention) ? | Cible mesurable pour l'ergonomie. | 🟢 |

## 3. Contraintes techniques

| # | Question | Pourquoi on la pose | Prio |
|---|----------|---------------------|------|
| T1 | Hors ligne : quelles données doivent être disponibles sans réseau (planning du jour seulement, J+1, historique client) ? Quelles actions doivent être possibles ? | Dimensionne le cache local et la file de synchronisation. | 🔴 |
| T2 | Si un même dossier est modifié hors ligne par le technicien et en même temps par le planificateur, qui aura la decision finale ? | Gestion des conflits de synchronisation. | 🔴 |
| T3 | Combien de photos par intervention en moyenne, et quelle qualité attendue ? Y a-t-il une limite de taille ? | Stockage local, compression, durée de synchro. | 🟠 |
| T4 | « Temps réel » pour les planificateurs : quel délai est acceptable (instantané, 1 min, 5 min) ? Faut-il suivre la position GPS du technicien ? | Évite de sur-dimensionner (WebSocket vs simple envoi du statut). | 🟠 |
| T5 | La notification « technicien en route » : quel contenu, quel moment (au clic sur « en route » ?), qui est responsable de l'envoi (appli ou back-office) ? | Périmètre : l'envoi est simulé, mais le déclencheur doit être défini. | 🟠 |
| T6 | Existe-t-il déjà un SI (logiciel de planning, facturation, annuaire) avec lequel l'API doit dialoguer ? Un SSO ? | Format de l'API, authentification. | 🟠 |
| T7 | Faut-il publier l'appli sur les stores (App Store, Play Store) ou la diffuser en interne (MDM, APK) ? | Impact sur le build, EAS, et le calendrier. | 🟢 |
| T8 | Le « printemps » est-il une date ferme ? Quel budget et quelles priorités si on doit couper du périmètre ? | Arbitrage MoSCoW. | 🟠 |

## 4. Données et RGPD

| # | Question | Pourquoi on la pose | Prio |
|---|----------|---------------------|------|
| D1 | Quelles données personnelles du client sont affichées au technicien (nom, adresse, téléphone, code d'accès, informations de santé ou de vulnérabilité) ? | Minimisation des données (art. 5 RGPD). | 🔴 |
| D2 | Combien de temps conserver les bons, photos et signatures ? Et sur le téléphone du technicien, combien de temps après la synchronisation ? | Durée de conservation, purge locale. | 🔴 |
| D3 | Les photos peuvent-elles montrer des personnes ou l'intérieur d'un logement ? Que doit-on faire des photos prises par erreur ? | Risque RGPD, droit à l'effacement. | 🟠 |
| D4 | Le client doit-il être informé de la collecte (mention sur le bon, consentement à la signature) ? Qui est le DPO ou référent RGPD ? | Mentions légales à prévoir dans l'appli. | 🟠 |
| D5 | Que se passe-t-il si un téléphone est perdu ou volé ? Chiffrement local, verrouillage, effacement à distance ? | Sécurité des données hors ligne. | 🔴 |
| D6 | La signature a-t-elle une valeur probante attendue (horodatage, géolocalisation, empreinte du document) en cas de litige ? | Données à enregistrer avec la signature. | 🟠 |
| D7 | Le numéro de téléphone du client pour le SMS est-il fourni par le back-office ? A-t-on le consentement pour ce SMS ? | Base légale de la notification. | 🟠 |

---

## Questions à poser en priorité (si l'entretien est court)

M1, M2, M3, M4, M10, T1, T2, D1, D2, D5, U2.
