---
title: "Azure App Service"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, API deployment on Azure"
unit: "Cloud Deployment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B activity Despliegue de una API en Azure; Microsoft Learn, Configure a custom container for App Service"
tags: [cloud-computing, azure, deployment]
---
## Definition
**Azure App Service** runs web applications without managing the machine (PaaS, see [[Cloud Service Models]]). It accepts code in several languages or a container of your own. It provides an address with HTTPS, restarts the application if it fails, and shares the load between copies.

Two objects:
- the **plan** (*App Service plan*): the machines, their size and number. It is what is charged;
- the **web app**: the application. Several apps can share one plan, and then they compete for its CPU and memory.

## Properties
### From the container to the address
1. Build the image and try it on the computer ([[Docker Containers]]).
2. Create a private registry, **Azure Container Registry**. Its name must be unique in all Azure.
3. Build the image there with `az acr build`, or push the local one.
4. Create the plan and the web app that uses the image.
5. Tell App Service which port the container listens on.

### Three failures that look the same
In all of them the address does not answer or gives an error 5xx:
- **Port.** App Service supposes 80. If the container listens on 3100, the setting `WEBSITES_PORT=3100` is needed. `EXPOSE` in the Dockerfile is only documentation.
- **Address.** The server must listen on `0.0.0.0`. With `127.0.0.1` it only answers inside the container.
- **Permission.** The app needs the role `AcrPull` to download the image from the registry. With a managed identity there is no password to store.

The container log says which one it is, and is the first thing to read: `az webapp log tail`.

### HTTPS ends before the container
App Service decrypts the traffic and passes ordinary HTTP to the container. The application does not need a certificate.

### What is written is lost
In a Linux container, files written while it runs are lost at the next restart. Data go to a database or to [[Object Storage]].

### Tiers
| | Free | Basic | Standard | Premium |
|---|---|---|---|---|
| Copies | 1, shared | up to 3 | up to 10 | 20 or 30 |
| Automatic scaling | no | no | yes | yes |
| Test slots | 0 | 0 | 5 | 20 |

A **slot** is a second version of the app with its own address. Exchanging it with production gives a blue-green deployment ([[Model Deployment Strategies]]).

Stopping the app does not stop the charge: the plan is what costs. To stop paying, delete the plan or move it to the free tier.

## Examples
The image was built and run in a local container and answered on port 3100. The `az` commands follow the documentation and have not been run against a subscription.

```dockerfile
FROM python:3.13-slim
WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 3100
CMD ["gunicorn", "main:app", "--worker-class", "uvicorn.workers.UvicornWorker", "--workers", "2", "--bind", "0.0.0.0:3100"]
```
```bash
RG=rg-loans; REG=loansregistry; APP=loan-api; SUB=<subscription-id>

docker build -t loan-api . && docker run --rm -p 3100:3100 loan-api

az group create --name $RG --location eastus
az acr create --resource-group $RG --name $REG --sku Basic
az acr build --resource-group $RG --registry $REG --image loan-api:1 .
az appservice plan create --resource-group $RG --name plan-loans --sku B1 --is-linux
az webapp create --resource-group $RG --plan plan-loans --name $APP \
  --container-image-name $REG.azurecr.io/loan-api:1 \
  --assign-identity '[system]' --role AcrPull --scope /subscriptions/$SUB/resourceGroups/$RG \
  --acr-use-identity --acr-identity '[system]'
az webapp config appsettings set --resource-group $RG --name $APP --settings WEBSITES_PORT=3100

az group delete --name $RG       # when finished
```

`gunicorn` and `uvicorn` must be in `requirements.txt`. Use a version number in the image (`:1`) and not `latest`, so that going back is possible.

## See also
[[FastAPI]], [[Docker Containers]], [[Model Serving API]], [[Cloud Scalability]], [[Cloud Cost Management]], [[Azure Resource Hierarchy]], [[Serverless Computing]]
