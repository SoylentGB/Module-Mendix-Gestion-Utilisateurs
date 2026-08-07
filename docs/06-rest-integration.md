# REST Integration Specification – Access Management Module

## Overview

Ce document décrit les intégrations REST du module de gestion des accès avec les systèmes externes.

Toutes les intégrations utilisent le client REST natif Mendix.

---

## Intégrations

| Système | Direction | Protocole | Authentification |
|---|---|---|---|
| Référentiel RH | Sortant | REST/JSON | API Key |
| Microsoft Entra ID (Graph API) | Sortant | REST/JSON | OAuth 2.0 (Client Credentials) |
| Service Email (SMTP) | Sortant | SMTP / REST | Identifiants SMTP |

---

## 1. Référentiel RH

### Base URL

Configurable via constante `HR_API_BaseURL`.

Exemple : `https://rh.company.com/api/v1`

### Authentification

Header : `X-API-Key: {HR_API_Key}`

---

### GET /employees/{employeeId}

**Objectif** : Récupérer les informations d'un collaborateur.

**Microflow** : `IVK_HR_GetEmployee`

#### Requête

```http
GET /employees/{employeeId}
X-API-Key: {HR_API_Key}
Content-Type: application/json
```

#### Réponse (200 OK)

```json
{
  "employeeId": "EMP-001",
  "firstName": "Jean",
  "lastName": "Dupont",
  "email": "jean.dupont@company.com",
  "department": "Finance",
  "jobTitle": "Contrôleur de gestion",
  "company": "Holding SA",
  "location": "Paris",
  "managerId": "EMP-042",
  "managerEmail": "manager.name@company.com"
}
```

#### Mapping Mendix

| Champ JSON | Attribut Mendix |
|---|---|
| employeeId | RequestUser.EmployeeId |
| firstName | RequestUser.FirstName |
| lastName | RequestUser.LastName |
| email | RequestUser.Email |
| department | RequestUser.Department |
| jobTitle | RequestUser.JobTitle |
| company | RequestUser.Company |
| location | RequestUser.Location |
| managerEmail | AccessRequest.ManagerEmail |

#### Gestion des erreurs

| Code HTTP | Action |
|---|---|
| 200 | Mapper la réponse |
| 404 | Afficher message "Collaborateur non trouvé" |
| 401 | Logger l'erreur, notifier l'équipe technique |
| 500 | Logger l'erreur, afficher message générique |

---

## 2. Microsoft Entra ID – Microsoft Graph API

### Base URL

Configurable via constante `GraphAPI_BaseURL`.

Valeur : `https://graph.microsoft.com/v1.0`

### Authentification OAuth 2.0 (Client Credentials)

**Token URL** : `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/token`

**Paramètres** :

```
grant_type=client_credentials
client_id={GraphAPI_ClientId}
client_secret={GraphAPI_ClientSecret}
scope=https://graph.microsoft.com/.default
```

**Microflow de gestion du token** : `SUB_GetGraphAPIToken`

Ce microflow :

1. Vérifie si un token valide est en cache (constante ou variable de session).
2. Si expiré ou absent → appelle l'endpoint token.
3. Stocke le token et son expiration.
4. Retourne le token Bearer.

---

### POST /users – Créer un utilisateur

**Microflow** : `IVK_AD_CreateUser`

#### Requête

```http
POST https://graph.microsoft.com/v1.0/users
Authorization: ******
Content-Type: application/json
```

#### Corps

```json
{
  "accountEnabled": true,
  "displayName": "Jean Dupont",
  "mailNickname": "jean.dupont",
  "userPrincipalName": "jean.dupont@company.onmicrosoft.com",
  "mail": "jean.dupont@company.com",
  "department": "Finance",
  "jobTitle": "Contrôleur de gestion",
  "companyName": "Holding SA",
  "officeLocation": "Paris",
  "passwordProfile": {
    "forceChangePasswordNextSignIn": true,
    "password": "{generated_temp_password}"
  }
}
```

#### Réponse (201 Created)

