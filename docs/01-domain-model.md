# Domain Model – Access Management Module

## Overview

Ce document décrit le modèle de domaine du module de gestion des accès pour Mendix 10.8.

---

## Entities

### 1. AccessRequest

Entité centrale représentant une demande d'accès.

| Attribut | Type Mendix | Obligatoire | Description |
|---|---|---|---|
| RequestNumber | String (50) | Oui | Numéro unique généré automatiquement (ex: REQ-2024-0001) |
| RequestType | Enumeration (ENU_RequestType) | Oui | Type de demande |
| Status | Enumeration (ENU_RequestStatus) | Oui | Statut courant de la demande |
| Priority | Enumeration (ENU_Priority) | Non | Priorité de la demande |
| SubmittedDate | DateTime | Oui | Date de soumission |
| ApprovalDate | DateTime | Non | Date d'approbation finale |
| CompletionDate | DateTime | Non | Date de clôture |
| BusinessJustification | String (2000) | Oui | Justification métier |
| Comments | String (2000) | Non | Commentaires libres |
| ManagerEmail | String (255) | Non | Email du manager pour routing |

**Clé primaire** : GUID généré automatiquement par Mendix.

---

### 2. RequestUser

Représente l'utilisateur concerné par la demande.

| Attribut | Type Mendix | Obligatoire | Description |
|---|---|---|---|
| EmployeeId | String (50) | Oui | Identifiant RH unique |
| FirstName | String (100) | Oui | Prénom |
| LastName | String (100) | Oui | Nom de famille |
| Email | String (255) | Oui | Adresse email professionnelle |
| Department | String (100) | Non | Département / Direction |
| JobTitle | String (100) | Non | Intitulé du poste |
| Company | String (100) | Non | Entité juridique |
| Location | String (100) | Non | Site / localisation |

---

### 3. RequestedRole

Représente un rôle demandé dans le cadre d'une demande.

| Attribut | Type Mendix | Obligatoire | Description |
|---|---|---|---|
| RoleName | String (200) | Oui | Nom technique du rôle |
| RoleDescription | String (500) | Non | Description fonctionnelle |
| Action | Enumeration (ENU_RoleAction) | Oui | ADD ou REMOVE |
| System | String (100) | Non | Système cible (AD, SAP, Salesforce…) |

---

### 4. ApprovalDecision

Historise chaque décision prise dans le workflow.

| Attribut | Type Mendix | Obligatoire | Description |
|---|---|---|---|
| Decision | Enumeration (ENU_Decision) | Oui | Approved / Rejected / RequestInfo |
| DecisionDate | DateTime | Oui | Horodatage de la décision |
| Comments | String (2000) | Non | Commentaires justifiant la décision |
| DecisionBy | String (255) | Oui | Compte utilisateur ayant pris la décision |
| ApprovalLevel | Enumeration (ENU_ApprovalLevel) | Oui | Manager ou AccessTeam |

---

### 5. WorkflowTask

Représente une tâche générée par le workflow natif Mendix.

| Attribut | Type Mendix | Obligatoire | Description |
|---|---|---|---|
| TaskName | String (200) | Oui | Libellé de la tâche |
| Status | Enumeration (ENU_TaskStatus) | Oui | Open / InProgress / Completed / Expired |
| AssignedDate | DateTime | Oui | Date d'assignation |
| DueDate | DateTime | Non | Date d'échéance |
| AssignedTo | String (255) | Non | Utilisateur ou groupe assigné |

---

### 6. AuditLog

Journalise chaque action significative.

| Attribut | Type Mendix | Obligatoire | Description |
|---|---|---|---|
| EventDate | DateTime | Oui | Horodatage de l'événement |
| EventType | String (100) | Oui | Type d'événement (RequestCreated, Approved, Rejected…) |
| Description | String (2000) | Non | Description détaillée |
| Username | String (255) | Oui | Utilisateur à l'origine de l'action |
| RequestNumber | String (50) | Non | Référence à la demande concernée |
| OldValue | String (500) | Non | Valeur avant modification |
| NewValue | String (500) | Non | Valeur après modification |

---

## Enumerations

### ENU_RequestType

| Valeur | Description |
|---|---|
| CreateUser | Création d'un utilisateur |
| ModifyUser | Modification d'un utilisateur |
| AssignRole | Attribution d'un rôle |
| RemoveRole | Retrait d'un rôle |
| DeactivateUser | Désactivation d'un utilisateur |

---

### ENU_RequestStatus

| Valeur | Description |
|---|---|
| Draft | Brouillon |
| Submitted | Soumis |
| ManagerApproved | Approuvé par le manager |
| ManagerRejected | Rejeté par le manager |
| PendingAccessTeam | En attente de l'équipe accès |
| AccessTeamProcessing | En cours de traitement |
| Approved | Approuvé définitivement |
| Rejected | Rejeté définitivement |
| Executing | En cours d'exécution |
| Completed | Clôturé |

---

### ENU_Priority

| Valeur | Description |
|---|---|
| Low | Faible |
| Medium | Normale |
| High | Haute |
| Critical | Critique |

---

### ENU_Decision

| Valeur | Description |
|---|---|
| Approved | Approuvé |
| Rejected | Rejeté |
| RequestInfo | Informations complémentaires requises |

---

### ENU_ApprovalLevel

| Valeur | Description |
|---|---|
| Manager | Validation par le manager |
| AccessTeam | Validation par l'équipe accès |

---

### ENU_RoleAction

| Valeur | Description |
|---|---|
| Add | Ajouter le rôle |
| Remove | Retirer le rôle |

---

### ENU_TaskStatus

| Valeur | Description |
|---|---|
| Open | Ouverte |
| InProgress | En cours |
| Completed | Terminée |
| Expired | Expirée |

---

## Associations

| Nom | Depuis | Vers | Cardinalité | Description |
|---|---|---|---|---|
| AccessRequest_RequestUser | AccessRequest | RequestUser | 1–1 | Un utilisateur par demande |
| AccessRequest_RequestedRole | AccessRequest | RequestedRole | 1–N | Une demande peut concerner plusieurs rôles |
| AccessRequest_ApprovalDecision | AccessRequest | ApprovalDecision | 1–N | Historique des décisions |
| AccessRequest_WorkflowTask | AccessRequest | WorkflowTask | 1–N | Tâches liées à la demande |
| AccessRequest_AuditLog | AccessRequest | AuditLog | 1–N | Logs d'audit par demande |
| AccessRequest_Requestor | AccessRequest | System.User | N–1 | Demandeur (utilisateur Mendix) |
| ApprovalDecision_DecisionUser | ApprovalDecision | System.User | N–1 | Décideur (utilisateur Mendix) |

---

## Entity Access Rules Summary

| Entité | Requestor | Manager | AccessAdministrator | SecurityOfficer | ModuleAdministrator |
|---|---|---|---|---|---|
| AccessRequest | C/R (own) | R (team) | CRUD | R | CRUD |
| RequestUser | C/R (own) | R | CRUD | R | CRUD |
| RequestedRole | C/R (own) | R | CRUD | R | CRUD |
| ApprovalDecision | R | R/C | CRUD | R | CRUD |
| WorkflowTask | R | R/C | CRUD | R | CRUD |
| AuditLog | — | — | R | R | R |

*C=Create, R=Read, U=Update, D=Delete*
