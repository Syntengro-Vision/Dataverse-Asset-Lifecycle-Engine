# Dataverse Asset Lifecycle &amp; Compliance Engine

![Dataverse](https://img.shields.io/badge/Dataverse-088142?style=flat-square) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![Model-driven Apps](https://img.shields.io/badge/Model--driven%20Apps-742774?style=flat-square&logo=powerapps&logoColor=white) ![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=flat-square&logo=microsoftteams&logoColor=white) ![CMMC Level 2](https://img.shields.io/badge/CMMC%20Level%202-2E3440?style=flat-square)

An enterprise **hardware asset management** system on Microsoft Dataverse and Power Automate. It automates chain of custody for every device and keeps the asset inventory audit-ready for **CMMC Level 2** and **NIST SP 800-171**.

## Key features

| Feature | How it works |
|---|---|
| **Automated chain of custody** | An N:1 relationship logs every assignment (assignee, date assigned, date returned) to an immutable history table |
| **State-based validation** | Dataverse business rules lock assignment fields when hardware is *Retired* or *Disposed*, so no "ghost assets" |
| **Self-healing data** | An *auto-return* flow closes the previous assignment whenever a device is redeployed |
| **State-machine automation** | Adding a repair log flips the asset to *In Maintenance*. A checkout sets it to *On Loan* and records the borrower |
| **CUI sanitization** | Clears CUI access flags and suppresses support tickets during maintenance windows |
| **Least-privilege RBAC** | A custom *IT Technician* role has full CRUD on maintenance and checkout logs but no environment-wide configuration rights |

## Architecture

```mermaid
flowchart LR
    A[(All Assets)] -->|1:N| H[(Assignment History)]
    A -->|1:N| M[(Maintenance Logs)]
    A -->|1:N| C[(Checkouts)]
    A -. row modified .-> E[Lifecycle Engine<br/>Power Automate]
    E --> H
    E --> T[Teams notification]
```

| Table | Relationship | Key fields |
|---|---|---|
| All Assets | Primary | Tag ID, availability status |
| Assignment History | Child (N) | Assignee, date assigned, date returned |
| Maintenance Logs | Child (N) | Service ticket ID, work performed |
| Checkouts | Child (N) | Loan ID, borrower |

### Engineering note: readable lookups

Dataverse triggers return lookup columns as GUIDs only. The engine adds *Get a row by ID* steps for the asset and technician tables, so Teams notifications show readable names instead of IDs. OData filters use `_value` and null checks to keep lookups fast.

## Compliance alignment

**AC.L2-3.1.2** (limit system access to authorized users): the engine keeps an exact record of hardware custody and logically severs retired assets from user assignments.

## History

This engine supersedes my earlier *IT Asset Lifecycle Automation* project. Its state-machine, RBAC and notification features are folded in above.

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
