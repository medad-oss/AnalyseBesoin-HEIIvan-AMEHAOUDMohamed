# Thermia Terrain — Étape 1.4 : Backlog de user stories

> Statuts d'une intervention (hypothèse à valider) : **Planifiée**, **En route**, **Sur place**, **Terminée**, **Client absent**.
> Priorités MoSCoW : Must, Should, Could, Won't. Les règles de gestion (RG) sont dans `05-regles-gestion-exigences-nf.md`.

## Vue d'ensemble

| ID | Titre | Priorité |
|----|-------|----------|
| US01 | Se connecter | Must |
| US02 | Voir les interventions du jour | Must |
| US03 | Consulter la fiche d'une intervention | Must |
| US04 | Signaler que je suis en route | Must |
| US05 | Signaler que je suis arrivé sur place | Must |
| US06 | Saisir le compte rendu | Must |
| US07 | Saisir les pièces utilisées | Must |
| US08 | Faire signer le client | Must |
| US09 | Clôturer l'intervention | Must |
| US10 | Déclarer un client absent | Must |
| US11 | Travailler sans réseau | Must |
| US12 | Synchroniser automatiquement au retour du réseau | Must |
| US13 | Prendre des photos | Should |
| US14 | Voir l'état de la synchronisation | Should |
| US15 | Prévenir le client par SMS quand je suis en route | Should |
| US16 | Se déconnecter | Should |
| US17 | Ouvrir l'itinéraire vers l'adresse | Could |
| US18 | Appeler le client depuis la fiche | Could |
| US19 | Recevoir le bon d'intervention en PDF | Won't (MVP) |
| US20 | Facturation, stocks, paiement en ligne | Won't (MVP) |

Total : 20 stories, dont 12 Must.

---

## US01 — Se connecter (Must)
**En tant que** technicien, **je veux** me connecter avec mes identifiants, **afin de** accéder uniquement à mes interventions.

**Critères d'acceptation**
1. **Given** un technicien avec un compte valide, **When** il saisit son identifiant et son mot de passe corrects, **Then** il accède à la liste de ses interventions du jour.
2. **Given** des identifiants incorrects, **When** il valide, **Then** un message d'erreur clair s'affiche et il reste sur l'écran de connexion.
3. **Given** un technicien déjà connecté qui rouvre l'application sans réseau, **When** son jeton est encore valide, **Then** il accède directement à ses données locales.

## US02 — Voir les interventions du jour (Must)
**En tant que** technicien, **je veux** voir la liste de mes interventions du jour classées par heure, **afin de** savoir où aller et dans quel ordre.

**Critères d'acceptation**
1. **Given** un technicien connecté avec des interventions planifiées, **When** il ouvre l'appli, **Then** la liste affiche pour chacune l'heure, le client, la ville et le statut.
2. **Given** qu'aucune intervention n'est planifiée aujourd'hui, **When** il ouvre la liste, **Then** un état « Aucune intervention aujourd'hui » s'affiche.
3. **Given** qu'il n'y a pas de réseau, **When** il ouvre la liste, **Then** les interventions déjà synchronisées s'affichent avec un indicateur « hors ligne ».

## US03 — Consulter la fiche d'une intervention (Must)
**En tant que** technicien, **je veux** ouvrir la fiche détaillée d'une intervention, **afin de** connaître l'adresse, le client et le travail à faire.

**Critères d'acceptation**
1. **Given** une intervention dans la liste, **When** le technicien la sélectionne, **Then** la fiche affiche l'adresse complète, le nom et le téléphone du client, le type de travail et les consignes d'accès.
2. **Given** la fiche ouverte, **When** le statut change, **Then** le statut affiché est mis à jour immédiatement.
3. **Given** une intervention terminée, **When** il ouvre la fiche, **Then** elle est affichée en lecture seule.

## US04 — Signaler que je suis en route (Must)
**En tant que** technicien, **je veux** passer l'intervention en « En route », **afin de** informer les planificateurs de mon avancement.

**Critères d'acceptation**
1. **Given** une intervention « Planifiée », **When** le technicien appuie sur « Je pars », **Then** son statut devient « En route » et l'heure est enregistrée.
2. **Given** qu'il n'y a pas de réseau, **When** il passe en route, **Then** le changement est enregistré localement et mis en file de synchronisation.
3. **Given** qu'une autre intervention est déjà « En route » ou « Sur place », **When** il tente de partir pour une nouvelle, **Then** l'appli lui demande de terminer ou clore la précédente (RG04).

