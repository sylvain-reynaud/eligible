---
stockage: proton-drive
racine_distante: "/my-files/Démarches"
dossier_documents: "Documents officiels"
dossier_aides: "Aides"
dossier_demandes: "Demandes"
coffre_local: "coffre"
sure_url: ""
bulletins_source: ""
bulletins_motif: ""
siren: ""
territoire:
  residence:
    commune: ""
    intercommunalite: ""
    departement: ""
    region: ""
  siege:
    commune: ""
    intercommunalite: ""
    departement: ""
    region: ""
pieces_existantes: []
---

# Configuration personnelle

Copier ce fichier en `perso/config.md` à la racine du projet, puis remplacer les valeurs par les vôtres. `perso/` reste hors du dépôt git.

| Clé | Rôle | Exemple |
|---|---|---|
| `stockage` | Outil de stockage du coffre de référence. | `proton-drive` |
| `racine_distante` | Dossier distant qui contient les trois dossiers ci-dessous. | `/my-files/Démarches` |
| `dossier_documents` | Dossier de la collection de documents officiels, sous `coffre_local` en local et sous `racine_distante` à distance. | `Documents officiels` |
| `dossier_aides` | Dossier des résultats de recherche d'aides, même règle. | `Aides` |
| `dossier_demandes` | Dossier des demandes et de leur suivi, même règle. | `Demandes` |
| `coffre_local` | Dossier local de travail, relatif à la racine du projet. Il doit rester hors de git. | `coffre` |
| `sure_url` | URL de l'instance Sure ; vide si pas de Sure. | `https://sure.exemple.fr/` |
| `bulletins_source` | Où trouver les bulletins de salaire. | `connecteur Gmail, compte professionnel` |
| `bulletins_motif` | Motif du nom du fichier de bulletin produit par le logiciel de paie (`MM` = mois, `AAAA` = année). | `Paies_MM_AAAA_NOM_PRENOM.pdf` |
| `siren` | SIREN de l'entreprise de l'utilisateur ; vide s'il n'en a pas. | `123456789` |
| `territoire` | Commune, intercommunalité, département et région de résidence ; bloc `siege` seulement si le siège de l'entreprise est ailleurs. | `Lyon`, `Métropole de Lyon`, `Rhône (69)`, `Auvergne-Rhône-Alpes` |
| `pieces_existantes` | Dossiers déjà présents sous `racine_distante` d'où reprendre les pièces personnelles. | `["Identité", "Logement"]` |

## Cette machine

Facultatif : particularités du poste qui aident les skills (verrouillage du trousseau après un redémarrage, bureau utilisé, commande à lancer pour que la fenêtre de déverrouillage du trousseau s'affiche).
