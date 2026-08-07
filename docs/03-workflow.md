# Workflow Specification – Access Management Module

## Overview

Ce document décrit le workflow natif Mendix utilisé pour orchestrer le processus d'approbation des demandes d'accès.

Mendix Workflow Engine (Mendix 10.8) est utilisé nativement sans Java personnalisé.

---

## WF_AccessRequest

**Nom** : Access Request Approval Workflow

**Entité de contexte** : `AccessRequest`

**Description** : Orchestre les étapes de soumission, validation manager, traitement équipe accès, exécution et clôture.

---

## Diagramme de Flux

```text
[Start]
    │
    ▼
[User Task: Manager Approval]
    │
    ├─── Approved ──────────────────────────────────────▶
    │                                                   │
    ├─── Rejected ──────────────────────────────────▶   │
    │         │                                     │   │
    │         ▼                                     │   ▼
    │    [End - Rejected]             [User Task: Access Team Review]
    │                                               │
    │                                 ┌─── Approved ──────▶
    │                                 │             │
    │                                 ├─── Rejected ──────▶ [End - Rejected]
    │                                 │
    │                                 ▼
    │                    [System Task: Execute Request]
    │                                 │
    │                                 ▼
    │                          [End - Completed]
```

---

## Étapes du Workflow

### Étape 1 – Start Event

**Type** : Start Event

**Actions** :

- Recevoir l'objet `AccessRequest` en contexte.
- Appeler `MF_WriteAudit` (EventType: `WorkflowStarted`).

---

### Étape 2 – User Task: Manager Approval

**Type** : User Task

**Assignation** :

- Utiliser l'email stocké dans `AccessRequest.ManagerEmail`.
- Si aucun manager trouvé → assigner au groupe `ManagerGroup`.

**Page associée** : `ManagerApproval_Task`

**Actions disponibles** :

| Action | Bouton | Microflow appelé | Résultat |
|---|---|---|---|
| Approuver | "Approve" | `MF_ManagerApprove` | Avancer vers étape 3 |
| Rejeter | "Reject" | `MF_ManagerReject` | Terminer le workflow (Rejected) |
| Demander info | "Request Info" | `MF_ManagerRequestInfo` | Retourner vers le demandeur |

**Deadline** : 3 jours ouvrés (configurable).

**Escalade** : Si dépassé → notifier le N+2 et étendre de 2 jours.

**Condition de sortie (outcome)** :

- `Approved` → Avancer vers l'étape 3.
- `Rejected` → Terminer le workflow avec statut `ManagerRejected`.
- `RequestInfo` → Remettre en attente demandeur.

---

### Étape 3 – User Task: Access Team Review

**Type** : User Task

**Assignation** : Groupe `AccessManagementGroup`.

**Page associée** : `AccessTeam_Task`

**Actions disponibles** :

| Action | Bouton | Microflow appelé | Résultat |
|---|---|---|---|
| Approuver | "Approve" | `MF_AccessTeamApprove` | Avancer vers exécution |
| Rejeter | "Reject" | `MF_AccessTeamReject` | Terminer le workflow (Rejected) |
| Modifier | "Edit" | `MF_UpdateRequest` | Rester sur la même tâche |

**Deadline** : 5 jours ouvrés (configurable).

**Escalade** : Si dépassé → notifier le responsable équipe accès.

---

### Étape 4 – System Task: Execute Request

**Type** : System Task (Microflow)

**Microflow** : `MF_ExecuteAccessRequest`

**En cas d'erreur** :

- Statut → `Failed`.
- Notification à l'équipe accès.
- Possibilité de relance manuelle.

---

### Étape 5 – End Event (Completed)

**Type** : End Event

**Actions** :

- Appeler `MF_CloseRequest`.
- Appeler `MF_WriteAudit` (EventType: `WorkflowCompleted`).

---

### Étape 6 – End Event (Rejected)

**Type** : End Event

**Actions** :

- Appeler `MF_WriteAudit` (EventType: `WorkflowRejected`).
- Appeler `MF_SendNotification` au demandeur.

---

## Gestion des Délais (SLA)

| Étape | Délai Standard | Délai Maximum | Action si dépassé |
|---|---|---|---|
| Manager Approval | 3 jours | 5 jours | Escalade N+2 |
| Access Team Review | 5 jours | 10 jours | Escalade responsable |
| Execution | 1 jour | 2 jours | Alerte équipe technique |

---

## Paramètres Configurables

Ces paramètres sont stockés dans la configuration du module :

| Paramètre | Type | Valeur par défaut | Description |
|---|---|---|---|
| `SLA_ManagerApprovalDays` | Integer | 3 | Délai d'approbation manager |
| `SLA_AccessTeamDays` | Integer | 5 | Délai équipe accès |
| `DefaultManagerEmail` | String | — | Email fallback si manager non trouvé |
| `AccessTeamGroupName` | String | AccessManagementGroup | Nom du groupe Mendix équipe accès |
| `EnableAutoExecution` | Boolean | true | Exécution automatique après approbation |

---

## Notifications Workflow

| Événement | Destinataire(s) | Modèle Email |
|---|---|---|
| Soumission | Demandeur + Manager | `NOTIF_RequestSubmitted` |
| Approbation Manager | Demandeur | `NOTIF_ManagerApproved` |
| Rejet Manager | Demandeur | `NOTIF_ManagerRejected` |
| Demande info | Demandeur | `NOTIF_InfoRequested` |
| Pris en charge équipe | Demandeur | `NOTIF_AccessTeamProcessing` |
| Approbation finale | Demandeur + Manager | `NOTIF_FinalApproved` |
| Rejet final | Demandeur + Manager | `NOTIF_FinalRejected` |
| Exécution terminée | Demandeur + Manager + Équipe | `NOTIF_Completed` |
| Erreur exécution | Équipe accès | `NOTIF_ExecutionFailed` |
| Escalade SLA | Manager N+2 / Responsable | `NOTIF_EscalationSLA` |
