# Simulateurs et catalogues d'aides

Adresses indicatives : les sites officiels changent souvent d'URL. Partir de la page d'accueil si le lien direct ne répond plus, et corriger ce fichier avec ce qui a fonctionné (section « Notes de terrain » en bas).

## Particulier

| Id | Site | Ce qu'il couvre | Quand le retenir | Données saisies |
|---|---|---|---|---|
| mesdroitssociaux | https://www.mesdroitssociaux.gouv.fr — « Estimer mes droits » (anonyme) | Simulateur général : RSA, prime d'activité, aides au logement, CSS, allocations familiales, bourses… | Toujours : c'est la vue d'ensemble | âge, situation familiale, logement et loyer, ressources des 3 et 12 derniers mois, statut d'activité |
| caf-prime-activite | https://www.caf.fr — « Faire une simulation » → prime d'activité | Montant précis de la prime d'activité | Salarié ou indépendant avec revenus modestes | composition du foyer, salaires des 3 derniers mois, revenus d'indépendant, autres ressources, loyer |
| caf-logement | https://www.caf.fr — « Faire une simulation » → aide au logement | APL, ALS, y compris colocation | Locataire | loyer et part de colocation, commune, ressources N-2 |
| 1jeune1solution | https://www.1jeune1solution.gouv.fr/mes-aides | Aides réservées aux moins de 30 ans : logement, mobilité, emploi, formation, santé | Moins de 30 ans | âge, situation, logement, ressources, projet |
| cheque-energie | https://www.chequeenergie.gouv.fr — « Suis-je éligible ? » | Chèque énergie | Toujours, si un avis d'impôt est dans le coffre | revenu fiscal de référence, nombre de parts |
| action-logement | https://www.actionlogement.fr | Visale (garantie de loyer), Mobili-Jeune, aide à la mobilité professionnelle | Salarié du privé, déménagement ou entrée récente dans le logement | âge, contrat de travail, date d'entrée dans le logement, ressources |

## Entreprise et indépendant

| Id | Site | Ce qu'il couvre | Quand le retenir | Données saisies |
|---|---|---|---|---|
| les-aides | https://www.les-aides.fr (réseau des CCI) | Catalogue national et local d'aides aux entreprises, filtré par activité et localisation | Entreprise active ou projet de développement | SIREN ou code APE, commune du siège, effectif, projet |
| aides-entreprises | https://aides-entreprises.fr | Catalogue de financements publics (subventions, prêts d'honneur, garanties) | Entreprise active ou projet de développement | code APE, région, projet |
| bpifrance-creation | https://bpifrance-creation.fr | Guides et aides à la création et au développement : prêts d'honneur, garanties, concours | Micro-entreprise jeune ou projet de développement | aucune (lecture des pages) |
| urssaf-independant | https://www.urssaf.fr et https://www.autoentrepreneur.urssaf.fr | Aides de l'action sociale des indépendants (aide financière exceptionnelle, aide aux cotisants en difficulté), cumul salariat et micro | Micro-entrepreneur avec des difficultés de trésorerie | aucune pour la lecture |

## Aides locales

La région, le département, l'intercommunalité et la commune ont chacun leurs propres dispositifs (aides aux entreprises et aux créateurs, prêts d'honneur des plateformes Initiative, aides à l'énergie, à la mobilité, au logement). Pour chacun des échelons du `territoire` de perso/config.md (domicile, et siège s'il est ailleurs) :

- chercher le site de la collectivité et sa rubrique économie ou aides, l'agence régionale de développement économique, la plateforme Initiative qui couvre la commune ;
- lire les fiches des dispositifs, en recoupant avec les-aides.fr et aides-entreprises.fr, qui datent leurs fiches ;
- noter dans perso/notes/aides-locales.md chaque site, ses URL utiles, les dispositifs trouvés et leurs conditions, et ce qui a marché ou non à la lecture.

Relire perso/notes/aides-locales.md avant de chercher : les sites déjà repérés y figurent.

Pour trouver l'intercommunalité d'une commune, utiliser BANATIC : `https://www.banatic.interieur.gouv.fr/commune/<code INSEE>-<Nom>`. Une recherche web peut donner une réponse fausse.

## Situations à vérifier sur pièces, sans simulateur

