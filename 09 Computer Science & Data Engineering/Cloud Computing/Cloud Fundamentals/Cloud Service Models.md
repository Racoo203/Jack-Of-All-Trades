---
title: "Cloud Service Models"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Introduction to cloud computing"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page; NIST SP 800-145; Microsoft Learn, Shared responsibility in the cloud"
tags: [cloud-computing, cloud-fundamentals]
---
## Definition
The **service models** say which layers of a system the provider manages and which remain with the customer.

- **IaaS** (infrastructure as a service): you rent virtual machines, disks and networks, and install everything from the operating system up.
- **PaaS** (platform as a service): you deliver code or data, and the provider runs the machine and the operating system.
- **SaaS** (software as a service): you use a finished application.

| Layer | Own server | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Data, users, settings | you | you | you | you |
| Application | you | you | you, on their platform | provider |
| Operating system | you | you | provider | provider |
| Physical machines | you | provider | provider | provider |

The first row never changes: a leaked password or a public file is the customer's problem in every model.

## Properties
### The trade-off
Going from IaaS to SaaS there is less to maintain and less to decide. IaaS allows an unusual library, driver or kernel. PaaS fixes the supported versions and limits. SaaS allows only the settings the application offers.

A practical rule: take the most managed option that can do the job, and go down one level only when a specific requirement forces it.

### Azure examples
| Need | IaaS | PaaS |
|---|---|---|
| Run a web service | virtual machine | [[Azure App Service]] |
| Relational database | SQL Server on a virtual machine | [[Azure SQL Database]] |
| Files | managed disk | [[Object Storage]] |
| Train and serve models | GPU virtual machine | [[Azure Machine Learning Workspace and Compute]] |

Microsoft 365, Canvas and GitHub are SaaS.

### Finer divisions
<!-- ADDED: canonical, not in source notes -->
- **FaaS** (functions as a service) is PaaS in which the unit is one function and nothing is reserved between calls: [[Serverless Computing]].
- **Containers** are in between: you decide everything inside the image, as in IaaS, and the platform runs it, as in PaaS ([[Docker Containers]]).

## Examples
A team must publish a model as a web service.
1. **IaaS**: create a Linux machine, install Python, open the port, configure HTTPS, apply security updates each month.
2. **PaaS**: push the container to App Service. HTTPS and system updates are included.
3. **SaaS**: not an option, because the model is their own.

Option 2 fits unless the model needs, for example, a driver that the platform does not offer.

## See also
[[Cloud Computing]], [[Cloud Security]], [[Serverless Computing]], [[Azure App Service]], [[Docker Containers]]