## US05 — Signaler que je suis arrivé sur place (Must)
**En tant que** technicien, **je veux** indiquer que je suis arrivé, **afin de** tracer l'heure d'arrivée et débuter le compte rendu.

**Critères d'acceptation**
1. **Given** une intervention « En route », **When** il appuie sur « Je suis arrivé », **Then** le statut passe à « Sur place » avec l'heure d'arrivée enregistrée.
2. **Given** une intervention « Planifiée », **When** il veut indiquer son arrivée, **Then** l'appli l'autorise en enchaînant implicitement « En route » (RG02).
3. **Given** le statut « Sur place », **When** la fiche s'affiche, **Then** les actions « Compte rendu », « Photos » et « Signature » sont accessibles.

## US06 — Saisir le compte rendu (Must)
**En tant que** technicien, **je veux** noter ce que j'ai fait sur place, **afin de** remplacer le bon papier.

**Critères d'acceptation**
1. **Given** une intervention « Sur place », **When** il saisit un texte de compte rendu, **Then** le texte est sauvegardé localement automatiquement.
2. **Given** un compte rendu vide, **When** il tente de clôturer, **Then** la clôture est refusée avec un message (RG06).
3. **Given** que l'appli est fermée en cours de saisie, **When** il la rouvre, **Then** son brouillon est retrouvé.

## US07 — Saisir les pièces utilisées (Must)
**En tant que** technicien, **je veux** indiquer les pièces posées, **afin de** garder une trace pour la facturation.

**Critères d'acceptation**
1. **Given** une intervention « Sur place », **When** il ajoute une pièce avec désignation et quantité, **Then** elle apparaît dans la liste des pièces.
2. **Given** une pièce saisie, **When** il la modifie ou la supprime avant clôture, **Then** la liste est mise à jour.
3. **Given** une quantité nulle ou négative, **When** il valide, **Then** la saisie est refusée avec un message (RG08).

## US08 — Faire signer le client (Must)
**En tant que** technicien, **je veux** recueillir la signature du client sur l'écran, **afin de** valider la fin de l'intervention.

**Critères d'acceptation**
1. **Given** une intervention « Sur place », **When** le client signe et le technicien saisit son nom, **Then** la signature est enregistrée avec la date et l'heure.
2. **Given** une signature mal faite, **When** le technicien appuie sur « Effacer », **Then** la zone est vidée pour recommencer.
3. **Given** un client qui refuse de signer, **When** le technicien saisit un motif de refus, **Then** la clôture reste possible avec ce motif (RG07).

## US09 — Clôturer l'intervention (Must)
**En tant que** technicien, **je veux** voir un récapitulatif puis clôturer, **afin de** terminer proprement mon intervention.

**Critères d'acceptation**
1. **Given** un compte rendu et une signature (ou un motif de refus), **When** il valide le récapitulatif, **Then** le statut passe à « Terminée » et l'intervention est verrouillée (RG01).
2. **Given** qu'une donnée obligatoire manque, **When** il tente de clôturer, **Then** l'appli indique précisément ce qui manque.
3. **Given** qu'il n'y a pas de réseau, **When** il clôture, **Then** la clôture est enregistrée localement et placée en file de synchronisation.

## US10 — Déclarer un client absent (Must)
**En tant que** technicien, **je veux** déclarer le client absent, **afin de** que le planificateur puisse reprogrammer.

**Critères d'acceptation**
1. **Given** une intervention « En route » ou « Sur place », **When** il choisit « Client absent » et saisit un motif, **Then** le statut devient « Client absent » avec date et heure.
2. **Given** le statut « Client absent », **When** la donnée est synchronisée, **Then** le planificateur la voit dans le back-office (simulé).
3. **Given** une intervention « Client absent », **When** il rouvre la fiche, **Then** elle est en lecture seule (RG01).

## US11 — Travailler sans réseau (Must)
**En tant que** technicien, **je veux** continuer à utiliser l'appli en cave sans réseau, **afin de** ne pas perdre de temps ni de données.

**Critères d'acceptation**
1. **Given** que le réseau est coupé, **When** il consulte, saisit ou clôture une intervention, **Then** toutes les actions du MVP restent possibles.
2. **Given** qu'une action est effectuée hors ligne, **When** elle est validée, **Then** elle est enregistrée localement avant toute tentative d'envoi.
3. **Given** le mode hors ligne actif, **When** l'écran s'affiche, **Then** un bandeau clair l'indique.