| Situation | Ce qu'il faut confronter au profil |
|---|---|
| Fin de contrat de travail (CDD, mission, rupture, licenciement) | Droits au chômage (ouverture ou rechargement, prime de précarité), ARE ou ARCE en cas de création d'entreprise |
| Création ou reprise d'entreprise | ACRE, ARCE ou maintien de l'ARE, prêts d'honneur, aides régionales à la création |
| Cumul de plusieurs activités (salariat, activité indépendante) | Effet d'un revenu d'indépendant faible ou nul sur la prime d'activité et sur les cotisations |
| Déménagement ou transfert du siège | Une aide régionale ou locale exige-t-elle un domicile ou un siège dans la zone ? Aides à la mobilité et au logement (Visale, Mobili-Jeune, aide au logement à redemander) |
| Naissance ou adoption | Prestations de la Caf (prime à la naissance, allocation de base), mode de garde, nouvelle composition du foyer pour les autres aides |
| Séparation ou divorce | Nouvelle composition du foyer : aides au logement, prime d'activité, allocation de soutien familial |
| Départ à la retraite | Relevé de carrière, minimum vieillesse (ASPA), Complémentaire santé solidaire, aides au logement |

## Notes de terrain

### les-aides.fr

- 2026-12-10 : la recherche se fait en 2 étapes (thème, puis SIREN/SIRET ou localisation) dans un formulaire interactif. Aucune URL de recherche par APE ou par commune n'est exposée : pas de recherche possible sans navigateur.
- 2026-12-10 : sur l'accueil, un SIREN saisi seul à l'étape 2 n'est pas pris en compte (champ vidé, résultats non filtrés). Il faut le ressaisir dans le champ « Votre SIREN ou SIRET » de la page `https://les-aides.fr/aides` et valider avec Entrée. Le site complète alors seul la commune du siège et le secteur d'activité tiré du code APE. Ensuite, changer de thématique en remplaçant `domaine=` dans l'URL de résultat : 790 Création Reprise, 798 Développement commercial, 802 Investissement, 818 Difficultés de trésorerie, 862 Numérique. Avec le SIREN seul, les résultats sont surtout nationaux ou sans rapport (prévention CARSAT, carburant) : le filtre par thématique est indispensable. Les plateformes Initiative locales n'apparaissent pas dans les résultats. Pas de bandeau cookies visible ; un assistant « Ophelia » s'ouvre, à ignorer.
- 2026-12-10 : les fiches d'aides (`https://les-aides.fr/aide/<id>/<organisme>/<nom>.html`) se lisent bien avec WebFetch. Les fiches `.pdf` du même site sont compressées : télécharger le PDF puis le lire avec `pdftotext -layout`. La date « Mise à jour le » est à relever : certaines fiches datent de 2021 et contredisent la page de l'organisme.

### aides-entreprises.fr (CMA France)

- 2026-12-10 : le formulaire de recherche demande un navigateur. La recherche par numéro exige un SIRET à 14 chiffres, pas un SIREN. Par commune, l'autocomplétion attend le début du nom tapé sans accents (« Saint-Etienne » et non « Saint-Étienne ») puis un choix dans la liste.
- 2026-12-10 : l'URL de résultat est réutilisable : `https://aides-entreprises.fr/recherche?projets=…&natures=…&effectif=…&profils=…&territoire=<id>`. `natures` est le type d'aide (15 : prêt d'honneur), `effectif` la tranche d'effectif de l'entreprise, `profils` le secteur ou profil d'activité ; relever les valeurs dans l'URL après avoir coché les filtres. Le filtre « Prêt d'honneur » est le plus utile : il fait remonter la plateforme Initiative locale.
- 2026-12-10 : les fiches (`/aides/<id>`) portent une date de mise à jour, souvent plus récente que celles de les-aides.fr. Aucun bandeau cookies ; enregistrer un filtre demande un compte.

### Bpifrance

- 2026-12-10 : **bpifrance-creation.fr** : l'encyclopédie (`/encyclopedie/financements/lemprunt/microcredit-professionnel`) se lit bien. Pas de page officielle trouvée pour le prêt d'honneur Création-Reprise ; passer par la fiche les-aides.fr.
- 2026-12-10 : **Bpifrance Flash** : la page d'aide `aide.flash.bpifrance.fr` (critères d'éligibilité du Prêt Boost) se lit bien avec WebFetch. C'est la source qui montre l'exclusion des entreprises individuelles, que les fiches des catalogues ne mentionnent pas.

### Régions et plateformes Initiative

- 2026-12-10 : les pages « créer une entreprise » des régions listent souvent les opérateurs d'accompagnement sans montants, et les portails d'aides régionaux sont parfois des applications JavaScript, illisibles sans navigateur. Les fiches des dispositifs régionaux se lisent alors sur les-aides.fr.
- 2026-12-10 : le site de la plateforme Initiative locale donne des conditions de prêt d'honneur plus récentes que les-aides.fr (ancienneté de l'entreprise, critère emploi qui peut varier selon l'intercommunalité).

