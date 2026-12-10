---
source: sure
nom: Sure — finances personnelles (instance auto-hébergée)
url: clé sure_url de perso/config.md
public: particulier
connexion: adresse e-mail et mot de passe saisis par l'utilisateur
verifiee: oui (2026-12-09)
---

## Documents

Sure ne délivre pas de justificatif officiel. Il sert à produire une synthèse chiffrée, utile pour remplir les simulateurs et repérer les aides sous condition de patrimoine. Source à ignorer si `sure_url` est vide dans perso/config.md.

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| synthese-finances | Synthèse financière | finances/ | AAAA-MM-synthese-finances.md | 1 mois après la date du document | ressources mensuelles, épargne, charges de logement |
| export-donnees | Export des données, si l'instance le propose | finances/ | AAAA-MM-export-sure.zip | 1 mois après la date du document | source de la synthèse |

## Contenu de la synthèse

Écrire en clair, avec la date et la période couverte :

- soldes par compte, regroupés en comptes courants, épargne, placements, immobilier, dettes ;
- patrimoine net ;
- revenus des 12 derniers mois, par mois et par catégorie, avec la moyenne mensuelle ;
- salaires nets versés par l'employeur, mois par mois, en regroupant les acomptes d'un même mois : ils remplacent un bulletin de salaire manquant pour les simulateurs ;
- charges récurrentes de logement (loyer ou crédit, énergie, assurances) ;
- montants en euros, sans numéro de compte ni IBAN.

## Chemin

Lecture seule. Les chemins ci-dessous sont relatifs à l'URL `sure_url` de perso/config.md.

1. Ouvrir l'URL `sure_url` : redirige vers `/sessions/new` si la session a expiré (connexion par l'utilisateur).
2. Soldes par compte : `/accounts` (comptes synchronisés avec la banque, puis « Other accounts »).
3. Patrimoine net : tableau de bord `/` (bloc « Net Worth » et « Balance Sheet »).
4. Revenus et charges sur 12 mois : `/reports?period_type=custom&start_date=AAAA-MM-JJ&end_date=AAAA-MM-JJ` → « Monthly Breakdown » (revenus, dépenses par mois) et « Activity Breakdown » (montants par catégorie, revenus et dépenses).
5. Export : réglages → « Exports » (`/family_exports`).

## Notes de terrain

- 2026-12-09 : le bouton « New Export » lance la création d'un export, donc à faire valider par l'utilisateur avant de s'en servir. Sans export, la synthèse s'écrit depuis les rapports.
- Quand l'historique couvre moins de 12 mois, la moyenne sur 12 mois affichée par Sure est sous-estimée : calculer aussi la moyenne sur les mois réellement couverts.
- Des opérations peuvent rester « Uncategorized » ; les entrées de catégories de dépenses (Courses, Santé…) côté revenus sont des remboursements, pas des ressources.
- Le lien « Exports » de la barre latérale ne recharge pas toujours la page : naviguer directement vers l'URL.
- 2026-12-10 : pour isoler les revenus réguliers, passer par les transactions plutôt que par les rapports. Toutes les entrées : `/transactions?q[types][]=income&q[start_date]=AAAA-MM-JJ&q[end_date]=AAAA-MM-JJ&per_page=100` (tout tient sur une page). Par libellé : `q[search]=<nom de l'organisme ou de l'employeur>` isole un versant. Les virements de salaire ou d'allocation ne sont pas toujours catégorisés « Revenus » : filtrer par libellé, pas par catégorie. Un libellé bancaire ne suffit pas à qualifier une allocation : la confirmer par l'attestation de l'organisme.
- Si un salaire est versé en plusieurs fois, rattacher chaque versement à son mois de paie en le comparant au « Net payé » des bulletins dans emploi/.
- À exclure des ressources : virements entre particuliers, partages de dépenses, avoirs, remboursements de l'Assurance maladie et de la complémentaire santé, et écritures saisies à la main qui ne sont pas des revenus.
