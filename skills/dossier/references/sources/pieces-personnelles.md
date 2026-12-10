---
source: pieces-personnelles
nom: Pièces que seul l'utilisateur détient
url: aucune
public: particulier
connexion: aucune
verifiee: non
---

## Documents

Aucun site ne fournit ces pièces. Le skill ne les télécharge pas : il signale celles qui manquent et l'utilisateur les dépose dans `a-classer/` du dossier de documents (`dossier_documents` sous `coffre_local`, clés de perso/config.md). Au lancement suivant, les renommer et les ranger selon ce tableau.

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| piece-identite | Carte d'identité ou passeport (recto verso) | identite/ | piece-identite.pdf | date d'expiration du titre | toute demande |
| livret-famille | Livret de famille (si enfants ou mariage) | identite/ | livret-famille.pdf | permanent, à refaire si la famille change | aides familiales |
| rib | Relevé d'identité bancaire | identite/ | rib.pdf | permanent, à refaire si changement de banque | versement des aides |
| justificatif-domicile | Facture d'énergie, quittance de loyer ou attestation d'assurance habitation | logement/ | AAAA-MM-justificatif-domicile.pdf | 3 mois après la date du document | toute demande, aides locales |
| bail | Bail ou titre de propriété | logement/ | bail.pdf | permanent, à refaire si déménagement | aides au logement, rénovation |
| bulletins-salaire | Trois derniers bulletins de salaire (si salarié) | emploi/ | AAAA-MM-bulletin-salaire.pdf | 3 mois glissants | ressources récentes |

## Chemin

Aucun site. Avant de signaler une pièce manquante, la chercher dans les dossiers `pieces_existantes` de perso/config.md (dossiers déjà présents dans le stockage, par exemple pièces d'identité ou logement) et, si elle y est, la copier dans le coffre sous le nom prévu.

Si l'utilisateur indique qu'une de ces pièces est disponible en ligne (espace client d'un fournisseur d'énergie, coffre-fort de paie), créer une fiche source dédiée à partir de `_modele.md`.

## Notes de terrain
