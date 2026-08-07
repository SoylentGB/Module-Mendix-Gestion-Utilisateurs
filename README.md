# Module Mendix Gestion des Utilisateurs, Rôles et Autorisations

## Documentation

| Document | Description |
|---|---|
| [Domain Model](docs/01-domain-model.md) | Entités, attributs, associations, énumérations |
| [Microflows](docs/02-microflows.md) | Logique métier détaillée de chaque microflow |
| [Workflow](docs/03-workflow.md) | Spécification du workflow d'approbation natif Mendix |
| [Pages & UI](docs/04-pages-ui.md) | Description de chaque page et composant UI |
| [Security](docs/05-security.md) | Rôles, entity access rules, bonnes pratiques |
| [REST Integration](docs/06-rest-integration.md) | Intégrations RH, Entra ID, API exposées |
| [Implementation Guide](docs/07-implementation-guide.md) | Guide pas-à-pas d'implémentation dans Studio Pro |

---

## Overview

Le module **Gestion des Utilisateurs, Rôles et Autorisations** fournit un processus complet de gestion des demandes d'accès basé sur un workflow d'approbation.

Il permet de :

- Créer des demandes de création d'utilisateurs
- Modifier des utilisateurs existants
- Désactiver des utilisateurs
- Attribuer ou retirer des rôles
- Soumettre les demandes à validation managériale
- Faire traiter les demandes par une équipe dédiée de gestion des accès
- Exécuter automatiquement ou manuellement les actions approuvées
- Garantir une traçabilité complète pour les audits

Le module est conçu pour être compatible avec **Mendix 10.8** et s'appuie sur le moteur de **Workflow natif Mendix**.

---

# Objectifs

## Objectifs Métier

- Standardiser les demandes d'accès
- Renforcer la gouvernance des habilitations
- Mettre en œuvre le principe de séparation des tâches (SoD)
- Assurer la traçabilité des décisions
- Réduire les erreurs manuelles
- Faciliter les audits de conformité

## Objectifs Techniques

- Utilisation maximale des composants natifs Mendix
- Approche API First
- Modularité
- Réutilisabilité
- Sécurisation des données

---

# Fonctionnalités Principales

## Gestion des Demandes

Le module supporte les types de demandes suivants :

| Type | Description |
|--------|-------------|
| CreateUser | Création d'un utilisateur |
| ModifyUser | Modification d'un utilisateur |
| AssignRole | Attribution d'un rôle |
| RemoveRole | Retrait d'un rôle |
| DeactivateUser | Désactivation d'un utilisateur |

---

## Workflow d'Approbation

### 1. Soumission

Le demandeur crée une demande d'accès.

### 2. Validation Manager

Le manager peut :

- Approuver
- Rejeter
- Demander des informations complémentaires

### 3. Traitement Équipe Gestion des Accès

L'équipe dédiée peut :

- Corriger les informations
- Compléter le dossier
- Approuver
- Rejeter

### 4. Exécution

Création ou mise à jour automatique du compte.

### 5. Clôture

Archivage et audit.

---

# Architecture Fonctionnelle

```text
Requestor
    │
    ▼
Create Request
    │
    ▼
Manager Approval
    │
    ├── Reject
    │
    ▼
Access Team Review
    │
    ├── Reject
    ├── Request Information
    └── Approve
           │
           ▼
Execution
           │
           ▼
Completed
```

---

# Domain Model

## AccessRequest

Représente la demande principale.

### Attributs

| Attribut | Type |
|-----------|---------|
| RequestNumber | String |
| RequestType | Enumeration |
| Status | Enumeration |
| Priority | Enumeration |
| SubmittedDate | DateTime |
| ApprovalDate | DateTime |
| CompletionDate | DateTime |
| BusinessJustification | String |
| Comments | String |

---

## RequestUser

Utilisateur concerné par la demande.

### Attributs

| Attribut | Type |
|-----------|---------|
| EmployeeId | String |
| FirstName | String |
| LastName | String |
| Email | String |
| Department | String |
| JobTitle | String |
| Company | String |
| Location | String |

---

## RequestedRole

Rôles demandés.

### Attributs

| Attribut | Type |
|-----------|---------|
| RoleName | String |
| RoleDescription | String |

---

## ApprovalDecision

Historique des décisions.

### Attributs

