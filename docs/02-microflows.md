# Microflows Specification – Access Management Module

## Overview

Ce document décrit les microflows du module de gestion des accès.

Conventions de nommage :

- `MF_` : Microflow logique métier
- `SUB_` : Sous-microflow réutilisable
- `IVK_` : Microflow d'appel REST (Integration)
- `VAL_` : Microflow de validation

---

## MF_CreateRequest

**Objectif** : Initialiser une nouvelle demande d'accès.

**Déclencheur** : Bouton "Nouvelle Demande" sur AccessRequest_Overview.

**Paramètres** : Aucun.

**Retour** : AccessRequest (objet non persisté).

### Étapes

1. Créer un objet `AccessRequest` en mémoire.
2. Affecter `Status = Draft`.
3. Affecter `SubmittedDate = [vide]`.
4. Affecter `RequestNumber = [vide]` (généré à la soumission).
5. Affecter `$currentUser` comme demandeur (association `AccessRequest_Requestor`).
6. Créer un objet `RequestUser` associé en mémoire.
7. Ouvrir la page `AccessRequest_NewEdit`.

---

## VAL_ValidateRequest

**Objectif** : Valider la complétude et la cohérence d'une demande avant soumission.

**Paramètres** : `AccessRequest`, `RequestUser`, liste `RequestedRole`.

**Retour** : Boolean (true = valide).

### Étapes

1. Vérifier que `RequestType` est renseigné → message d'erreur sinon.
2. Vérifier que `BusinessJustification` n'est pas vide → message d'erreur sinon.
3. Vérifier que `RequestUser.EmployeeId` n'est pas vide → message d'erreur sinon.
4. Vérifier que `RequestUser.Email` est au format valide (regex) → message d'erreur sinon.
5. Vérifier qu'au moins un rôle est associé si `RequestType` est `AssignRole` ou `RemoveRole` → message d'erreur sinon.
6. Retourner `true` si toutes les vérifications passent.

---

## MF_SubmitRequest

**Objectif** : Finaliser la soumission d'une demande.

**Déclencheur** : Bouton "Soumettre" sur `AccessRequest_NewEdit`.

**Paramètres** : `AccessRequest`, `RequestUser`, liste `RequestedRole`.

### Étapes

1. Appeler `VAL_ValidateRequest` → arrêter si invalide.
2. Générer `RequestNumber` via `SUB_GenerateRequestNumber`.
3. Affecter `Status = Submitted`.
4. Affecter `SubmittedDate = [now()]`.
5. Persister `AccessRequest`, `RequestUser`, `RequestedRole`.
6. Appeler `SUB_FindManager` pour déterminer `ManagerEmail`.
7. Appeler `MF_WriteAudit` avec `EventType = RequestSubmitted`.
8. Démarrer le workflow `WF_AccessRequest`.
9. Appeler `MF_SendNotification` pour notifier le demandeur (confirmation soumission).
10. Appeler `MF_SendNotification` pour notifier le manager (tâche en attente).
11. Fermer la page et afficher un message de confirmation.

---

## SUB_GenerateRequestNumber

**Objectif** : Générer un numéro unique de demande.

**Retour** : String.

### Étapes

1. Récupérer la date du jour au format `YYYY`.
2. Récupérer le compte total des demandes existantes + 1.
3. Formater : `REQ-{YEAR}-{COUNT:0000}` (ex: `REQ-2024-0042`).
4. Retourner la chaîne générée.

---

## SUB_FindManager

**Objectif** : Identifier le manager de l'utilisateur concerné.

**Paramètres** : `RequestUser`.

**Retour** : String (email manager).

### Étapes

1. Appeler `IVK_HR_GetEmployee` avec `EmployeeId`.
2. Extraire `managerEmail` depuis la réponse JSON.
3. Si vide → utiliser une valeur par défaut configurée (paramètre module).
4. Affecter `AccessRequest.ManagerEmail`.
5. Retourner l'email.

---

## MF_ManagerApprove

**Objectif** : Enregistrer l'approbation manager.

**Déclencheur** : Bouton "Approuver" sur `MyPendingApprovals`.

**Paramètres** : `AccessRequest`, `WorkflowTask`, `Comments`.

### Étapes

