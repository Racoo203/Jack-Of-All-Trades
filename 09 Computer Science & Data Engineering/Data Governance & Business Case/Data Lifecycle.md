---
title: "Data Lifecycle"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Ciclo de utilidad y usabilidad"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Mexico, LFPDPPP (DOF 20 March 2025), arts. 2, 18, 24, 31; EU GDPR, arts. 5 and 17"
tags: [data-governance, privacy, retention]
---
## Definition
The **data lifecycle** is the sequence of stages of a piece of data from when it is obtained to when it is eliminated. Each one has its own questions:

| Stage | Question to answer |
|---|---|
| Obtain | with what permission and for which purpose? |
| Store | where, with which level and which backup? |
| Process | is it the same purpose? Is it recorded? |
| Access and share | who, until when, under which contract? |
| Archive | is it still needed, or only kept by obligation? |
| Eliminate | how is it proved? |

A model has its own cycle with the same stages: design, training, validation, use, monitoring and **withdrawal**.

## Properties
### Retention
Each kind of data has a period with a reason: a legal obligation, a contract, or a real use. "Just in case" is not a reason. Data kept without need cost storage and, above all, can be leaked.

Two limits must be met at the same time: the *minimum* that the law requires (invoices, for example) and the *maximum* that privacy allows. If they conflict in the same table, the solution is to keep only the columns that the obligation needs.

### Changing the purpose
Data obtained for billing are not automatically available to train a model. If the new purpose is not compatible with the one announced, consent has to be asked for again. This is checked *before* the project ([[Business Case]]).

### Eliminating is difficult
Deleting the row in the main table leaves copies: backups, exports, logs, tables derived from it, laptops. [[Data Lineage]] says where they are.
- **In backups** a row cannot normally be deleted. They expire by date, and if one is restored the pending deletions are applied again.
- **Cryptographic erasure**: each person's data are encrypted with their own key. Destroying the key makes all the copies unreadable, also in the backups ([[Data Protection Techniques]]).
- **In a trained model** the data are not there as rows, but it may have memorised some. Retraining without them is the sure way. Sometimes it is planned for the next retraining.

### The right of the person
In Mexico, for ARCO requests (access, rectification, cancellation, opposition), the organisation has up to 20 working days to answer, and 15 more to apply the answer. Each period can be extended once. Cancelling is not deleting at once: first comes a **blocking** period, in which the data are kept only for possible legal responsibilities, and then they are suppressed.

### Withdrawing a model
Decide beforehand what will cause it: performance below a limit, a change in the law, nobody using it. When it happens: warn those who depend on it, stop the service, archive the version and its documentation ([[Model Registry]]), and eliminate the training data that no longer have a reason.

## Examples
Policy for a gym (illustrative periods, to be checked with a lawyer):

| Data | Kept while | Afterwards |
|---|---|---|
| Contact | the contract is in force | blocked, then deleted |
| Invoices | the tax obligation lasts | deleted |
| Daily visits | 24 months | only monthly totals without identifier |
| Injuries | the training plan is in use | deleted |
| Model training tables | the model is in use | deleted with it |

It must be a process that runs alone and leaves a record of how many rows it deleted. A policy that depends on somebody remembering is not carried out.

## See also
[[Data Governance]], [[Data Lineage]], [[Data Ethics and Privacy]], [[Sensitive Data Classification]], [[Model Registry]], [[Data Drift and Model Monitoring]]