| Attribut | Type |
|-----------|---------|
| Decision | Enumeration |
| DecisionDate | DateTime |
| Comments | String |

---

## WorkflowTask

Tâches générées par le workflow.

### Attributs

| Attribut | Type |
|-----------|---------|
| TaskName | String |
| AssignedDate | DateTime |
| DueDate | DateTime |
| Status | Enumeration |

---

## AuditLog

Historisation complète.

### Attributs

| Attribut | Type |
|-----------|---------|
| EventDate | DateTime |
| EventType | String |
| Description | String |
| Username | String |

---

# Security Model

## Module Roles

### Requestor

Permissions :

- Créer une demande
- Consulter ses demandes

### Manager

Permissions :

- Approuver ou rejeter
- Consulter les demandes de son équipe

### AccessAdministrator

Permissions :

- Traiter les demandes
- Modifier les informations
- Exécuter les demandes

### SecurityOfficer

Permissions :

- Consulter l'audit
- Accéder aux rapports

### ModuleAdministrator

Permissions :

- Administrer la configuration du module

---

# Interfaces Utilisateur

## AccessRequest_Overview

Liste des demandes.

Fonctionnalités :

- Recherche
- Filtrage
- Tri
- Création

---

## AccessRequest_NewEdit

Création ou modification d'une demande.

Sections :

- Informations générales
- Utilisateur concerné
- Rôles demandés
- Justification métier

---

## AccessRequest_Details

Consultation détaillée.

Sections :

- Demande
- Approbations
- Historique
- Audit

---

## MyPendingApprovals

Liste des validations manager.

Actions :

- Approve
- Reject
- Request Information

---

## AccessTeam_Worklist

File de traitement de l'équipe habilitation.

Actions :

- Take Ownership
- Update
- Approve
- Reject

---

## Dashboard

Indicateurs opérationnels :

- Demandes ouvertes
- Demandes en attente manager
- Demandes en attente équipe accès
- Demandes rejetées
- Temps moyen de traitement

---

# Intégrations

## Référentiel RH

Objectifs :

- Recherche collaborateur
- Recherche manager
- Mise à jour organisationnelle

Exemples :

```http
GET /employees/{employeeId}
```

---

## Microsoft Entra ID

Objectifs :

- Création utilisateur
- Mise à jour utilisateur
- Gestion des groupes
- Désactivation des comptes

Exemples :

```http
POST /users
PATCH /users/{id}
POST /users/{id}/groups
```

---

## Notifications

Types :

- Soumission de demande
- Validation manager
- Rejet
- Demande d'information
- Finalisation

---

# Workflow Technique

## Main Workflow

### WF_AccessRequest

Étapes :

1. Submit Request
2. Manager Approval
3. Access Team Review
4. Execute Request
5. Close Request

---

# Microflows

| Microflow | Description |
|------------|------------|
| MF_CreateRequest | Création d'une demande |
| MF_SubmitRequest | Validation et soumission |
| MF_FindManager | Recherche du manager |
| MF_ManagerApprove | Validation manager |
| MF_ManagerReject | Rejet manager |
| MF_AccessTeamApprove | Validation équipe accès |
| MF_AccessTeamReject | Rejet équipe accès |
| MF_ExecuteAccessRequest | Provisioning |
| MF_WriteAudit | Journalisation |
| MF_SendNotification | Notification |

---

# Audit & Compliance

Le module journalise systématiquement :

- Création des demandes
- Modifications
- Décisions manager
- Décisions équipe accès
- Exécutions
- Échecs
- Notifications envoyées

Objectifs :

- Audit interne
- Conformité SOX
- ISO 27001
- Sécurité des accès

---

# Roadmap

## Version 1.0

- Gestion utilisateurs
- Gestion rôles
- Workflow complet
- Audit
- Notifications

## Version 1.1

- Intégration Entra ID
- Escalades automatiques
- SLA

## Version 2.0

- SAP Connector
- Salesforce Connector
- ServiceNow Connector
- Catalogue de rôles métiers
- Certification périodique des accès

---

# Technologies

| Composant | Version |
|------------|----------|
| Mendix | 10.8 |
| Workflow Engine | Native Mendix |
| REST | Native Mendix |
| Security | Mendix Security |
| Database | PostgreSQL / SQL Server |

---

# Licence

Projet interne de gestion des habilitations et autorisations basé sur Mendix 10.8.