1. Créer un objet `ApprovalDecision`.
2. Affecter `Decision = Approved`, `ApprovalLevel = Manager`.
3. Affecter `DecisionDate = [now()]`, `Comments`, `DecisionBy = $currentUser`.
4. Persister `ApprovalDecision`.
5. Mettre à jour `AccessRequest.Status = ManagerApproved`.
6. Compléter la tâche workflow `WorkflowTask`.
7. Appeler `MF_WriteAudit` avec `EventType = ManagerApproved`.
8. Appeler `MF_SendNotification` au demandeur (approbation manager).
9. Le workflow avance automatiquement vers l'étape suivante.

---

## MF_ManagerReject

**Objectif** : Enregistrer le rejet manager.

**Déclencheur** : Bouton "Rejeter" sur `MyPendingApprovals`.

**Paramètres** : `AccessRequest`, `WorkflowTask`, `Comments`.

### Étapes

1. Vérifier que `Comments` n'est pas vide → message d'erreur sinon.
2. Créer un objet `ApprovalDecision`.
3. Affecter `Decision = Rejected`, `ApprovalLevel = Manager`.
4. Affecter `DecisionDate = [now()]`, `Comments`, `DecisionBy = $currentUser`.
5. Persister `ApprovalDecision`.
6. Mettre à jour `AccessRequest.Status = ManagerRejected`.
7. Compléter la tâche workflow `WorkflowTask`.
8. Appeler `MF_WriteAudit` avec `EventType = ManagerRejected`.
9. Appeler `MF_SendNotification` au demandeur (rejet manager avec motif).

---

## MF_ManagerRequestInfo

**Objectif** : Demander des informations complémentaires au demandeur.

**Paramètres** : `AccessRequest`, `WorkflowTask`, `Comments`.

### Étapes

1. Vérifier que `Comments` n'est pas vide → message d'erreur sinon.
2. Créer un objet `ApprovalDecision`.
3. Affecter `Decision = RequestInfo`, `ApprovalLevel = Manager`.
4. Persister `ApprovalDecision`.
5. Mettre à jour `AccessRequest.Status = Submitted` (retour pour complétion).
6. Appeler `MF_WriteAudit` avec `EventType = InfoRequested`.
7. Appeler `MF_SendNotification` au demandeur (informations requises).

---

## MF_AccessTeamApprove

**Objectif** : Approbation finale par l'équipe accès.

**Déclencheur** : Bouton "Approuver" sur `AccessTeam_Worklist`.

**Paramètres** : `AccessRequest`, `WorkflowTask`, `Comments`.

### Étapes

1. Créer un objet `ApprovalDecision`.
2. Affecter `Decision = Approved`, `ApprovalLevel = AccessTeam`.
3. Affecter `DecisionDate = [now()]`, `Comments`, `DecisionBy = $currentUser`.
4. Persister `ApprovalDecision`.
5. Mettre à jour `AccessRequest.Status = Approved`.
6. Appeler `MF_WriteAudit` avec `EventType = AccessTeamApproved`.
7. Compléter la tâche workflow → déclenchement de `MF_ExecuteAccessRequest`.

---

## MF_AccessTeamReject

**Objectif** : Rejet par l'équipe accès.

**Paramètres** : `AccessRequest`, `WorkflowTask`, `Comments`.

### Étapes

1. Vérifier que `Comments` n'est pas vide.
2. Créer un objet `ApprovalDecision`.
3. Affecter `Decision = Rejected`, `ApprovalLevel = AccessTeam`.
4. Persister `ApprovalDecision`.
5. Mettre à jour `AccessRequest.Status = Rejected`.
6. Appeler `MF_WriteAudit` avec `EventType = AccessTeamRejected`.
7. Appeler `MF_SendNotification` au demandeur et manager (rejet définitif).
8. Appeler `MF_CloseRequest`.

---

## MF_ExecuteAccessRequest

**Objectif** : Exécuter techniquement la demande approuvée.

**Déclencheur** : Étape d'exécution du workflow.

**Paramètres** : `AccessRequest`.

### Étapes

1. Mettre à jour `AccessRequest.Status = Executing`.
2. Évaluer `RequestType` :
   - `CreateUser` → Appeler `IVK_AD_CreateUser`.
   - `ModifyUser` → Appeler `IVK_AD_UpdateUser`.
   - `AssignRole` → Itérer les rôles, appeler `IVK_AD_AssignRole` pour chacun.
   - `RemoveRole` → Itérer les rôles, appeler `IVK_AD_RemoveRole` pour chacun.
   - `DeactivateUser` → Appeler `IVK_AD_DisableUser`.
