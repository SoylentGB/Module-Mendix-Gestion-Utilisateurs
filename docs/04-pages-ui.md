# Pages & UI Specification – Access Management Module

## Overview

Ce document décrit les pages de l'interface utilisateur du module de gestion des accès pour Mendix 10.8.

Toutes les pages respectent les guidelines Mendix Atlas UI.

---

## Pages List

| Page | Rôles | Description |
|---|---|---|
| AccessRequest_Overview | Tous | Liste des demandes |
| AccessRequest_NewEdit | Requestor | Création / modification |
| AccessRequest_Details | Tous | Consultation détaillée |
| MyPendingApprovals | Manager | Approbations en attente |
| AccessTeam_Worklist | AccessAdministrator | File de traitement |
| AccessDashboard | Tous | Tableau de bord |
| AuditLog_Overview | SecurityOfficer, ModuleAdministrator | Journal d'audit |
| ManagerApproval_Task | Manager | Page tâche workflow manager |
| AccessTeam_Task | AccessAdministrator | Page tâche workflow équipe accès |

---

## AccessRequest_Overview

**Rôles** : Tous (vue filtrée selon le rôle).

**Layout** : Atlas_Default.

### Composants

- **Header** : Titre "Mes Demandes d'Accès" + bouton "Nouvelle Demande" (rôle Requestor uniquement).
- **Barre de recherche** : Recherche par `RequestNumber`, `EmployeeId`, `LastName`.
- **Filtres** :
  - Statut (dropdown multi-select).
  - Type de demande (dropdown).
  - Période (date de/à).
  - Priorité.
- **Liste de données (DataGrid 2)** :

| Colonne | Attribut | Triable |
|---|---|---|
| N° Demande | RequestNumber | Oui |
| Type | RequestType | Oui |
| Utilisateur | RequestUser.LastName + FirstName | Oui |
| Statut | Status | Oui |
| Priorité | Priority | Oui |
| Date soumission | SubmittedDate | Oui |
| Actions | — | — |

- **Actions par ligne** : Voir détails (icône œil), Modifier si Draft.

---

## AccessRequest_NewEdit

**Rôles** : Requestor, AccessAdministrator.

**Layout** : Atlas_Default.

### Sections

#### Section 1 – Informations Générales

- `RequestType` : Dropdown (obligatoire).
- `Priority` : Dropdown.
- `BusinessJustification` : Zone de texte multi-lignes (obligatoire, max 2000 car).
- `Comments` : Zone de texte (optionnel).

#### Section 2 – Utilisateur Concerné

- `EmployeeId` : Champ texte + bouton "Rechercher dans le RH" (appelle `IVK_HR_GetEmployee`).
- `FirstName` : Champ texte (obligatoire).
- `LastName` : Champ texte (obligatoire).
- `Email` : Champ texte (obligatoire, validé).
- `Department` : Champ texte.
- `JobTitle` : Champ texte.
- `Company` : Champ texte.
- `Location` : Champ texte.

#### Section 3 – Rôles Demandés

Visible uniquement si `RequestType` = `AssignRole` ou `RemoveRole`.

- Liste des rôles avec possibilité d'ajout / suppression.
- Pour chaque rôle : `RoleName`, `RoleDescription`, `Action`, `System`.
- Bouton "Ajouter un rôle".

#### Section 4 – Boutons d'Action

- "Enregistrer en brouillon" → `MF_SaveDraft`.
- "Soumettre" → `MF_SubmitRequest` (avec confirmation).
- "Annuler" → retour liste sans sauvegarde.

---

## AccessRequest_Details

**Rôles** : Tous (contenu filtré selon le rôle).

**Layout** : Atlas_Default.

### Onglets

#### Onglet 1 – Demande

- Tous les champs `AccessRequest` en lecture seule.
- Détails `RequestUser`.
- Liste des `RequestedRole`.

#### Onglet 2 – Approbations

- Liste chronologique des `ApprovalDecision`.
- Colonnes : Date, Niveau, Décision, Décideur, Commentaires.

#### Onglet 3 – Tâches Workflow

