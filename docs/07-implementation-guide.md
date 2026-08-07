# Implementation Guide – Access Management Module

## Overview

Ce guide décrit la procédure d'implémentation du module de gestion des accès dans Mendix Studio Pro 10.8.

---

## Prérequis

- Mendix Studio Pro 10.8 installé.
- Accès à un projet Mendix 10.8.
- Mendix Marketplace : Atlas UI (inclus par défaut).
- Accès en lecture/écriture au projet.

---

## Étape 1 – Création du Module

1. Dans Studio Pro, ouvrir le projet cible.
2. Clic droit sur l'arborescence du projet → **Add module**.
3. Nommer le module : `AccessManagement`.
4. Confirmer la création.

---

## Étape 2 – Modèle de Domaine

### 2.1 Créer les Énumérations

Dans le module `AccessManagement`, créer les énumérations suivantes :

| Enumération | Valeurs |
|---|---|
| ENU_RequestType | CreateUser, ModifyUser, AssignRole, RemoveRole, DeactivateUser |
| ENU_RequestStatus | Draft, Submitted, ManagerApproved, ManagerRejected, PendingAccessTeam, AccessTeamProcessing, Approved, Rejected, Executing, Completed |
| ENU_Priority | Low, Medium, High, Critical |
| ENU_Decision | Approved, Rejected, RequestInfo |
| ENU_ApprovalLevel | Manager, AccessTeam |
| ENU_RoleAction | Add, Remove |
| ENU_TaskStatus | Open, InProgress, Completed, Expired |

### 2.2 Créer les Entités

Ouvrir le **Domain Model** du module et créer les entités suivantes avec leurs attributs (référence : `docs/01-domain-model.md`).

Entités à créer :

1. `AccessRequest`
2. `RequestUser`
3. `RequestedRole`
4. `ApprovalDecision`
5. `WorkflowTask`
6. `AuditLog`

### 2.3 Créer les Associations

Après création des entités, créer les associations :

| Association | Type |
|---|---|
| AccessRequest → RequestUser | 1–1 |
| AccessRequest → RequestedRole | 1–N |
| AccessRequest → ApprovalDecision | 1–N |
| AccessRequest → WorkflowTask | 1–N |
| AccessRequest → AuditLog | 1–N |
| AccessRequest → System.User (Requestor) | N–1 |

---

## Étape 3 – Constantes du Module

Créer les constantes suivantes dans le module :

| Constante | Type | Valeur par défaut |
|---|---|---|
| HR_API_BaseURL | String | https://rh.company.com/api/v1 |
| HR_API_Key | String | (vide – à configurer) |
| GraphAPI_BaseURL | String | https://graph.microsoft.com/v1.0 |
| GraphAPI_ClientId | String | (vide – à configurer) |
| GraphAPI_ClientSecret | String | (vide – à configurer) |
| GraphAPI_TenantId | String | (vide – à configurer) |
| EnableAutoExecution | Boolean | true |
| SLA_ManagerApprovalDays | Integer | 3 |
| SLA_AccessTeamDays | Integer | 5 |
| DefaultManagerEmail | String | (vide – à configurer) |
| NotificationSenderEmail | String | noreply@company.com |

> **Important** : Les constantes contenant des secrets (`ClientSecret`, `API_Key`, mots de passe) doivent être configurées dans l'environnement Mendix et non dans le code source.

---

## Étape 4 – Rôles du Module

Dans les paramètres du module → **Security** → **Module roles**, créer :

1. `Requestor`
2. `Manager`
3. `AccessAdministrator`
4. `SecurityOfficer`
5. `ModuleAdministrator`

Configurer les **Entity Access Rules** selon le tableau défini dans `docs/05-security.md`.

---

## Étape 5 – Microflows

Créer les microflows dans l'ordre suivant (les sous-microflows en premier) :

### Ordre de création recommandé

