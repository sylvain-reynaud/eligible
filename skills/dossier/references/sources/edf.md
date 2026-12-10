---
source: edf
nom: edf.fr — espace client particulier
url: https://particulier.edf.fr/fr/accueil/espace-client.html
public: particulier
connexion: adresse e-mail et mot de passe saisis par l'utilisateur
verifiee: oui (2026-12-10)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| justificatif-domicile | Justificatif de domicile (attestation téléchargeable), sinon dernière facture | logement/ | AAAA-MM-justificatif-domicile.pdf | 3 mois après la date du document | justificatif de domicile pour toute demande et pour les aides locales |
| derniere-facture | Dernière facture d'électricité | logement/ | AAAA-MM-facture-edf.pdf | 3 mois après la date du document | justificatif de domicile de secours, montant des charges d'énergie (chèque énergie, aides au logement) |

L'adresse du justificatif doit être celle du bail en cours (`logement/bail.pdf`). Si elle diffère, le signaler au lieu de ranger le document comme justificatif de domicile.

## Chemin

1. Ouvrir https://particulier.edf.fr/fr/accueil/espace-client.html. L'accueil affiche ses menus même sans session ; la connexion (https://espace-client.edf.fr/sso/XUI/, e-mail puis mot de passe) n'apparaît qu'au clic sur une rubrique. Connexion par l'utilisateur.
2. Menu « Documents » → page `/fr/accueil/espace-client/mes-documents.html`, onglets : Attestation de contrat, Factures, Calendriers de paiement, Mandats, Conditions de vente.
3. Onglet « ATTESTATION DE CONTRAT » (`#/attestation-contrat`) : bloc « Besoin d'un justificatif de domicile ? » → « Télécharger ». Pas de formulaire ; l'attestation est datée du jour.
4. Onglet « FACTURES » (`#/factures`) : liste par année → « Télécharger » sur la dernière facture.
5. Les deux liens ouvrent le PDF dans un nouvel onglet (`blob:`) dans la visionneuse de Chrome : cliquer l'icône de téléchargement en haut à droite. Le fichier arrive dans Téléchargements sous un nom aléatoire (`<uuid>.pdf`), parfois après plusieurs dizaines de secondes.

## Notes de terrain

- 2026-12-10 : l'attestation de contrat porte le nom du ou des titulaires du contrat et l'adresse du lieu de consommation. Elle sert de justificatif de domicile.
- 2026-12-10 : avec un contrat mensualisé, il n'y a qu'une facture par an : la dernière facture a souvent plus de 3 mois et ne vaut pas justificatif de domicile. Préférer l'attestation de contrat, régénérable à tout moment.
- Pendant le téléchargement, le fichier porte un nom temporaire `.com.google.Chrome.XXXXXX` avant d'être renommé : attendre.
