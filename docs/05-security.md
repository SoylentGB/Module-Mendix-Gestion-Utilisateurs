# Security Model – Access Management Module

## Overview

Ce document décrit le modèle de sécurité du module de gestion des accès pour Mendix 10.8.

La sécurité est entièrement gérée via les mécanismes natifs Mendix (module roles, entity access rules, page access, microflow access).

---

## Module Roles

### Requestor

**Description** : Collaborateur soumettant des demandes d'accès.

**Permissions générales** :

- Créer des demandes d'accès.
- Consulter uniquement ses propres demandes.
- Modifier les demandes en statut `Draft`.
- Soumettre des demandes.

---

### Manager

**Description** : Manager hiérarchique validant les demandes de son équipe.

**Permissions générales** :

- Consulter les demandes de ses collaborateurs directs.
- Approuver ou rejeter une demande.
- Demander des informations complémentaires.
- Accéder à la page `MyPendingApprovals`.

---

### AccessAdministrator

**Description** : Membre de l'équipe de gestion des accès.

**Permissions générales** :

- Accéder à toutes les demandes en statut `PendingAccessTeam` et `AccessTeamProcessing`.
- Modifier les informations d'une demande.
- Approuver ou rejeter définitivement une demande.
- Déclencher l'exécution manuelle si nécessaire.
- Accéder au `AccessTeam_Worklist`.

---

### SecurityOfficer

**Description** : Responsable de la conformité et des audits.

**Permissions générales** :

- Lecture seule sur toutes les demandes (tous statuts).
- Accès complet aux journaux d'audit.
- Export des données d'audit.
- Accès aux tableaux de bord de conformité.

---

### ModuleAdministrator

**Description** : Administrateur technique du module.

**Permissions générales** :

- Accès complet à toutes les entités.
- Configuration des paramètres du module.
- Gestion des utilisateurs et groupes.
- Accès aux journaux d'audit.
- Relance des workflows bloqués.

---

## Entity Access Rules

### AccessRequest

| Rôle | Create | Read | Write | Delete | XPath |
|---|---|---|---|---|---|
| Requestor | ✓ | ✓ | ✓ (Draft only) | ✗ | `[AccessRequest_Requestor = '[%CurrentUser%]']` |
| Manager | ✗ | ✓ | ✗ | ✗ | `[RequestUser/ManagerEmail = '[%CurrentUser%/Email]']` |
| AccessAdministrator | ✗ | ✓ | ✓ | ✗ | `[Status = 'PendingAccessTeam' or Status = 'AccessTeamProcessing']` |
| SecurityOfficer | ✗ | ✓ | ✗ | ✗ | (tous) |
| ModuleAdministrator | ✓ | ✓ | ✓ | ✓ | (tous) |

---

### RequestUser

| Rôle | Create | Read | Write | Delete | XPath |
|---|---|---|---|---|---|
| Requestor | ✓ | ✓ | ✓ | ✗ | Via association AccessRequest |
| Manager | ✗ | ✓ | ✗ | ✗ | Via association AccessRequest |
| AccessAdministrator | ✗ | ✓ | ✓ | ✗ | Toutes |
| SecurityOfficer | ✗ | ✓ | ✗ | ✗ | Toutes |
| ModuleAdministrator | ✓ | ✓ | ✓ | ✓ | Toutes |

---

### RequestedRole

| Rôle | Create | Read | Write | Delete | XPath |
|---|---|---|---|---|---|
| Requestor | ✓ | ✓ | ✓ | ✓ | Via AccessRequest propre (Draft) |
| Manager | ✗ | ✓ | ✗ | ✗ | Via AccessRequest équipe |
| AccessAdministrator | ✓ | ✓ | ✓ | ✓ | Toutes |
| SecurityOfficer | ✗ | ✓ | ✗ | ✗ | Toutes |
| ModuleAdministrator | ✓ | ✓ | ✓ | ✓ | Toutes |

---

### ApprovalDecision

| Rôle | Create | Read | Write | Delete |
|---|---|---|---|---|
| Requestor | ✗ | ✓ | ✗ | ✗ |
| Manager | ✓ | ✓ | ✗ | ✗ |
| AccessAdministrator | ✓ | ✓ | ✗ | ✗ |
| SecurityOfficer | ✗ | ✓ | ✗ | ✗ |
| ModuleAdministrator | ✓ | ✓ | ✓ | ✓ |

---

### AuditLog

| Rôle | Create | Read | Write | Delete |
|---|---|---|---|---|
| Requestor | ✗ | ✗ | ✗ | ✗ |
| Manager | ✗ | ✗ | ✗ | ✗ |
| AccessAdministrator | ✗ | ✓ | ✗ | ✗ |
| SecurityOfficer | ✗ | ✓ | ✗ | ✗ |
| ModuleAdministrator | ✗ | ✓ | ✗ | ✗ |