```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "userPrincipalName": "jean.dupont@company.onmicrosoft.com"
}
```

#### Gestion des erreurs

| Code HTTP | Action |
|---|---|
| 201 | Stocker l'objectId retourné |
| 400 | Logger le détail, affecter Status = Failed |
| 409 | Utilisateur déjà existant → notifier équipe accès |
| 401 | Renouveler le token, réessayer une fois |
| 500 | Logger, Status = Failed, notifier équipe |

---

### PATCH /users/{id} – Mettre à jour un utilisateur

**Microflow** : `IVK_AD_UpdateUser`

#### Requête

```http
PATCH https://graph.microsoft.com/v1.0/users/{userId}
Authorization: ******
Content-Type: application/json
```

#### Corps (champs modifiés uniquement)

```json
{
  "displayName": "Jean-Pierre Dupont",
  "department": "Direction Financière",
  "jobTitle": "Directeur Financier"
}
```

#### Réponse : 204 No Content

---

### POST /groups/{groupId}/members/$ref – Assigner un rôle/groupe

**Microflow** : `IVK_AD_AssignRole`

#### Requête

```http
POST https://graph.microsoft.com/v1.0/groups/{groupId}/members/$ref
Authorization: ******
Content-Type: application/json
```

#### Corps

```json
{
  "@odata.id": "https://graph.microsoft.com/v1.0/directoryObjects/{userId}"
}
```

#### Réponse : 204 No Content

---

### DELETE /groups/{groupId}/members/{userId}/$ref – Retirer un rôle

**Microflow** : `IVK_AD_RemoveRole`

#### Requête

```http
DELETE https://graph.microsoft.com/v1.0/groups/{groupId}/members/{userId}/$ref
Authorization: ******
```

#### Réponse : 204 No Content

---

### PATCH /users/{id} – Désactiver un utilisateur

**Microflow** : `IVK_AD_DisableUser`

#### Requête

```http
PATCH https://graph.microsoft.com/v1.0/users/{userId}
Authorization: ******
Content-Type: application/json
```

#### Corps

```json
{
  "accountEnabled": false
}
```

#### Réponse : 204 No Content

---

## 3. Import Domain (Mendix REST Published Services)

Si nécessaire, le module peut exposer des endpoints REST pour être consommé par des systèmes tiers.

### POST /access-requests – Créer une demande via API

**Objectif** : Permettre à des systèmes tiers (ex: ServiceNow, portail RH) de soumettre des demandes d'accès.

#### Corps de la requête

```json
{
  "requestType": "CreateUser",
  "priority": "High",
  "businessJustification": "Nouvel embauche",
  "employee": {
    "employeeId": "EMP-999",
    "firstName": "Marie",
    "lastName": "Martin",
    "email": "marie.martin@company.com",
    "department": "IT",
    "jobTitle": "Développeur"
  },
  "roles": [
    {
      "roleName": "AD-IT-Developers",
      "action": "Add",
      "system": "ActiveDirectory"
    }
  ]
}
```

#### Réponse (201 Created)

```json
{
  "requestNumber": "REQ-2024-0042",
  "status": "Submitted",
  "workflowStarted": true
}
```

#### Sécurité

- Authentification par `API Key` dans le header `X-API-Key`.
- Rôle Mendix : `System` (accès restreint à l'API interne).

---

## Gestion Globale des Erreurs REST

Tous les microflows d'intégration (`IVK_*`) suivent ce pattern :

1. Tenter l'appel REST.
2. En cas d'exception technique → appeler `MF_WriteAudit` (EventType: `IntegrationError`).
3. Notifier l'équipe accès via `MF_SendNotification`.
4. Mettre à jour le statut de la demande si nécessaire.
5. Ne jamais bloquer silencieusement : toujours journaliser.

---

## Retry Policy

Pour les appels critiques (création/désactivation utilisateur) :

- Nombre de tentatives : 3.
- Délai entre tentatives : 30 secondes (via Scheduled Event ou boucle temporisée).
- Après 3 échecs : statut `Failed`, alerte équipe accès.
