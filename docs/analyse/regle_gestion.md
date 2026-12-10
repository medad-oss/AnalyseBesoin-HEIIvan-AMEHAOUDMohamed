# Thermia Terrain — Étape 1.5 et 1.6 : Règles de gestion et exigences non fonctionnelles

> Les règles marquées (H) reposent sur une hypothèse de travail à valider avec le client (voir `02-compte-rendu-entretien.md`).

## 1. Règles de gestion

| ID | Règle |
|----|-------|
| RG01 | Une intervention « Terminée » ou « Client absent » ne peut plus être modifiée par le technicien. |
| RG02 | Les statuts suivent l'ordre Planifiée → En route → Sur place → Terminée. « Client absent » est possible depuis « En route » ou « Sur place ». Aucun retour en arrière n'est autorisé. |
| RG03 | Un technicien ne voit que les interventions qui lui sont affectées. |
| RG04 | Un technicien ne peut avoir qu'une seule intervention « En route » ou « Sur place » à la fois (H). |
| RG05 | Chaque changement de statut enregistre la date et l'heure de l'appareil. |
| RG06 | Pour passer à « Terminée », le compte rendu doit être renseigné. |
| RG07 | Pour passer à « Terminée », il faut une signature du client avec nom du signataire, ou, en cas de refus, un motif de refus renseigné (H). |
| RG08 | Une pièce utilisée a une désignation non vide et une quantité entière strictement positive (H). |
| RG09 | « Client absent » exige un motif de saisie (H). |
| RG10 | Les photos et la signature sont rattachées à une seule intervention et horodatées. |
| RG11 | Toute action effectuée hors ligne est enregistrée localement d'abord, puis envoyée dans l'ordre chronologique. Un identifiant unique par action évite les doublons. |
| RG12 | Si une intervention est déjà clôturée côté serveur, une modification venant de l'appli est refusée et le technicien en est informé (H). |
| RG13 | Une déconnexion avec des données non synchronisées doit être confirmée et ne supprime pas ces données. |
| RG14 | Le SMS « technicien en route » est envoyé une seule fois par intervention, au premier passage en « En route » (H). |
| RG15 | Les données locales d'une intervention synchronisée sont purgées après un délai défini avec le client (H : 7 jours). |

## 2. Exigences non fonctionnelles

### Hors ligne et fiabilité
| ID | Exigence |
|----|----------|
| NF01 | Toutes les fonctionnalités du MVP sont utilisables sans réseau, planning du jour chargé à l'avance. |
| NF02 | Aucune donnée saisie n'est perdue en cas de coupure réseau, de fermeture ou de plantage de l'appli. Chaque saisie est persistée localement. |
| NF03 | La synchronisation reprend automatiquement au retour du réseau, avec nouvelle tentative en cas d'échec. |
| NF04 | L'état hors ligne ou en cours de synchronisation est toujours visible. |

### Accessibilité et ergonomie (usage avec des gants)
| ID | Exigence |
|----|----------|
| NF05 | Zones tactiles d'au moins 48 × 48 px, avec un espacement d'au moins 8 px entre deux zones. |
| NF06 | Contraste texte/fond d'au moins 4,5:1 (7:1 pour les actions principales) pour une lecture en plein soleil. |
| NF07 | Taille de texte de base d'au moins 16 pt, qui suit les réglages d'accessibilité du téléphone. |
| NF08 | Le statut n'est jamais indiqué par la couleur seule : il y a aussi une icône et un libellé. |
| NF09 | Une action principale par écran, parcours guidé, messages d'erreur en langage simple. |
| NF10 | Clôture d'une intervention en moins de 5 minutes pour un technicien peu à l'aise avec le numérique. |

### Sécurité
| ID | Exigence |
|----|----------|
| NF11 | Authentification par identifiant et mot de passe. Jeton de session à durée limitée. |
| NF12 | Les communications avec l'API passent en HTTPS (en production). |
| NF13 | Les données locales sensibles sont protégées (stockage sécurisé du jeton, appareil verrouillé). |
| NF14 | Aucun mot de passe n'est stocké en clair sur le téléphone. |

### RGPD
| ID | Exigence |
|----|----------|
| NF15 | Minimisation : seules les données nécessaires à l'intervention sont chargées sur le téléphone. |
| NF16 | Durée de conservation définie et purge automatique des données locales (RG15). |
| NF17 | Information du client sur la collecte des données (mention sur l'écran de signature). |
| NF18 | Les photos sont enregistrées dans l'espace de l'appli et non dans la galerie personnelle du technicien. |

### Compatibilité et performance
| ID | Exigence |
|----|----------|
| NF19 | Compatibilité Android 10+ et iOS 15+, avec un comportement équivalent sur les deux. |
| NF20 | Affichage de la liste du jour en moins de 2 secondes à partir des données locales. |
| NF21 | Les photos sont compressées avant envoi pour limiter le volume transféré. |
