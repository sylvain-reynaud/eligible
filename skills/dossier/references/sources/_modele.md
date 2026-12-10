---
source: identifiant-court
nom: Nom lisible du site
url: https://exemple.fr/
public: particulier | entreprise
connexion: comment l'utilisateur se connecte (FranceConnect, identifiant propre…)
verifiee: non
---

## Documents

| Id | Document | Dossier du coffre | Nom de fichier | Validité | Utilité |
|---|---|---|---|---|---|
| identifiant-document | Intitulé exact sur le site | dossier/ | AAAA-MM-nom.pdf | règle de péremption | à quoi il sert (archive, simulation, demande) |

## Chemin

Suite de clics depuis la page d'accueil connectée jusqu'au téléchargement.

## Notes de terrain

Pièges rencontrés, délais, particularités du site, valables pour tout utilisateur. Vide tant que la source n'a pas été visitée.

## Fiche publique et notes personnelles

Cette fiche est publique : elle décrit le site, jamais l'utilisateur.

- Aucune valeur personnelle dans la fiche (nom, adresse, e-mail, SIREN, URL d'une instance privée, employeur, montants, numéros). Renvoyer à la clé de `perso/config.md` qui la contient : « l'URL `sure_url` de perso/config.md », `<siren>` dans une URL, le motif `bulletins_motif`, la boîte `bulletins_source`.
- Ce qui ne vaut que pour l'utilisateur (état de son compte, ses montants, ses co-titulaires, ses adresses, les pièces qui lui manquent, les documents déjà récupérés) va dans `perso/notes/<source>.md`, même identifiant que la fiche, une entrée datée par visite.
- Quand une observation personnelle apprend quelque chose sur le site, écrire les deux : le fait daté dans `perso/notes/<source>.md`, la leçon générale, reformulée sans détail personnel, dans « Notes de terrain » ci-dessus.
- Lire `perso/notes/<source>.md` avant de visiter la source, s'il existe.