## US12 — Synchroniser automatiquement (Must)
**En tant que** technicien, **je veux** que mes données soient envoyées dès que le réseau revient, **afin de** ne rien faire manuellement.

**Critères d'acceptation**
1. **Given** des actions en attente, **When** le réseau revient, **Then** elles sont envoyées dans l'ordre où elles ont été faites.
2. **Given** qu'un envoi échoue, **When** la synchronisation reprend, **Then** il est retenté sans doublon (RG11).
3. **Given** une intervention déjà clôturée côté serveur, **When** une modification arrive de l'appli, **Then** elle est rejetée et le technicien est prévenu (RG12).

## US13 — Prendre des photos (Should)
**En tant que** technicien, **je veux** photographier l'installation, **afin de** avoir une preuve en cas de litige.

**Critères d'acceptation**
1. **Given** une intervention « Sur place », **When** il prend une photo, **Then** elle est rattachée à l'intervention avec date et heure.
2. **Given** une photo prise, **When** il la supprime avant clôture, **Then** elle disparaît de l'intervention.
3. **Given** qu'il n'y a pas de réseau, **When** il prend une photo, **Then** elle est conservée localement et envoyée à la synchronisation.

## US14 — Voir l'état de la synchronisation (Should)
**En tant que** technicien, **je veux** voir ce qui est envoyé et ce qui attend, **afin de** être rassuré sur mes données.

**Critères d'acceptation**
1. **Given** des éléments en attente, **When** il ouvre l'écran de synchronisation, **Then** il voit la liste des actions avec leur état (en attente, envoyé, erreur).
2. **Given** une erreur de synchronisation, **When** il appuie sur « Réessayer », **Then** l'envoi est relancé.
3. **Given** qu'une synchronisation est en cours, **When** l'écran s'affiche, **Then** un indicateur de progression est visible.

## US15 — Prévenir le client par SMS (Should)
**En tant que** client, **je veux** recevoir un message quand le technicien est en route, **afin de** savoir quand il arrive.

**Critères d'acceptation**
1. **Given** une intervention passant à « En route », **When** la synchronisation réussit, **Then** l'appel d'envoi de SMS est déclenché (simulé dans le MVP).
2. **Given** qu'il n'y a pas de numéro valide, **When** le statut change, **Then** aucun SMS n'est envoyé et le technicien n'est pas bloqué.
3. **Given** un SMS déjà envoyé pour l'intervention, **When** le statut est resynchronisé, **Then** aucun second SMS n'est envoyé.

## US16 — Se déconnecter (Should)
**En tant que** technicien, **je veux** me déconnecter, **afin de** protéger mes données si je prête mon téléphone.

**Critères d'acceptation**
1. **Given** un technicien connecté, **When** il se déconnecte, **Then** il revient à l'écran de connexion.
2. **Given** des données non synchronisées, **When** il tente de se déconnecter, **Then** l'appli l'avertit avant de continuer (RG13).

## US17 — Ouvrir l'itinéraire (Could)
**En tant que** technicien, **je veux** ouvrir l'adresse dans mon appli de navigation, **afin de** gagner du temps.

**Critères d'acceptation**
1. **Given** la fiche d'une intervention, **When** il appuie sur l'adresse, **Then** l'appli de cartes du téléphone s'ouvre avec l'adresse.
2. **Given** qu'aucune appli de cartes n'est disponible, **When** il appuie, **Then** l'adresse reste copiable.

## US18 — Appeler le client (Could)
**En tant que** technicien, **je veux** appeler le client depuis la fiche, **afin de** le prévenir d'un retard.

**Critères d'acceptation**
1. **Given** un numéro de téléphone sur la fiche, **When** il appuie sur « Appeler », **Then** le composeur du téléphone s'ouvre avec le numéro.
2. **Given** l'absence de numéro, **When** la fiche s'affiche, **Then** le bouton est masqué.

## US19 — Recevoir le bon en PDF (Won't, MVP)
**En tant que** client, **je veux** recevoir mon bon d'intervention en PDF, **afin de** le conserver.
Écarté du MVP (hypothèse M9), à reconsidérer dans une version ultérieure.

## US20 — Facturation, stocks, paiement en ligne (Won't, MVP)
Hors périmètre fixé par le sujet.
