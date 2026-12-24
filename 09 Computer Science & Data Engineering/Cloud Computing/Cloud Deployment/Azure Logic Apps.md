---
title: "Azure Logic Apps"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Service integration"
unit: "Cloud Deployment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Logic Apps); Microsoft Learn, Differences between Standard and Consumption logic apps"
tags: [cloud-computing, azure, automation]
---
## Definition
**Azure Logic Apps** automates a process between applications by drawing it as a sequence of steps, almost without code. A **workflow** has one **trigger** (an email, a form, a time) and several **actions** (query a table, call an API, send a message). The **connectors** are ready-made actions for each service.

## Properties
### Three services that look alike
| | [[Azure Logic Apps]] | [[Serverless Computing]] | [[Azure Data Factory]] |
|---|---|---|---|
| Made for | connecting applications | running your own code | moving large amounts of data |
| Written as | diagram, saved as JSON | Python and other languages | diagram, saved as JSON |
| Typical data | one message | one event | tables and files |
| Good at | approvals, notices | calculations, special rules | nightly loads |

They are combined: the workflow receives and decides, and calls a function for the step that needs code.

### Two plans
- **Consumption**: one workflow per resource, and each execution of an action is paid.
- **Standard**: a reserved plan with several workflows. Each can be *stateful* (saves the history of each run and can continue after a failure) or *stateless* (only in memory, for short runs).

### What to watch
- **Loops multiply the cost**: a loop of 1,000 elements with 3 actions is 3,000 actions.
- **Errors**: each action has a condition for running after the previous one, and without a branch for failures nobody finds out.
- **Repeated events**: as in functions, repeating a run must not send the invoice twice.
- **Review**: a diagram is hard to compare between versions. The JSON should be in git ([[Git and GitHub Workflow]]).
- **Permissions**: the connection usually acts as the person who created it, and stops working when that person leaves. An application identity is better.

## Examples
**Acting on a prediction.** The churn model writes its scores each Monday.
1. *Trigger*: a new file in `scores/` in [[Object Storage]].
2. *Action*: call a function that returns the 20 customers with the highest risk.
3. *For each*: create a task for the sales team.
4. *Condition*: if a customer's contract is above a certain value, ask the manager for approval by email and wait for the answer.
5. *If something fails*: a message to the data team.

Step 4 is what makes this tool the right one: waiting days for a person is simple in a stateful workflow and awkward in a function.

## See also
[[Serverless Computing]], [[Azure Data Factory]], [[Object Storage]], [[Model Serving API]], [[Cloud Security]]
