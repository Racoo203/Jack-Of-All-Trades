---
title: "Cloud Cost Management"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Monitoring and optimization"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Cost Management); assignment Despliegue de una API en Azure; Microsoft Learn, Create and manage budgets"
tags: [cloud-computing, cloud-fundamentals, cost]
---
## Definition
**Cost management** is knowing what each resource costs, assigning it to someone and removing what is not used. In Azure, the *Cost Management* tool shows the spending by subscription, resource group, service or tag, and lets you define budgets and alerts.

## Properties
### What is charged
| Charged for | Examples | Trap |
|---|---|---|
| Time reserved | App Service plan, virtual machine, compute instance | it costs the same when nobody uses it |
| Work done | functions, Spark jobs, serverless SQL | a loop or an attack multiplies it |
| Space stored | blobs, disks, backups, container images | it only grows |
| Data that leave | downloads to the internet, traffic between regions | often forgotten in the estimate |

### Stopped is not deleted
- Stopping a web app does not stop the bill: what is charged is its *plan*, on a paid tier, until it is deleted ([[Azure App Service]]).
- A deployed model endpoint is charged while it exists, even with no requests.
- In a virtual machine, the disk is still charged after the machine is deallocated.

For class work, the safe habit is to delete the whole resource group ([[Azure Resource Hierarchy]]).

### A budget warns, it does not stop
In Azure a **budget** sends a message when the actual or forecast cost passes a percentage. It does *not* turn anything off. Cost data also arrive with a delay of 8 to 24 hours, and budgets are evaluated once a day. An automatic stop has to be built, for example with an alert that starts an Azure Function.

### Reserved or on demand
<!-- ADDED: canonical, not in source notes -->
Let the reserved option cost $F$ per month and the on-demand one $v$ per unit of work. They cost the same at $q^*=F/v$ units. Below $q^*$ paying per use is cheaper, and above it reserving is. Discounts for committing one or three years follow the same logic with a longer period.

### Usual savings
1. Delete what nobody uses.
2. Reduce sizes after looking at real utilisation ([[Cloud Monitoring]]).
3. Turn off development resources at night: 12 hours on 22 working days is 264 hours of 730, or 36% of the cost.
4. Move old data to a cheaper tier ([[Object Storage]]).
5. Label each resource with project and owner, so that every cost has someone who can explain it.

## Examples
The prices here are invented. A small plan costs 0.02 per hour, so $730\cdot0.02=14.60$ per month, with or without visits. Paying per use costs 0.00004 per request. The break-even point is
$$
q^*=\frac{14.60}{0.00004}=365{,}000\ \text{requests per month},
$$
about 12,000 per day. A class project with 200 requests a day costs 0.24 per month if it pays per use.

## See also
[[Cloud Computing]], [[Cloud Monitoring]], [[Cloud Scalability]], [[Serverless Computing]], [[Real-time vs Batch Deployment]]
