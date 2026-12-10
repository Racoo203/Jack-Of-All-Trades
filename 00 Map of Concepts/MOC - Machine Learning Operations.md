---
subject: Machine Learning Operations
type: MOC
course_code: MA3001B
status: drafted
confidence: 0
tags:
  - moc
domain: Computer Science & Data Engineering
---
## Where the notes live

Course code `MA3001B` (final-semester MLOps module). Notes live by concept under `09 Computer Science & Data Engineering/MLOps/`.

**Microsoft Certified: Machine Learning Operations Engineer Associate.** Demonstrate skills setting up infrastructure for machine learning operations (MLOps) and generative AI operations (GenAIOps) solutions on Azure, together referred to as AI operations (AIOps).

As a candidate for this Microsoft Certification, you should have subject matter expertise in setting up infrastructure for machine learning operations (MLOps) and generative AI operations (GenAIOps) solutions on Azure, together referred to as AI operations (AIOps). You need experience training, optimizing, deploying, and maintaining traditional machine learning models by using Azure Machine Learning, in addition to experience deploying, evaluating, monitoring, and optimizing generative AI applications and agents by using Microsoft Foundry.

You should have a data science background with experience in Python programming and an entry-level understanding of DevOps practices, including using tools like GitHub Actions and working with command-line interfaces (CLIs).

Additionally, you need knowledge and experience in MLOps by using:
- Machine Learning.
- Foundry.
- GitHub Actions.
- Infrastructure as code (IaC) practices with Bicep and Azure CLI.

Your responsibilities for this role include:
- Designing and implementing MLOps infrastructure.
- Implementing machine learning model lifecycle and operations.
- Designing and implementing GenAIOps infrastructure.
- Implementing generative AI quality assurance and observability.
- Optimizing generative AI systems and model performance.

You work with data scientists, DevOps teams, and stakeholders to deliver scalable AI solutions with comprehensive automation and monitoring.
# Course 1.  Operationalize machine learning models (MLOps)
Follow an end-to-end MLOps workflow across two stages. First, design a training solution, experiment with models, track training with MLflow, and tune hyperparameters. Then, build pipelines, plan an MLOps solution, automate model training with GitHub Actions, and deploy and monitor a model.
## Module 1. Get started with machine learning in Azure
Choose this module if you want to design a machine learning training solution and select Azure Machine Learning services and compute.
- Notes: [[Machine Learning Problem Definition]], [[Data Ingestion for Machine Learning]], [[Azure Machine Learning Workspace and Compute]], [[Real-time vs Batch Deployment]]
## Module 2. Experiment with Azure Machine Learning
Choose this module if you want to compare models by using automated machine learning, MLflow, and the Responsible AI dashboard.
- Notes: [[AutoML Featurization]], [[Automated Machine Learning (AutoML)]], [[MLflow Tracking]], [[Responsible AI Dashboard]]
## Module 3. Run training scripts and track models with MLflow in Azure Machine Learning
Choose this module if you want to convert notebooks to training scripts, run command jobs, and track models with MLflow.
- Notes: [[Notebook to Script Conversion]], [[Azure ML Command Jobs]], [[MLflow Tracking]], [[Querying MLflow Runs]]
## Module 4. Perform hyperparameter tuning with Azure Machine Learning
Choose this module if you want to optimize model training by tuning hyperparameters with sweep jobs in Azure Machine Learning.
## Module 5. Run pipelines in Azure Machine Learning
Choose this module if you want to automate multistep machine learning workflows with reusable components and Azure Machine Learning pipelines.
## Module 6. Automate model training with GitHub Actions
Choose this module if you want to automate and validate model training with GitHub Actions and Azure Machine Learning pipelines.
## Module 7. Deploy and monitor a model in Azure Machine Learning
Choose this module if you want to register, deploy, monitor, and roll back models by using GitHub Actions and protected environments.
# Course 2. Operationalize generative AI applications (GenAIOps)
Learn how to operationalize generative AI applications using the complete GenAIOps lifecycle. This learning path covers planning and preparing GenAIOps solutions, managing prompts for agents with version control, evaluating and optimizing agents through structured experiments, fine-tuning models for agents with Managed Training in Microsoft Foundry, automating evaluations with Microsoft Foundry and GitHub Actions, monitoring application performance and costs, and implementing distributed tracing to debug complex AI workflows.
## Module 1. Plan and prepare a GenAIOps solution
Learn how to plan and prepare a generative AI solution by defining agent specifications, designing and optimizing an agent, and applying the generative AI Operations (GenAIOps) lifecycle.
## Module 2. Manage prompts for agents in Microsoft Foundry with GitHub
Learn how to manage AI prompts as versioned assets using GitHub. Apply software engineering best practices to create, test, and promote prompt versions used in Microsoft Foundry as part of a GenAIOps workflow.
## Module 3. Evaluate and optimize AI agents through structured experiments
Learn how to optimize AI agents through structured evaluation that transforms guesswork into evidence-based engineering decisions. You'll explore how to design evaluation experiments with clear metrics for quality, cost, and performance; organize experiments using Git-based workflows; create evaluation rubrics for consistent scoring; and compare results to make informed optimization decisions.
## Module 4. Fine-tune models for AI agents with managed training in Microsoft Foundry
Explore training approaches in Microsoft Foundry and focus on Managed Training to fine-tune models for AI agents. Select fine-tuning methods, prepare training data, configure hyperparameters, and evaluate results against a baseline.
## Module 5. Automate AI evaluations with Microsoft Foundry and GitHub Actions
Learn how to implement automated evaluations for AI agent responses using Microsoft Foundry evaluators, create evaluation datasets from production data and synthetic generation, run batch evaluations with Python scripts, and integrate evaluation workflows into GitHub Actions for continuous quality assurance.
## Module 6. Monitor your generative AI application
Learn how to monitor the performance of your generative AI application using Microsoft Foundry. This module teaches you to track key metrics like latency and token usage to make informed, cost-effective deployment decisions.
## Module 7. Analyze and debug your generative AI app with tracing
Learn how to implement tracing in your generative AI applications using Microsoft Foundry and OpenTelemetry. This module teaches you to capture detailed execution flows, debug complex workflows, and understand application behavior for better reliability and optimization.