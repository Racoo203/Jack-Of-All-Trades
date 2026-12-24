---
title: "Azure Resource Hierarchy"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Class 1 and tenant tutorial"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud1.ipynb, AzureExatec.ipynb and clase3.ipynb; Microsoft Learn, Azure Resource Manager"
tags: [cloud-computing, azure]
---
## Definition
Everything created in **Microsoft Azure** is a **resource**, and it sits in a hierarchy that decides who pays, who has access and what is deleted together:

```
tenant (Microsoft Entra ID)          who you are: users and identities
└── subscription                     the bill and the limits
    └── resource group               things with the same life
        └── resource                 database, web app, workspace...
```

- **Tenant**: one organisation's directory of users. Microsoft Entra ID is the current name of Azure Active Directory.
- **Subscription**: the unit of billing, identified by a subscription id.
- **Resource group**: a folder of resources. Each resource is in exactly one.
- **Region**: the place where a resource runs, such as `eastus`. It is a property of the resource and not a level of the tree.

## Properties
### Permissions go down
A role is assigned to an identity at some level and applies to everything below it. The usual roles are Reader, Contributor (changes things but does not give access) and Owner. Give the smallest role at the lowest level that works ([[Cloud Security]]).

### Delete by group
Deleting a resource group deletes everything in it. With one group per project or per exercise, a single command stops all the charges. The opposite also holds: a database that must survive should not share a group with an experiment.

### Choosing a region
- **Legal**: some data must stay in a country or area.
- **Latency**: near the users, and with the database and the application in the *same* region. A page that makes 20 queries in sequence across regions 60 ms apart waits 1.2 s.
- **Price and availability**: both change with the region, and a student subscription may allow only a few.

### Three ways to do the same thing
The portal, the command line (`az`) and the Python SDK all call the same service. The portal is good for exploring. Commands in a file can be repeated and reviewed. Describing the desired state in a file (Bicep, Terraform) is **infrastructure as code**, and running it twice creates nothing twice.

### Wrong tenant
A person with two accounts, personal and university, has two tenants. If the login uses the wrong one, the subscription "does not exist" even though the id is correct. The solution is to name the tenant when logging in.

## Examples
```bash
az login --tenant <tenant-id>
az account set --subscription <subscription-id>

az group create --name rg-churn-dev --location eastus
az resource list --resource-group rg-churn-dev --output table

az group delete --name rg-churn-dev      # deletes everything inside
```

> [!warning] Two details in the class notebooks
> `my_id = mi["my_id"],` ends in a comma, so `my_id` is a tuple and not a string. And the subscription id is read from a file whose name says it is confidential: that file belongs in `.gitignore`. The output of a notebook can also print the id, so clear it before publishing.

## See also
[[Cloud Computing]], [[Cloud Security]], [[Cloud Cost Management]], [[Azure Machine Learning Workspace and Compute]], [[Git and GitHub Workflow]]