3. En cas d'erreur d'API : logger l'erreur, affecter `Status = Failed`, notifier l'équipe accès.
4. En cas de succès : appeler `MF_CloseRequest`.

---

## MF_CloseRequest

**Objectif** : Clôturer la demande.

**Paramètres** : `AccessRequest`.

### Étapes

1. Affecter `AccessRequest.Status = Completed`.
2. Affecter `AccessRequest.CompletionDate = [now()]`.
3. Persister `AccessRequest`.
4. Appeler `MF_WriteAudit` avec `EventType = RequestCompleted`.
5. Appeler `MF_SendNotification` au demandeur, manager et équipe accès (confirmation clôture).

---

## MF_WriteAudit

**Objectif** : Centraliser la journalisation d'audit.

**Paramètres** : `AccessRequest`, `EventType`, `Description`, `OldValue`, `NewValue`.

### Étapes

1. Créer un objet `AuditLog`.
2. Affecter `EventDate = [now()]`.
3. Affecter `Username = $currentUser.name`.
4. Affecter `EventType`, `Description`, `OldValue`, `NewValue`.
5. Affecter `RequestNumber` depuis `AccessRequest`.
6. Associer `AuditLog` à `AccessRequest`.
7. Persister `AuditLog`.

---

## MF_SendNotification

**Objectif** : Envoyer une notification email.

**Paramètres** : `RecipientEmail`, `TemplateName`, `AccessRequest`.

### Étapes

1. Récupérer le template email par `TemplateName`.
2. Substituer les variables du template avec les données de `AccessRequest`.
3. Appeler `IVK_Email_Send` avec destinataire, sujet et corps.
4. Logger l'envoi via `MF_WriteAudit` avec `EventType = NotificationSent`.
5. En cas d'erreur → logger sans bloquer le workflow.

---

## IVK_HR_GetEmployee

**Objectif** : Récupérer les informations d'un collaborateur depuis le référentiel RH.

**Paramètres** : `EmployeeId` (String).

**Retour** : `RequestUser` enrichi.

### Étapes

1. Construire l'URL : `{HR_API_BaseURL}/employees/{EmployeeId}`.
2. Appeler l'API REST en GET avec header `Authorization: ******
3. Mapper la réponse JSON vers `RequestUser`.
4. Retourner l'objet mappé.

---

## IVK_AD_CreateUser

**Objectif** : Créer un utilisateur dans Microsoft Entra ID / Active Directory.

**Paramètres** : `RequestUser`.

### Étapes

1. Construire le corps JSON : `{ displayName, mail, userPrincipalName, department, jobTitle }`.
2. Appeler `POST {GRAPH_API_BaseURL}/users` avec le token OAuth.
3. En cas de succès (201) → extraire l'`objectId` retourné et le stocker.
4. En cas d'erreur → lever une exception avec le détail.

---

## IVK_AD_UpdateUser

**Objectif** : Mettre à jour un utilisateur dans Entra ID.

**Paramètres** : `RequestUser`, `userId`.

### Étapes

1. Construire le corps JSON avec les champs modifiés.
2. Appeler `PATCH {GRAPH_API_BaseURL}/users/{userId}`.
3. Vérifier la réponse (204 = succès).

---

## IVK_AD_AssignRole

**Objectif** : Assigner un rôle/groupe à un utilisateur.

**Paramètres** : `userId`, `groupId`.

### Étapes

1. Appeler `POST {GRAPH_API_BaseURL}/groups/{groupId}/members/$ref`.
2. Corps : `{ "@odata.id": "https://graph.microsoft.com/v1.0/directoryObjects/{userId}" }`.
3. Vérifier la réponse (204 = succès).

---

## IVK_AD_RemoveRole

**Objectif** : Retirer un rôle/groupe d'un utilisateur.

**Paramètres** : `userId`, `groupId`.

### Étapes

1. Appeler `DELETE {GRAPH_API_BaseURL}/groups/{groupId}/members/{userId}/$ref`.
2. Vérifier la réponse (204 = succès).

---

## IVK_AD_DisableUser

**Objectif** : Désactiver un compte utilisateur.

**Paramètres** : `userId`.

### Étapes

1. Appeler `PATCH {GRAPH_API_BaseURL}/users/{userId}`.
2. Corps : `{ "accountEnabled": false }`.
3. Vérifier la réponse (204 = succès).
