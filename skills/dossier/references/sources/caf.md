---
source: caf
nom: caf.fr — Mon Compte
url: https://www.caf.fr/
public: particulier
connexion: FranceConnect, ou numéro de sécurité sociale et mot de passe saisis par l'utilisateur
verifiee: oui (2026-12-09)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| attestation-paiement | Attestation de paiement (dernier mois) | caf/ | AAAA-MM-attestation-paiement.pdf | 1 mois après la date du document | prestations perçues, composition du foyer |
| quotient-familial | Attestation de quotient familial | caf/ | AAAA-MM-quotient-familial.pdf | 3 mois après la date du document | tarifs sociaux, aides locales, cantine, loisirs |

## Chemin

1. Ouvrir https://wwwd.caf.fr/wps/myportal/caffr/moncompte/tableaudebord : redirige vers `connect.caf.fr` (identifiants Caf ou FranceConnect, puis code d'authentification multifacteur), connexion par l'utilisateur.
2. Tableau de bord « Mon compte allocataire » → bloc « Mes paiements et mes droits » → lien « Mes attestations » (`/wps/myportal/caffr/moncompte/mesattestations`).
3. « Choisir mon attestation » : Attestation de paiement / Attestation montant net social / Attestation de quotient familial ; puis « Pour quelle période ? » : mois précédent ou autre période (24 derniers mois). La validation génère le PDF : formulaire à faire approuver.

## Notes de terrain

- Avant de générer une attestation, regarder le tableau de bord : s'il n'affiche aucun paiement ou pas de quotient familial, les attestations risquent d'être vides.
- Le tableau de bord propose aussi « Télécharger mon relevé de compte » du mois précédent (hors fiche).
