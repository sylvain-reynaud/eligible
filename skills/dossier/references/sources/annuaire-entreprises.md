---
source: annuaire-entreprises
nom: Annuaire des Entreprises (données publiques)
url: https://annuaire-entreprises.data.gouv.fr/
public: entreprise
connexion: aucune, les documents sont publics
verifiee: oui (2026-12-09)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| avis-situation-sirene | Avis de situation au répertoire Sirene | entreprise/ | AAAA-MM-avis-situation-sirene.pdf | 3 mois après la date du document | preuve d'existence, code APE, date de création |
| extrait-rne | Extrait d'immatriculation au Registre national des entreprises | entreprise/ | AAAA-MM-extrait-rne.pdf | 3 mois après la date du document | équivalent du Kbis pour les demandes de subvention |

## Chemin

`<siren>` est la valeur de la clé `siren` de perso/config.md.

1. Ouvrir https://annuaire-entreprises.data.gouv.fr/entreprise/<siren> (aucune connexion).
2. En haut de la fiche : « Avis de situation » (lien direct vers le PDF INSEE, `api-avis-situation-sirene.insee.fr/identification/pdf/<SIRET du siège>`), téléchargeable directement.
3. « Extrait RNE » → page `/justificatif-immatriculation-pdf/<siren>` → bouton « Télécharger le justificatif d'immatriculation » (lien data.inpi.fr) : passer par le navigateur, le fichier arrive sous `Export_Portail_Data_<Nom>_Du_JJ-MM-AAAA.pdf`.

## Notes de terrain
- 2026-12-09 : l'extrait RNE n'est pas téléchargeable hors navigateur (data.inpi.fr renvoie une page HTML à un client sans session) ; l'INPI peut mettre plusieurs minutes à répondre.