- Liste des `WorkflowTask`.
- Colonnes : Nom, Statut, Assigné à, Date assignation, Date échéance.

#### Onglet 4 – Audit

- Liste des `AuditLog` associés.
- Colonnes : Date, Type événement, Utilisateur, Description.
- Visible uniquement pour SecurityOfficer et ModuleAdministrator.

---

## MyPendingApprovals

**Rôles** : Manager.

**Layout** : Atlas_Default.

### Composants

- **Header** : "Mes Validations en Attente" + compteur.
- **Liste de données** :

| Colonne | Description |
|---|---|
| N° Demande | RequestNumber |
| Demandeur | Nom du demandeur |
| Utilisateur concerné | RequestUser.LastName |
| Type | RequestType |
| Priorité | Priority |
| Date soumission | SubmittedDate |
| Délai restant | Calculé depuis SLA |

- **Panel de décision (à droite ou en bas)** :
  - Champ `Comments` obligatoire pour rejet / demande info.
  - Bouton "Approuver" (vert).
  - Bouton "Rejeter" (rouge, demande confirmation).
  - Bouton "Demander informations" (orange).

---

## AccessTeam_Worklist

**Rôles** : AccessAdministrator.

**Layout** : Atlas_Default.

### Composants

- **Onglets** :
  - Toutes les demandes en attente équipe accès.
  - Mes demandes en cours.
  - Toutes les demandes.

- **Liste de données** :

| Colonne | Description |
|---|---|
| N° Demande | RequestNumber |
| Demandeur | Nom |
| Utilisateur | RequestUser |
| Type | RequestType |
| Priorité | Priority |
| Statut | Status |
| Date soumission | SubmittedDate |
| Assigné à | WorkflowTask.AssignedTo |

- **Actions par ligne** :
  - "Prendre en charge" → assigne la tâche à l'utilisateur courant.
  - "Modifier" → ouvre la demande en édition.
  - "Approuver" → `MF_AccessTeamApprove`.
  - "Rejeter" → `MF_AccessTeamReject`.
  - "Voir" → ouvre le détail.

---

## AccessDashboard

**Rôles** : Tous (données filtrées selon le rôle).

**Layout** : Atlas_Default.

### Widgets

| Widget | Description | Source |
|---|---|---|
| KPI : Demandes ouvertes | Compteur | XPath Count |
| KPI : En attente manager | Compteur | XPath Count |
| KPI : En attente équipe accès | Compteur | XPath Count |
| KPI : Rejetées (30j) | Compteur | XPath Count |
| KPI : Complétées (30j) | Compteur | XPath Count |
| Graphique : Évolution mensuelle | Line chart | Agrégation |
| Graphique : Répartition par type | Pie chart | Agrégation |
| Graphique : Délai moyen traitement | Bar chart | Agrégation |
| Liste : Mes actions en attente | DataGrid | XPath filtre $currentUser |

---

## AuditLog_Overview

**Rôles** : SecurityOfficer, ModuleAdministrator.

**Layout** : Atlas_Default.

### Composants

- **Filtres** : Période, EventType, Utilisateur, N° Demande.
- **DataGrid** :

| Colonne | Attribut |
|---|---|
| Date | EventDate |
| Type | EventType |
| N° Demande | RequestNumber |
| Utilisateur | Username |
| Description | Description |

- **Export** : Bouton d'export CSV.

---

## ManagerApproval_Task

**Rôles** : Manager.

**Type** : Page de tâche Workflow.

### Composants

- Récapitulatif de la demande (lecture seule).
- Détails utilisateur concerné.
- Historique des décisions précédentes.
- Champ `Comments`.
- Boutons : "Approuver", "Rejeter", "Demander des informations".

---

## AccessTeam_Task

**Rôles** : AccessAdministrator.

**Type** : Page de tâche Workflow.

### Composants

- Formulaire d'édition complet de la demande.
- Détails utilisateur et rôles (modifiables).
- Historique approbation manager.
- Champ `Comments`.
- Boutons : "Approuver", "Rejeter".
