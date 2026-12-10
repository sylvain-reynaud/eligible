---
source: ameli
nom: ameli.fr — compte Assurance maladie
url: https://assure.ameli.fr/
public: particulier
connexion: FranceConnect, ou numéro de sécurité sociale et mot de passe saisis par l'utilisateur
verifiee: oui (2026-12-09)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| attestation-droits | Attestation de droits | sante/ | AAAA-MM-attestation-droits.pdf | 3 mois après la date du document | complémentaire santé solidaire, aides santé, inscription |
| attestation-ij | Attestation de paiement d'indemnités journalières (si arrêt sur les 12 derniers mois) | sante/ | AAAA-MM-attestation-ij.pdf | 3 mois après la date du document | ressources à déclarer pour les aides |

## Chemin

1. Ouvrir https://assure.ameli.fr/ : redirige vers ameliconnect.ameli.fr (numéro de sécurité sociale, mot de passe, puis code reçu par mail), connexion par l'utilisateur.
2. Accueil → bloc « Vos démarches en 2 clics » → « Attestation de droits » (`/compte/asdo/attestation-droits`) : champ « Attestation pour : » (bénéficiaire) puis bouton « Télécharger l'attestation de droits ». Le choix du bénéficiaire est un formulaire : le faire approuver.
3. Même bloc : « Attestation de paiement d'indemnités journalières » (formulaire avec période).

## Notes de terrain
- 2026-12-09 : le champ bénéficiaire est présélectionné s'il n'y en a qu'un. L'accueil signale les nouvelles attestations disponibles et liste les derniers paiements.
- 2026-12-09 : le clic sur « Télécharger l'attestation de droits » enregistre directement `AttestationDeDroits_AAAA-MM-JJ.pdf` dans Téléchargements. L'attestation indique elle-même une période de validité d'un an ; la fiche retient 3 mois pour les démarches.
