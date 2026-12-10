---
name: profil
description: Établit et tient à jour le profil administratif de l'utilisateur (âge, foyer, logement, activité, ressources, patrimoine, projets) en le déduisant de sa collection de documents officiels, et ne lui pose que les questions auxquelles aucun document ne répond. À utiliser dès que l'utilisateur veut savoir à quelles aides il a droit, préparer une simulation, remplir un simulateur ou un formulaire de demande, mettre à jour sa situation (déménagement, nouvel emploi, création d'entreprise, naissance…), ou dès qu'un autre skill a besoin de sa situation — même s'il ne prononce pas le mot « profil ».
---

# Profil : la situation de l'utilisateur, tirée de ses documents

Le profil est la fiche que les simulateurs et les demandes d'aide réclament : âge, foyer, logement, activité, ressources, patrimoine, projets. Ce skill la remplit à partir de la collection de documents officiels tenue par le skill `dossier`, pour éviter de demander à l'utilisateur ce que ses papiers disent déjà. Il ne cherche pas d'aide : c'est le travail du skill `recherche`, qui lit ce profil.

## Où sont les choses

Dans ce skill, `<clé>` désigne la valeur de cette clé dans `perso/config.md`.

| Quoi | Où |
|---|---|
| Configuration | `perso/config.md` à la racine du projet, à lire en premier (s'il manque, le skill `dossier` le crée) |
| Collection de documents | `<coffre_local>/<dossier_documents>/` et son `index.md` (rapatriés depuis Proton Drive par le skill `dossier`) |
| Profil | `<coffre_local>/<dossier_documents>/profil.md` (modèle : `assets/profil-modele.md`) |
| Copie de référence | Proton Drive, `<racine_distante>/<dossier_documents>/profil.md` |

Le profil vit dans la collection parce qu'il en dérive et qu'il contient les mêmes données sensibles.

## Déroulé

### 1. Partir d'une collection à jour

Rapatrier la collection depuis Proton Drive (même commande que l'étape 3 du skill `dossier`). Lire `index.md`. Si des documents dont le profil dépend sont périmés (avis d'impôt, attestations, justificatif de domicile), le signaler et proposer de lancer d'abord `dossier` ; continuer avec ce qui existe si l'utilisateur préfère.

### 2. Extraire

Partir du profil existant s'il y en a un, sinon du modèle. Pour chaque champ du modèle, chercher la valeur dans les documents listés dans sa colonne « Où chercher ». Ouvrir les PDF et les images, pas seulement leurs noms.

Chaque valeur renseignée porte sa source : le fichier de la collection et la date du document. Une valeur sans document derrière n'est pas une donnée, c'est une supposition : laisser le champ vide plutôt que deviner.

Les champs calculés (âge, ancienneté de l'entreprise, durée depuis la fin d'inscription à France Travail) se calculent avec la date du jour et citent les champs dont ils dérivent.

Quand deux documents se contredisent (deux adresses, deux situations familiales), retenir le plus récent, et noter l'écart dans la section « Écarts » : un organisme qui croise les pièces le verra aussi.

Lors d'une mise à jour, ne retoucher que les champs dont la source a changé dans l'index ou dont la validité est dépassée.

### 3. Demander ce qui manque

Rassembler les champs restés vides et les champs déclaratifs (projets, situations particulières). Poser les questions par lots de quatre au plus, avec des réponses à choisir quand c'est possible. Chaque question dit en une phrase à quoi elle sert, et propose toujours « je préfère ne pas répondre » pour les sujets intimes (santé, handicap, vie de couple).

Une réponse de l'utilisateur a pour source « déclaré le AAAA-MM-JJ » et reste valable 6 mois : sa situation peut changer sans qu'aucun document ne le montre.

Ne pas reposer une question dont la réponse déclarée est encore valable.

### 4. Écrire et envoyer

Écrire `profil.md` selon le modèle, puis l'envoyer dans Proton Drive avec la commande d'envoi du skill `dossier` (étape 7) et vérifier sa présence par `filesystem list`.

### 5. Rendre compte

Dans la conversation, résumer la situation en quelques lignes lisibles par l'utilisateur (statut, logement, niveau de ressources, projets) sans recopier de numéro d'identification, et lister les écarts et les champs encore vides. Les montants restent dans le fichier ; en citer un seulement si l'utilisateur le demande.

## Confidentialité

Le profil réunit en un fichier ce que les documents dispersent : c'est le fichier le plus sensible de la collection. Il ne va nulle part ailleurs que dans `<coffre_local>` et Proton Drive. Les numéros d'identification (fiscal, sécurité sociale, document d'identité, IBAN) n'y figurent pas : le profil renvoie au document qui les contient.
