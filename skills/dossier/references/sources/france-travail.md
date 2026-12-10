---
source: france-travail
nom: francetravail.fr — espace personnel
url: https://www.francetravail.fr/
public: particulier
connexion: FranceConnect, ou identifiant et mot de passe saisis par l'utilisateur
verifiee: oui (2026-12-10)
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| avis-situation | Avis de situation | emploi/ | AAAA-MM-avis-situation.pdf | 1 mois après la date du document | preuve d'inscription, aides à la mobilité, tarifs réduits |
| attestation-paiement | Attestation de paiement (dernier mois) | emploi/ | AAAA-MM-attestation-paiement.pdf | 1 mois après la date du document | montant des allocations, ressources |
| periodes-inscription | Attestation de périodes d'inscription | emploi/ | AAAA-MM-periodes-inscription.pdf | 3 mois après la date du document | aides à la création d'entreprise, formation |

## Chemin

1. Ouvrir https://candidat.francetravail.fr/espacepersonnel/ : redirige vers authentification-candidat.francetravail.fr, connexion par l'utilisateur.
2. Accueil → « Mes accès directs » → « Demander une attestation » (`/attestationusager/`).
3. « Consulter mes 10 dernières attestations » : téléchargement des attestations déjà demandées. Sinon « Demander une attestation » : formulaire à faire approuver.
4. Accès direct au formulaire : https://candidat.francetravail.fr/candidat/situationadministrative/suiviinscription/attestation/mesattestations/true (la session est reprise sans ressaisie si l'utilisateur est déjà connecté dans Chrome).
5. Attestation de paiement : « Attestation » = « Attestation de paiement » → « Type » = « Dernier Paiement », « Douze Derniers Mois », « Sur Un Mois » ou « Choix De Periode » → pour « Choix De Periode », deux champs « Date de début » et « Date de fin » au format mm/aaaa → « Valider » → récapitulatif → « Télécharger l'attestation (PDF) ». Fichier `paiement.pdf`, une page.

## Notes de terrain
- Sans inscription en cours, la source donne peu : à confirmer avec l'utilisateur avant de la garder active. L'attestation de paiement reste disponible après la fin d'inscription.
- 2026-12-09 : chemin réel de la demande : « Demander une attestation » → « Autres attestations » → page `/candidat/situationadministrative/suiviinscription/attestation/mesattestations/true` → liste « Attestation » (caisse de retraite, fiscale, périodes d'inscription, paiement, périodes indemnisées, prélèvement à la source) → « Valider » → récapitulatif avec « Télécharger l'attestation (PDF) » (immédiat) ou « Recevoir l'attestation par courrier ». Le type « périodes d'inscription » ne demande pas de période. Fichier `attestation_des_periodes_inscription.pdf`.
- 2026-12-10 : l'attestation de paiement donne le total versé sur la période demandée (avec dates du premier et du dernier versement) mais ne détaille que les **6 derniers paiements** de cette période. Pour un détail mois par mois, demander des périodes de 5 à 6 mois au plus (ex. 01/AAAA → 06/AAAA), puis une période large pour le total. Aucune case d'engagement ni condition à accepter.
- 2026-12-10 : un virement de France Travail sur un relevé bancaire n'est pas forcément de l'ARE : vérifier qu'il figure dans l'attestation de paiement avant de le compter comme allocation.
