---
source: impots-pro
nom: impots.gouv.fr — espace professionnel
url: https://www.impots.gouv.fr/
public: entreprise
connexion: adresse e-mail et mot de passe de l'espace professionnel, saisis par l'utilisateur
verifiee: oui (2026-12-09)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| regularite-fiscale | Attestation de régularité fiscale | entreprise/ | AAAA-attestation-regularite-fiscale.pdf | jusqu'au 31 décembre de l'année du document | subventions, marchés publics |
| liasse-fiscale | Dernière liasse fiscale ou déclaration de résultats déposée | entreprise/ | AAAA-liasse-fiscale.pdf | jusqu'au dépôt de la suivante | aides conditionnées au chiffre d'affaires ou au résultat |

## Chemin

1. Ouvrir https://cfspro.impots.gouv.fr/ : redirige vers cfspro-idp.impots.gouv.fr (adresse électronique, mot de passe, captcha), connexion par l'utilisateur.
2. Page « Mes services » (`/mire/accueil.do`) : vérifier que le titre affiche « SIREN <siren> » (clé `siren` de perso/config.md) avant toute action.
3. « Consulter » → « Compte fiscal » (nouvel onglet, `/adelie2mapi/xhtml/accueil/accueil.xhtml`). Menus (au survol) : « Accès par impôt » (TVA, bénéfices selon le régime de l'entreprise > Déclarations, CFE, Taxe foncière), « Synthèses » (dettes fiscales, paiements), « Documents » (cessions de droits sociaux, taxes d'urbanisme).
4. Déclarations de résultat : Accès par impôt → la catégorie de bénéfices de l'entreprise (BNC, BIC, BA) → Déclarations.

## Notes de terrain
- L'attestation de régularité fiscale n'a pas d'entrée dédiée dans l'espace ni dans le compte fiscal : la chercher dans la messagerie de l'espace professionnel ou la demander à l'utilisateur.
- Un micro-entrepreneur ne dépose pas de liasse : ses dépôts apparaissent comme « Absence déclaration de résultat » et il n'y a rien à récupérer tant que ce régime dure.

### Deux comptes distincts sur impots.gouv (vérifié le 2026-12-09)

- **Espace particulier** (fiche `impots-gouv`) : https://cfspart.impots.gouv.fr/, identifiant = numéro fiscal personnel (13 chiffres) + mot de passe, ou FranceConnect. Tableau de bord « Bienvenue <PRÉNOM NOM> ». Foyer fiscal personnel : avis d'impôt sur le revenu, ASDIR, taxe foncière.
- **Espace professionnel** (fiche `impots-pro`) : https://cfspro.impots.gouv.fr/, identifiant = adresse électronique + mot de passe + captcha (pas de FranceConnect). Titre « <Civilité> <Nom> <Prénom> - SIREN <siren> » ; un sélecteur d'entreprise n'apparaît que si le compte gère plusieurs entreprises.
- Ce sont deux comptes séparés : identifiants et sessions différents, une connexion à l'un ne donne pas accès à l'autre.
- Ne pas les mélanger : l'espace professionnel contient lui aussi un menu « Taxe foncière > Avis d'imposition » (compte fiscal pro), à ne pas confondre avec la taxe foncière personnelle.
- Un avis d'impôt sur le revenu personnel se reconnaît à son type AVIS_IR_RG, au nom du ou des déclarants, au numéro fiscal de l'espace particulier et à l'absence de SIREN.
