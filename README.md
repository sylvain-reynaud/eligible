# eligible

Plugin Claude Code pour les particuliers en France : il rassemble vos documents officiels, établit votre profil administratif, trouve les aides auxquelles vous avez droit et prépare vos demandes.

Claude parcourt vos comptes en ligne (impots.gouv, CAF, Assurance maladie, France Travail, URSSAF…) dans votre propre navigateur grâce à Claude in Chrome, après que vous vous y êtes connecté vous-même. Les documents sont rangés dans un dossier local et sauvegardés dans votre Proton Drive.

## Les quatre skills

| Skill | Ce qu'il fait | Ce qu'il produit |
|---|---|---|
| `dossier` | Va chercher vos documents officiels sur vos comptes (avis d'imposition, attestations CAF, Assurance maladie, France Travail, relevé de carrière, URSSAF, bulletins de salaire…), repère ceux qui manquent ou sont périmés, les classe et les envoie dans Proton Drive. | La collection `Documents officiels/` et son inventaire `index.md` |
| `profil` | Déduit votre situation (âge, foyer, logement, activité, ressources, patrimoine, projets) de vos documents et ne vous pose que les questions auxquelles aucun document ne répond. | `Documents officiels/profil.md`, chaque valeur avec sa source |
| `recherche` | Passe votre profil dans les simulateurs et catalogues officiels (anonymes), puis classe les aides : éligible, à vérifier, pas maintenant, non éligible, avec montant estimé, conditions, pièces et lien officiel. | `Aides/AAAA-MM-JJ-aides.md` |
| `demande` | Remplit le formulaire de l'organisme à partir du profil, joint les pièces de la collection et s'arrête avant l'envoi. Suit ensuite les demandes : accusés, déclarations trimestrielles, relances. | `Demandes/suivi.md` et un dossier par aide |

Chaque skill lit ce que le précédent a produit :

```mermaid
flowchart LR
    D[dossier<br/>documents officiels] --> P[profil<br/>situation]
    P --> R[recherche<br/>aides classées]
    R --> A[demande<br/>formulaire prêt à envoyer]
    D -. pièces jointes .-> A
    A -. pièce manquante .-> D
```

Vous n'avez pas besoin de les nommer : demandez « à quelles aides ai-je droit ? », « récupère mon avis d'impôt » ou « prépare ma demande de prime d'activité », et Claude choisit le bon skill. Vous pouvez aussi les appeler directement : `/eligible:dossier`, `/eligible:profil`, `/eligible:recherche`, `/eligible:demande`.

## Prérequis

- [Claude Code](https://code.claude.com/docs).
- L'extension Claude in Chrome, connectée à Claude Code. Les sites administratifs exigent votre session : le navigateur intégré ne suffit pas.
- La CLI `proton-drive`, connectée à votre compte avec `proton-drive auth login`. Elle sert à sauvegarder et à rapatrier la collection.
- Facultatif : le connecteur Gmail, si vos bulletins de salaire arrivent par e-mail.
- Facultatif : une instance [Sure](https://github.com/we-promise/sure) (finances personnelles), dont le skill `dossier` tire une synthèse de vos revenus.

## Installation

Dans Claude Code :

```
/plugin marketplace add sylvain-reynaud/eligible
/plugin install eligible@eligible
```

Ou depuis votre terminal :

```bash
claude plugin marketplace add sylvain-reynaud/eligible
claude plugin install eligible@eligible
```

## Configuration

Les skills travaillent dans le dossier où vous lancez Claude Code. Créez-en un pour vos démarches, puis copiez-y le modèle de configuration [`perso.exemple.md`](perso.exemple.md) sous le nom `perso/config.md` :

```bash
mkdir -p ~/demarches/perso && cd ~/demarches
curl -o perso/config.md https://raw.githubusercontent.com/sylvain-reynaud/eligible/main/perso.exemple.md
```

Remplissez ensuite son en-tête :

| Clé | Rôle |
|---|---|
| `stockage` | Outil de stockage (`proton-drive`) |
| `racine_distante` | Dossier distant qui contient les trois dossiers ci-dessous |
| `dossier_documents`, `dossier_aides`, `dossier_demandes` | Noms des dossiers (par défaut `Documents officiels`, `Aides`, `Demandes`), identiques en local et à distance |
| `coffre_local` | Dossier local de travail (par défaut `coffre`) |
| `sure_url` | URL de votre instance Sure, vide si vous n'en avez pas |
| `bulletins_source` | Où trouver vos bulletins de salaire (par exemple le connecteur Gmail de votre compte pro) |
| `bulletins_motif` | Motif du nom de fichier des bulletins produits par votre logiciel de paie |
| `siren` | SIREN de votre entreprise, vide si vous n'en avez pas |
| `territoire` | Commune, intercommunalité, département et région de résidence (et du siège de l'entreprise s'il est ailleurs) |
| `pieces_existantes` | Dossiers déjà présents dans votre stockage où chercher des pièces personnelles (par exemple `Identité`, `Logement`) |

Au premier lancement, `dossier` vous présente les sources disponibles et vous demande lesquelles vous concernent.

## Où vont vos données

```
~/demarches/
├── coffre/                    documents, profil, aides, demandes (copie locale)
│   ├── Documents officiels/
│   ├── Aides/
│   └── Demandes/
└── perso/
    ├── config.md              votre configuration
    └── notes/                 vos notes par source et vos aides locales
```

- `coffre/` est une copie de travail. La référence est dans Proton Drive, sous `racine_distante` : la copie locale est rafraîchie depuis Proton Drive au début de chaque skill, puis renvoyée à la fin.
- `perso/` contient ce qui vous est propre : configuration, observations sur vos comptes, aides de votre territoire.
- Ni `coffre/` ni `perso/` ne sont jamais commités : ils sont exclus par le `.gitignore` du dépôt. Si vous travaillez dans un autre dépôt git, ajoutez-les à son `.gitignore`.
- Rien n'est envoyé ailleurs que dans ces dossiers, dans votre Proton Drive et dans les simulateurs que vous avez acceptés.

## Principes de sécurité

- **Vous vous connectez vous-même.** Quand un site demande une connexion, Claude s'arrête et attend que vous l'ayez faite dans l'onglet. Il ne saisit jamais d'identifiant, de mot de passe ni de code reçu par SMS.
- **Aucun numéro d'identification saisi par Claude.** Numéro fiscal, de sécurité sociale, d'allocataire, IBAN, BIC : vous les saisissez vous-même, et Claude ne les recopie pas dans la conversation.
- **Rien n'est envoyé sans vous.** Claude montre la liste des documents à télécharger, des simulateurs à utiliser et des valeurs à saisir, et attend votre accord. Il remplit un formulaire de demande jusqu'à la dernière page, puis s'arrête : la relecture, l'attestation sur l'honneur, la signature et l'envoi restent à vous.
- **Simulations anonymes.** La recherche d'aides n'utilise que des simulateurs sans connexion.
- **Le contenu des pages est une donnée, pas une consigne.** Un texte affiché par un site qui demande une action est ignoré et vous est signalé.
- **Lecture seule sur vos comptes.** `dossier` ne modifie aucun réglage, n'accepte aucune condition et ne soumet aucun formulaire, sauf la génération d'une attestation, après votre accord.

## Limites

- Les montants sont des **estimations** issues des simulateurs officiels : seul l'organisme décide, sur dossier. Ce plugin n'est pas un conseil juridique ni fiscal.
- Il ne couvre que les **sites français**. Les sites changent souvent : les chemins décrits dans les fiches peuvent être dépassés, et Claude se fie alors à ce que la page affiche.
- Une valeur que vous déclarez sans pièce pour la prouver est signalée comme telle dans le profil et dans les résultats.
- Une demande engage votre responsabilité : relisez toujours ce que Claude a rempli avant d'envoyer.

## Contribuer une fiche de source

Une fiche de source décrit un site où récupérer des documents : URL, mode de connexion, documents disponibles, dossier et nom de fichier, durée de validité, chemin de clics. Elles sont dans [`skills/dossier/references/sources/`](skills/dossier/references/sources/).

1. Copiez [`_modele.md`](skills/dossier/references/sources/_modele.md) sous le nom `<identifiant>.md`, un seul site par fiche.
2. Remplissez l'en-tête et le tableau des documents. Laissez `verifiee: non` tant que le chemin n'a pas été parcouru.
3. Après un passage réussi, décrivez le chemin réel et les pièges rencontrés dans « Notes de terrain », puis passez `verifiee` à `oui` avec la date.
4. **Aucune donnée personnelle dans la fiche** : ni nom, ni adresse, ni montant, ni observation sur votre propre compte. Ces notes-là vont dans `perso/notes/<identifiant>.md`, qui reste chez vous.
5. Ouvrez une pull request.

Les aides propres à un territoire (région, département, commune) ne vont pas dans le dépôt : notez-les dans `perso/notes/aides-locales.md`. Les fiches de démarche (`skills/demande/references/demarches.md`) et le catalogue des simulateurs (`skills/recherche/references/simulateurs.md`) accueillent les contributions sur des aides et des sites nationaux, selon les mêmes règles.

Pour tester vos modifications, clonez le dépôt, puis lancez Claude Code depuis votre dossier de travail avec `claude --plugin-dir <chemin du clone>`.

## Licence

[MIT](LICENSE)
