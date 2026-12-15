# Journal des modifications

Les fichiers publiés ne sont jamais retirés : chaque version ajoute ou corrige, sans casser l'existant.


## 2026-12-15 (pages éditeur)
- Fichiers `.grist` : les pages qui ouvrent un widget en mode éditeur s'appellent désormais « Éditeur … » (par exemple *Éditeur de l'annuaire*), comme les pages *Éditeur des indicateurs* ou *Éditeur des ressources*. Les pages de lecture (catalogue, tableau de bord) gardent leur nom. Seul le nom des pages change : un document déjà installé n'est pas touché.

## 2026-12-14 (volets des projets)
- Fichiers `espace-collaboratif.grist` et `espace-collaboratif-exemple.grist` mis à jour par la migration de grist-projet : table `Volets`, colonne `Actions.Volet`, droits d'écriture par volet, visibilité « Fiche seule » et ses règles d'accès. L'exemple contient trois volets fictifs. Aucune donnée retirée ni renommée. Un document déjà installé se met à jour depuis le bandeau du widget projet.

## 2026-12-03 (statistiques de visite, émargement)
- Les widgets de l'espace ont un onglet *Statistiques* : visites des pages du document, sans rien qui identifie une personne.
- L'onglet *Émargement* d'une réunion (grist-reunion) note les présents pendant la séance ; sans table `Presences`, il propose de la créer.
- Les fichiers `.grist` ne changent pas : les nouveautés viennent des widgets.

## 2026-12-02 (espace relié d'emblée)
- Fichiers `.grist` reliés d'emblée : colonnes de lien vers l'annuaire (points, actions, réunions, propositions, votants) et `Actions_reunion.Projet`. Origine « Idée issue d'une consultation » ajoutée aux projets. Exemple : les personnes citées dans les réunions ont maintenant leur fiche dans l'annuaire.

## 2026-11-28 (document public)
- Sécurité : si le document est rendu public (page publique d'un outil), un visiteur sans compte ne lit plus, par l'API de Grist, les adresses des personnes, ni les actions, le journal et les documents des projets. Règles d'accès ajoutées aux deux fichiers `.grist`, en tête des règles de chaque table.
- Même règle que dans espace-communaute pour les ressources non publiées du catalogue.
## 2026-11-28 (noms des éditeurs)
- Les pages de réglage s'appellent désormais « Éditeur des indicateurs », « Éditeur des ressources », « Éditeur de l'offre de service », « Éditeur du questionnaire » (au lieu de « Régler … » et « Concevoir le questionnaire »), et chaque vue de configuration a pour titre « Éditeur du widget ». Fichiers .grist (vide et exemple) et README mis à jour ; aucune table ni aucun réglage ne change.

## 2026-11-26 (correctifs des widgets)

### Corrigé
- Correctifs des widgets utilisés par cet espace, pris en compte sans rien réinstaller (rechargez la page) :
  - grist-projet : le filtre « État » de la banque et la liste « État » du formulaire de projet étaient masqués ;
  - style commun de configuration (grist-annuaire, grist-consultation, grist-projet, grist-reunion) : il ne masque plus que le badge « Enregistré » sur l'onglet de l'outil ;
  - grist-catalogue : « Vérifier l'accès public » explique précisément pourquoi un document n'est pas lisible (partage, règle d'accès, table introuvable, copie non enregistrée).

### Ajouté
- Brancher un outil sur un document qui a déjà ses propres tables (grist-reunion, grist-projet, grist-consultation, grist-annuaire) : si une table du même nom existe sans toutes les colonnes attendues, l'outil le signale et propose de les ajouter, avec le conseil de renommer d'abord une colonne qui porte la même information sous un autre nom. Rien à refaire dans cet espace : ses tables sont complètes.

## 2026-11-26 (suivi de projets et réunions)

### Modifié
- Fichiers `.grist` (vide et exemple) : la table `Reunions` a maintenant les colonnes `Projet` et `Notes`, donc l'onglet « Rendez-vous » de grist-projet fonctionne dès l'import, sans bouton à activer. Aucune autre table ni règle d'accès modifiée ; un document déjà importé n'est pas touché (le bouton « Activer l'onglet Rendez-vous » de grist-projet fait la même chose).
- Documentation : le widget grist-projet permet maintenant de choisir les champs affichés sur les cartes et les filtres de la banque, de reprendre une colonne déjà présente dans la table `Projets`, et d'ouvrir un onglet « Rendez-vous » sur la fiche d'un projet (Réglages > Rendez-vous, qui ajoute `Projet` et `Notes` à la table `Reunions`). Le widget grist-reunion propose alors « Projet lié » et « Notes ». Les widgets sont chargés par leur adresse : rien à réimporter, le fichier `.grist` est inchangé.

## 2026-11-26 (questionnaire enrichi)

### Modifié
- Documentation : le widget grist-questionnaire sait maintenant classer par ordre (glisser-déposer), proposer un tableau de choix, un choix « Autre », des bornes de choix, une réponse par défaut, un ordre aléatoire, des types lien, heure et date et heure, et intégrer image, son, vidéo et PDF. Ces options sont facultatives et déjà disponibles dans cet espace (le widget est lu à l'adresse stable `/v1/`). Aucun changement dans les fichiers `.grist`.

## 2026-11-25 (annuaire)

### Ajouté
- Page **Annuaire** ([grist-annuaire](https://github.com/lab17bis/grist-annuaire)) : recherche des personnes et des structures, fiches, doublons et fusion, import CSV, archivage et délai de conservation.
- Colonnes ajoutées aux tables existantes, sans rien renommer ni supprimer : `Personnes` (archivage, fusion, rôle gestionnaire de l'annuaire, réglages) et `Structures` (courriel, site, adresse si absente).
- Règles d'accès de l'annuaire : rôle « gestionnaire de l'annuaire », et aucune personne visible d'un visiteur anonyme.

## 2026-11-24

### Modifié
- Documentation : l'outil de consultation s'appelle désormais `grist-consultation` (ancien nom `grist-decision`).
- Les fichiers `.grist` à importer pointent vers `lab17bis.github.io/grist-consultation/v1/` (ancienne adresse `grist-decision`).
