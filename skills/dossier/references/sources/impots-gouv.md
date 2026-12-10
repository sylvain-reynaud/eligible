---
source: impots-gouv
nom: impots.gouv.fr — espace particulier
url: https://www.impots.gouv.fr/
public: particulier
connexion: FranceConnect, ou numéro fiscal et mot de passe saisis par l'utilisateur
verifiee: oui (2026-12-09)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| avis-imposition | Avis d'impôt sur le revenu (dernier) | impots/ | AAAA-avis-imposition-revenus-AAAA.pdf | jusqu'au 31 août suivant l'année de l'avis | revenu fiscal de référence, nombre de parts : presque toutes les aides sous condition de ressources |
| avis-imposition-n-1 | Avis d'impôt sur le revenu (année précédente) | impots/ | AAAA-avis-imposition-revenus-AAAA.pdf | permanent | aides qui demandent deux années de revenus |
| asdir | Avis de situation déclarative (ASDIR) | impots/ | AAAA-asdir.pdf | jusqu'à la parution de l'avis d'impôt | remplace l'avis entre la déclaration et l'été |
| taxe-fonciere | Avis de taxe foncière (si propriétaire) | impots/ | AAAA-taxe-fonciere.pdf | jusqu'au 30 septembre suivant | aides à la rénovation, justificatif de propriété |

## Chemin

1. Ouvrir https://cfspart.impots.gouv.fr/ : redirige vers la page d'authentification (numéro fiscal ou FranceConnect), connexion par l'utilisateur.
2. Tableau de bord (`/enp/accueilensupres.do`) → bloc « Derniers documents disponibles » → lien « Consulter tous vos documents » (`/enp/documents.do?n=0`).
3. Un onglet par année (2026, 2025, …). Dans chaque onglet : « Avis d'impôt AAAA sur les revenus AAAA-1 », la déclaration en ligne, et sous « Documents associés » l'« Avis de situation déclarative ».
4. Le lien de l'avis ouvre le PDF dans un nouvel onglet (`Affichage_Document_PDF?idEnsua=…`) dans la visionneuse de Chrome ; cliquer l'icône de téléchargement en haut à droite de la visionneuse. Le fichier arrive dans Téléchargements sous le nom `Avis_d_impot_AAAA_sur_les_revenus_AAAA.pdf`.

## Notes de terrain

- 2026-12-09 : le clic sur le lien n'enregistre pas le fichier, il l'ouvre seulement ; c'est le bouton de la visionneuse qui télécharge. Pendant quelques secondes le fichier porte un nom temporaire `.com.google.Chrome.XXXXXX` avant d'être renommé.
- La date du document est la « Date d'établissement » (première date de la page 1 de l'avis).
- Une fois l'avis paru (juillet), l'ASDIR de la même année est périmée : inutile de la télécharger.
- Un avis de taxe foncière n'apparaît dans l'espace que si l'utilisateur est propriétaire ; son absence est un indice qu'il ne l'est pas, à confirmer avec lui.

### Deux comptes distincts sur impots.gouv (vérifié le 2026-12-09)

- **Espace particulier** (fiche `impots-gouv`) : https://cfspart.impots.gouv.fr/, identifiant = numéro fiscal personnel (13 chiffres) + mot de passe, ou FranceConnect. Tableau de bord « Bienvenue <PRÉNOM NOM> ». Foyer fiscal personnel : avis d'impôt sur le revenu, ASDIR, taxe foncière.
- **Espace professionnel** (fiche `impots-pro`) : https://cfspro.impots.gouv.fr/, identifiant = adresse électronique + mot de passe + captcha (pas de FranceConnect). Titre « M <Nom> <Prénom> - SIREN <siren> » ; avec une seule entreprise, un seul dossier et pas de sélecteur d'entreprise.
- Ce sont deux comptes séparés : identifiants et sessions différents, une connexion à l'un ne donne pas accès à l'autre.
- Ne pas les mélanger : l'espace professionnel contient lui aussi un menu « Taxe foncière > Avis d'imposition » (compte fiscal pro), à ne pas confondre avec la taxe foncière personnelle.
- Un avis d'impôt sur le revenu personnel se reconnaît à son type AVIS_IR_RG, au nom du ou des déclarants, au numéro fiscal de l'espace particulier et à l'absence de SIREN.