1. `MF_WriteAudit`
2. `MF_SendNotification`
3. `SUB_GenerateRequestNumber`
4. `SUB_FindManager`
5. `VAL_ValidateRequest`
6. `IVK_HR_GetEmployee`
7. `SUB_GetGraphAPIToken`
8. `IVK_AD_CreateUser`
9. `IVK_AD_UpdateUser`
10. `IVK_AD_AssignRole`
11. `IVK_AD_RemoveRole`
12. `IVK_AD_DisableUser`
13. `MF_CreateRequest`
14. `MF_SubmitRequest`
15. `MF_ManagerApprove`
16. `MF_ManagerReject`
17. `MF_ManagerRequestInfo`
18. `MF_AccessTeamApprove`
19. `MF_AccessTeamReject`
20. `MF_ExecuteAccessRequest`
21. `MF_CloseRequest`

Référence détaillée : `docs/02-microflows.md`.

---

## Étape 6 – Workflow

1. Dans le module, créer un nouveau **Workflow** : `WF_AccessRequest`.
2. Configurer l'entité de contexte : `AccessRequest`.
3. Implémenter les étapes selon `docs/03-workflow.md`.
4. Configurer les **User Tasks** avec les pages associées.
5. Configurer les **deadlines** et **escalades**.

---

## Étape 7 – Pages

Créer les pages en utilisant le **layout** `Atlas_Default` :

1. `AccessRequest_Overview`
2. `AccessRequest_NewEdit`
3. `AccessRequest_Details`
4. `MyPendingApprovals`
5. `AccessTeam_Worklist`
6. `AccessDashboard`
7. `AuditLog_Overview`
8. `ManagerApproval_Task` (page de tâche workflow)
9. `AccessTeam_Task` (page de tâche workflow)

Référence détaillée : `docs/04-pages-ui.md`.

---

## Étape 8 – Navigation

Configurer la navigation selon les rôles :

| Menu Item | Page | Rôle |
|---|---|---|
| Mes Demandes | AccessRequest_Overview | Requestor |
| Mes Validations | MyPendingApprovals | Manager |
| File de Traitement | AccessTeam_Worklist | AccessAdministrator |
| Tableau de Bord | AccessDashboard | Tous |
| Journal d'Audit | AuditLog_Overview | SecurityOfficer, ModuleAdministrator |

---

## Étape 9 – Configuration REST

### Importer les Services REST Consommés

Pour l'API RH :

1. Studio Pro → **App** → **Import** → **Import OpenAPI spec** (si disponible).
2. Ou créer manuellement les appels REST dans les microflows `IVK_*`.

Pour Microsoft Graph API :

1. Créer un service REST consommé pointant sur `https://graph.microsoft.com/v1.0`.
2. Ajouter les endpoints documentés dans `docs/06-rest-integration.md`.

---

## Étape 10 – Tests

### Tests fonctionnels recommandés

| Scénario | Résultat attendu |
|---|---|
| Créer une demande Draft | Demande créée, statut Draft |
| Soumettre une demande valide | RequestNumber généré, statut Submitted, workflow démarré, notifications envoyées |
| Soumettre sans justification | Validation échouée, message d'erreur |
| Manager approuve | Statut ManagerApproved, tâche équipe accès créée |
| Manager rejette sans commentaire | Validation échouée |
| Manager rejette avec commentaire | Statut ManagerRejected, notification demandeur |
| Équipe accès approuve | Statut Approved, exécution déclenchée |
| Équipe accès rejette | Statut Rejected, notifications |
| Création utilisateur AD (mock) | IVK_AD_CreateUser appelé, statut Completed |
| Erreur API AD | Statut Failed, notification équipe accès, audit logged |
| Recherche collaborateur RH | Formulaire pré-rempli depuis API RH |
| Accès page non autorisée | Redirection / erreur 403 |

---

## Étape 11 – Déploiement

1. Configurer les **constantes** dans les paramètres de l'environnement (pas en dur dans le code).
2. Exécuter les migrations de base de données.
3. Assigner les rôles module aux utilisateurs.
4. Effectuer un test de bout en bout sur l'environnement de recette.
5. Déployer en production.

---

## Bonnes Pratiques

- Ne jamais stocker de secrets dans les constantes du projet source → utiliser les variables d'environnement Mendix.
- Utiliser les **Mendix Debugger** et **Log Node** pour tracer les appels REST.
- Monitorer les workflows bloqués via la console Mendix.
- Configurer une rotation des tokens OAuth (le `SUB_GetGraphAPIToken` gère la durée de vie du token).
- Auditer régulièrement les journaux d'audit via la page `AuditLog_Overview`.