### Autres sites entreprise

- 2026-12-10 : **urssaf.fr** : ECONNRESET à chaque essai avec WebFetch. Pour l'AFE, lire la fiche les-aides.fr « ssi/aide-financiere-exceptionnelle-afe ».
- 2026-12-10 : **adie.org** : `/financer-mon-projet/` en 404 ; les conditions sont reprises par bpifrance-creation.fr.
- 2026-12-10 : **francetravail.fr** : l'article « ARE, ARCE, Acre… guide complet 2026 » (`/actualites/a-laffiche/2026/are-arce-acre-creer-son-entrepri.html`) est à jour.

### mesdroitssociaux.gouv.fr

- 2026-12-10 : `https://www.mesdroitssociaux.gouv.fr/simulateurs` → « Estimer plusieurs aides » ouvre `/dd1pnds-ria/#destination/simu-foyer` (6 étapes : foyer, situation, logement, ressources, patrimoine, résultat). Fermer le bandeau FranceConnect (« fermer »). Pièges : après la saisie du code postal, le premier clic sur « locataire » est avalé (la commune s'affiche) ; recliquer. Les ressources se saisissent par type (« Revenus d'activité » → cases salarié, micro-entrepreneur, demandeur d'emploi indemnisé), puis « préciser le montant pour les treize derniers mois » déplie un champ par mois ; le simulateur demande le RFR N-2 et les totaux de l'année N-2. Virgule décimale acceptée. Les saisies restent dans le stockage du navigateur mais une navigation directe vers une étape peut afficher un état incohérent : utiliser « Réinitialiser » puis refaire. Le résultat n'affiche que les aides accordées (pas de motif de refus). Le simulateur dédié « Aide au logement » de ce site exige FranceConnect : inutilisable en anonyme. Ne jamais cliquer « Faire la demande ».

### 1jeune1solution

- 2026-12-10 : `https://www.1jeune1solution.gouv.fr/mes-aides` renvoie vers `https://mes-aides.1jeune1solution.beta.gouv.fr/simulation/individu/demandeur/date_naissance` (une question par page, ~27 étapes). Les boutons radio sont cachés : cliquer sur le libellé. La largeur de la fenêtre change en cours de route : préférer les références d'éléments aux coordonnées. Revenus saisis mois par mois sur 13 mois (net social), le mois en cours en estimation. Chaque réponse se modifie ensuite par une URL directe (`/simulation/individu/demandeur/ressources/montants/allocations`, etc.) puis `/simulation/resultats` recalcule : pratique pour tester une variante. Questions d'intérêt (vélo, BAFA, formations sanitaires) : y répondre oui pour voir les aides locales. Ne pas cliquer « Recevoir les résultats par email/SMS » ni « Demander cette aide ».

### chequeenergie.gouv.fr

- 2026-12-10 : le simulateur anonyme est `https://guichet.chequeenergie.gouv.fr/guichetchq/verifier-mon-eligibilite` (lien « Simulateur d'éligibilité » de l'accueil). Choisir la campagne dans la liste (seule la campagne en cours est proposée), puis contrat d'électricité, nombre de personnes et RFR de l'avis N-1. Le lien « simulation personnalisée à partir de vos informations fiscales » demande une connexion : l'éviter.

### caf.fr

- 2026-12-10 : `https://www.caf.fr/allocataires/mes-services-en-ligne/faire-une-simulation` a des maintenances la nuit (annoncées de 1h30 à 3h00, heure de métropole) : passer de jour.

### actionlogement.fr

- 2026-12-10 : pas de simulateur anonyme ; lire `https://www.actionlogement.fr/moment-de-vie/demarrer-dans-la-vie-active`, `/garantie-visale-jeunes`, `/l-avance-loca-pass-jeunes`, `/l-aide-mobili-jeune`. `/aide-mobilite` renvoie une 404 ; l'aide « Mon job, Mon logement » n'apparaît plus dans la FAQ salarié (`/faq`). La recherche du site se fait par `/recherche?search_api_fulltext=<mots>`.

### Claude in Chrome

- 2026-12-10 : quand un autre agent travaille dans le même groupe d'onglets et ferme le dernier de ses onglets, le groupe entier disparaît et l'onglet en cours n'est plus accessible. Garder les simulations courtes ou recréer un groupe à soi dès le début.