*Seul le système (microflow MF_WriteAudit) peut créer des logs d'audit.*

---

## Page Access

| Page | Requestor | Manager | AccessAdministrator | SecurityOfficer | ModuleAdministrator |
|---|---|---|---|---|---|
| AccessRequest_Overview | ✓ | ✓ | ✓ | ✓ | ✓ |
| AccessRequest_NewEdit | ✓ | ✗ | ✓ | ✗ | ✓ |
| AccessRequest_Details | ✓ | ✓ | ✓ | ✓ | ✓ |
| MyPendingApprovals | ✗ | ✓ | ✗ | ✗ | ✓ |
| AccessTeam_Worklist | ✗ | ✗ | ✓ | ✗ | ✓ |
| AccessDashboard | ✓ | ✓ | ✓ | ✓ | ✓ |
| AuditLog_Overview | ✗ | ✗ | ✗ | ✓ | ✓ |
| ManagerApproval_Task | ✗ | ✓ | ✗ | ✗ | ✓ |
| AccessTeam_Task | ✗ | ✗ | ✓ | ✗ | ✓ |

---

## Microflow Access

| Microflow | Requestor | Manager | AccessAdministrator | SecurityOfficer | ModuleAdministrator |
|---|---|---|---|---|---|
| MF_CreateRequest | ✓ | ✗ | ✓ | ✗ | ✓ |
| MF_SubmitRequest | ✓ | ✗ | ✓ | ✗ | ✓ |
| MF_ManagerApprove | ✗ | ✓ | ✗ | ✗ | ✓ |
| MF_ManagerReject | ✗ | ✓ | ✗ | ✗ | ✓ |
| MF_ManagerRequestInfo | ✗ | ✓ | ✗ | ✗ | ✓ |
| MF_AccessTeamApprove | ✗ | ✗ | ✓ | ✗ | ✓ |
| MF_AccessTeamReject | ✗ | ✗ | ✓ | ✗ | ✓ |
| MF_ExecuteAccessRequest | ✗ | ✗ | ✓ | ✗ | ✓ |
| MF_WriteAudit | System only | System only | System only | System only | ✓ |
| MF_SendNotification | System only | System only | System only | System only | ✓ |

---

## Security Best Practices

### Principe du moindre privilège

Chaque rôle dispose uniquement des droits strictement nécessaires à ses fonctions.

### Séparation des tâches (SoD)

- Un demandeur ne peut pas approuver ses propres demandes.
- Le manager ne peut approuver que les demandes de ses collaborateurs.
- L'équipe accès ne peut pas créer de demandes.

### Traçabilité

- Toute action sur une demande est journalisée dans `AuditLog`.
- Les journaux sont immuables (aucun rôle sauf le système ne peut créer de logs).
- La suppression de logs est interdite pour tous les rôles.

### Protection des données

- Les données personnelles (`RequestUser`) sont accessibles uniquement selon le rôle.
- Les mots de passe et tokens API sont stockés dans les constantes chiffrées Mendix.
- Les communications API utilisent HTTPS uniquement.

### Authentification

- Authentification via le mécanisme natif Mendix (OIDC, SAML ou login local).
- Recommandation : intégration SAML 2.0 / Azure AD pour SSO.

---

## Module Constants (paramètres sécurisés)

| Constante | Type | Description |
|---|---|---|
| `HR_API_BaseURL` | String | URL de base de l'API RH |
| `HR_API_Key` | String | Clé d'authentification API RH (chiffrée) |
| `GraphAPI_BaseURL` | String | URL Microsoft Graph API |
| `GraphAPI_ClientId` | String | Client ID Entra ID |
| `GraphAPI_ClientSecret` | String | Secret client Entra ID (chiffrée) |
| `GraphAPI_TenantId` | String | Tenant ID Entra ID |
| `SMTP_Host` | String | Serveur SMTP pour notifications |
| `SMTP_Port` | Integer | Port SMTP |
| `SMTP_Username` | String | Compte SMTP |
| `SMTP_Password` | String | Mot de passe SMTP (chiffrée) |
| `NotificationSenderEmail` | String | Adresse expéditeur |
| `EnableAutoExecution` | Boolean | Activer l'exécution automatique |
| `SLA_ManagerApprovalDays` | Integer | Délai SLA manager (jours) |
| `SLA_AccessTeamDays` | Integer | Délai SLA équipe accès (jours) |
| `DefaultManagerEmail` | String | Email fallback manager |
