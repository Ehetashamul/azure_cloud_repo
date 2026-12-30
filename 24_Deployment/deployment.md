# **Azure Deployment – Complete DevOps Notes (Basic to Advanced)**

This note covers **Azure deployment from fundamentals to enterprise-level implementation**, with practical DevOps scenarios, Azure services, CI/CD pipelines, Terraform integration, deployment strategies, troubleshooting, and interview questions.

The objective is to understand not only *how to deploy an application in Azure*, but also how deployment works in a real-world enterprise DevOps environment.

# **1. What is Deployment?**

Deployment is the process of delivering an application, its configuration, and required infrastructure into an environment where users or other systems can access it.

In simple terms:

**Developer writes code → Code is built → Tested → Packaged → Deployed → Application becomes available.**

### **Deployment lifecycle**

**1. Source Code**

GitHub / Azure Repos

**2. Build**

Compile code, install dependencies

**3. Test and Scan**

Unit tests, quality and security checks

**4. Artifact Creation**

ZIP / WAR / JAR / Docker Image

**5. Deployment**

Dev → QA → UAT → Production

**6. Monitoring and Validation**

Application Insights / Azure Monitor

## **1.1 Deployment vs Release**

These two terms are related but not identical.

| Deployment                            | Release                                |
| ------------------------------------- | -------------------------------------- |
| Installs or delivers application code | Makes functionality available to users |
| Technical activity                    | Business/product activity              |
| Can happen without user visibility    | Controls when users receive features   |
| Example: Deploy code to production    | Enable feature for customers           |

**Example:** A new application feature is deployed to production but remains disabled using a feature flag. Deployment is complete, but the feature has not been released to users.

# **2. Types of Deployment**

## **2.1 Manual Deployment**

An engineer manually copies application files or executes deployment commands on the target environment.

Example:

- Connect to Azure VM using SSH/RDP.
- Copy application files.
- Install dependencies.
- Restart application services.

**Disadvantages:**

- Human errors.
- Difficult to repeat consistently.
- Time-consuming.
- Limited auditability.
- Not suitable for frequent enterprise releases.

## **2.2 Automated Deployment**

Deployment is performed automatically using scripts and CI/CD tools.

Examples:

- Azure DevOps Pipelines.
- GitHub Actions.
- Terraform.
- Azure CLI.
- ARM/Bicep.

Benefits:

- Repeatable deployments.
- Reduced human intervention.
- Faster releases.
- Consistent environments.
- Improved traceability.

## **2.3 Continuous Deployment vs Continuous Delivery**

| Continuous Delivery                     | Continuous Deployment                  |
| --------------------------------------- | -------------------------------------- |
| Changes are always ready for production | Changes automatically go to production |
| Production approval can be manual       | No routine manual production approval  |
| Release is controlled                   | Release is automated                   |

# **3. Azure Deployment Models**

Azure supports multiple deployment approaches depending on application architecture.

[Linux resources at Microsoft | Microsoft Learn](https://images.openai.com/static-rsc-4/1TefzeOSCgA2lB0fc0odVmBARKc_YUC9FtuMNk7MZcRU-DNdb6PAEHWIZVVOqe92AmuzslQggmcQ0wpf7XJRn907TbscIk_KuGpFQUKStGQ-uq1MRFgxzyZT2e4sjm1GK66tu1VsLUBOk4ENGDuwRPtH7SjGzNsD-f00Z6O3RIE?purpose=inline)

**1. IaaS Deployment**

Deploy applications on Azure Virtual Machines.

Example: Deploy Java/Python application on Linux VM using Ansible or shell scripts.

[Common web application architectures - .NET | Microsoft Learn](https://images.openai.com/static-rsc-4/5oQ-PSNwa6_75KNnJMaptTXiC23S71sP4a4y-LLtkhIPL2ROjN1MKk53qd_Y4d4FOlSAhWC2Y73h9Zgda4O3m_3gJopBkVp-e_c8V-rorhOVxtJyrfu7BdmCtxEhkZpm7jbMZm5Yjgpe_8Xa6TQ3AJ_GsPmRXCw6kjZ518XXyWM?purpose=inline)

**2. PaaS Deployment**

Deploy applications using Azure App Service.

Azure manages the underlying OS and platform infrastructure.

[Getting Started with Azure Kubernetes Service (AKS): Best Practices | by Phillip Vakar | Medium](https://images.openai.com/static-rsc-4/ZURfWRkaC-2ifJ4hvrxVhJ8Qzd9oZOLmOLofAMl5Igx5ZzAnn-DqzBFjbDt7ArwbFlQPtq20WLjyzXjxMNVaE4JEneaStwHsVMh7LsdwB5zOJ-1SUaq7JSZWgFI16P5Xm7vc5Gt5-ViWXajQ-iok6KcFsJ3dUVNrpNeAcdY1VQQ?purpose=inline)

**3. Container Deployment**

Deploy Docker containers using Azure Container Apps or AKS.

[Azure Serverless Computing - Scaler Topics](https://images.openai.com/static-rsc-4/Da5mOpBis7bXV4PmzZymk7lKo3--Ck1f3xBq52Bsn4pe4ghIRSWbaeyElIvPw-jfQpdkONTT6qRHRSRmesXxqqvFJCm9wjQLAunmXWPlnEmZtayMPd12Nyg5hou82tkSaYyIoXq_cyLYLeyn2V179bmcdNEWChTy7QnEhEGMxTs?purpose=inline)

**4. Serverless Deployment**

Deploy event-driven functions using Azure Functions.

# **4. Azure App Service Deployment**

Azure App Service is a fully managed PaaS service used to host web applications, REST APIs and backend applications.

Supported technologies include:

- .NET
- Java
- Python
- Node.js
- PHP
- Custom containers

### **Deployment architecture**

[Best Practices für die Bereitstellung - Azure App Service | Microsoft Learn](https://images.openai.com/static-rsc-4/j41lq78lFYWUbi-8_l-CUXrIrmjHVjKNjAx-GdhgqV_xtH8r2TNrDb7CJE9czOcoo6YSrEYRtm9x9pCbZLCL7m8Zf9nLPhZNJcbddYoHOA1T6p_TT9F6FwGwnCzXaeRV6mlLiHsFqx4IcPK_-BMzUAKwt063c5QfBwVqvb5U5bg?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/de-de/azure/app-service/deploy-best-practices?utm_source=chatgpt.com)

### **Deployment methods**

1. Azure Portal.
2. Azure CLI.
3. Azure DevOps Pipeline.
4. GitHub Actions.
5. ZIP Deploy.
6. Web Deploy.
7. Container image deployment.
8. Run From Package.

### **Example: Deploy Python application using Azure CLI**

```bash
az login

az account set --subscription "<subscription-id>"

az webapp deploy \
  --resource-group my-rg \
  --name my-python-app \
  --src-path app.zip \
  --type zip
```

### **Important concepts**

| Concept              | Purpose                                 |
| -------------------- | --------------------------------------- |
| App Service Plan     | Provides compute resources              |
| Web App              | Hosts application                       |
| Deployment Slot      | Separate deployment environment         |
| Application Settings | Stores application configuration        |
| Managed Identity     | Secure access to Azure resources        |
| VNet Integration     | Outbound connectivity to VNet resources |
| Private Endpoint     | Private inbound connectivity            |
| Custom Domain        | Maps your domain to the application     |
| TLS/SSL              | Secures application traffic             |

# **5. Deployment Strategies**

Deployment strategy defines how a new application version is introduced into the existing production environment.

This is one of the most important topics for DevOps interviews.

## **5.1 Recreate Deployment**

In this strategy:

1. Stop the existing application.
2. Remove or replace the old version.
3. Deploy the new version.
4. Start the application.

[6 Deployment Strategies for Smooth Software Updates | Relia Software](https://images.openai.com/static-rsc-4/cBuFEZKorRMAMcEKrp7OhC5v5uPDMYMHcn09CYo5Gl3dQU1wWjEe0IsDz1EqmtJLpXxAqxzkzxYxAVAsl9-dO1dKn0T3KX-Q8N5EUPUixCu_Z7qncrGaSlV-r00DY1K2JIBFC4OeQWWRCACtkg5qWVMeRD8hY8sHZxkLXbQpDvA?purpose=inline)

[reliasoftware.com](https://reliasoftware.com/blog/deployment-strategy?utm_source=chatgpt.com)

**Advantages:**

- Simple to implement.
- Easy to manage.

**Disadvantages:**

- Application downtime.
- Not suitable for highly available applications.

Example: Replacing an application running on a single Azure VM.

## **5.2 Rolling Deployment**

In rolling deployment, application instances are updated gradually rather than all at once.

Example: Suppose an application runs on four VMs.

- First, update VM1.
- Then update VM2.
- Then update VM3.
- Finally update VM4.

[The Two Pillars of Software Delivery: Release & Deployment Strategies](https://images.openai.com/static-rsc-4/mhlswxI0oYC83EYHaYAav9tNftsHYRXyXLGs7z38c53GOvJWcwEDPRwkI30hAKVIj8XJyGqiPY5hLicwHE-5gQYUC-t_r5D3EccDESo24hVZ6LfNQw4-imkizae33LGP1_joTlRJKUpXl_THFBFyPYyd3vYVwL3-CItsaGuNpvI?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/two-pillars-software-delivery-release-deployment-satya--7zmhc?utm_source=chatgpt.com)

**Advantages:**

- Reduced downtime.
- No need for a complete duplicate infrastructure.
- Gradual replacement.

**Disadvantages:**

- Old and new versions run simultaneously.
- Application and database compatibility must be maintained.
- Rollback can be more complicated.

**Azure examples:**

- AKS rolling updates.
- VM-based deployment using Azure DevOps rolling strategy.

## **5.3 Blue-Green Deployment**

Blue-Green deployment uses two separate but equivalent environments.

- Blue = Current production environment.
- Green = New application version.

[5 Must-Know Deployment Strategies - by Saurabh Dashora](https://images.openai.com/static-rsc-4/li2dib3Nf-4pWrAYHf3qIhdZcEwHjPh9pYncGsv4XF-1xkSYOSt_26SNx353ZiobYS2NcxXtqieCaO7R6IdkYy1Bngrq36gjlYTxQ2KyY01ihnXm7_v3DRvVkhZOFyh-43T-DqL2RAt8HpTctOCSJaBr1uH-A2-Chx3TJ6dQz2k?purpose=inline)

[newsletter.systemdesigncodex.com](https://newsletter.systemdesigncodex.com/p/5-must-know-deployment-strategies?utm_source=chatgpt.com)

### **Working**

1. Blue environment serves production traffic.
2. Deploy the new version to Green.
3. Perform testing on Green.
4. Switch production traffic from Blue to Green.
5. Monitor the new application.
6. If something goes wrong, redirect traffic to Blue.

**Advantages:**

- Minimal downtime.
- Fast rollback.
- New version can be tested before production traffic is switched.

**Disadvantages:**

- Requires additional infrastructure.
- Infrastructure cost can increase.
- Database compatibility requires careful planning.

**Azure implementation:**

- Azure App Service Deployment Slots.
- Azure Front Door.
- Application Gateway.
- AKS with separate deployments/services.

## **5.4 Canary Deployment**

Canary deployment gradually exposes the new application version to a small percentage of users.

Example:

[Release Strategies in Kubernetes: From Canary Deployments to Progressive Delivery | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/cJv-pV783BplnCagXuIGxMXBqXegytfCgb2d41e4L1IX2b9mRyj1mQ3xopxBN8MN81iTAJ39b2j7Osb6AhkIOuVlX5tNp4hJOVoSgoWRxWZeSjggWFFNZ4gCgGwEMAct72L7vXbZddVK5lE8azgCzPT-izJFcsihlrKBHd54J3A?purpose=inline)

[medium.com](https://medium.com/%40salwan.mohamed/release-strategies-in-kubernetes-from-canary-deployments-to-progressive-delivery-b8ea8fdf7906?utm_source=chatgpt.com)

| Phase   | New version traffic |
| ------- | ------------------- |
| Phase 1 | 5%                  |
| Phase 2 | 25%                 |
| Phase 3 | 50%                 |
| Phase 4 | 100%                |

### **Working**

1. Deploy the new version.
2. Route a small amount of traffic to it.
3. Monitor errors, latency and application health.
4. Increase traffic gradually if everything is healthy.
5. Roll back traffic if issues occur.

**Advantages:**

- Limits the impact of failures.
- Real-user validation.
- Gradual release.

**Disadvantages:**

- More complex traffic management.
- Requires strong monitoring.
- Both versions must coexist safely.

**Azure implementation:**

- Azure Front Door.
- Application Gateway.
- AKS with traffic management solutions.
- Azure App Service traffic routing.

## **5.5 A/B Deployment**

A/B deployment distributes users between two application versions to compare functionality or user experience.

Example:

- Group A receives version 1.
- Group B receives version 2.
- Product teams compare conversion rates and user behaviour.

It is commonly used for product experimentation and feature evaluation.

### **Deployment strategies comparison**

| Strategy   | Downtime        | Extra infrastructure | Rollback                  |
| ---------- | --------------- | -------------------- | ------------------------- |
| Recreate   | Possible        | Low                  | Redeployment required     |
| Rolling    | Usually minimal | Low                  | Gradual/redeploy          |
| Blue-Green | Minimal         | High                 | Fast traffic switch       |
| Canary     | Minimal         | Depends              | Stop rollout / redirect   |
| A/B        | Minimal         | Depends              | Change traffic allocation |

**Interview point:** Blue-Green focuses on switching between two environments, whereas Canary focuses on gradually increasing traffic to a new version.

# **6. Azure DevOps CI/CD Deployment Pipeline**

Azure DevOps provides automated pipelines to build, test and deploy applications.

### **Important pipeline components**

| Component          | Explanation                                 |
| ------------------ | ------------------------------------------- |
| Repository         | Stores application source code              |
| Pipeline           | Defines automation workflow                 |
| Agent              | Executes pipeline tasks                     |
| Agent Pool         | Collection of agents                        |
| Stage              | Major phase of the pipeline                 |
| Job                | Collection of steps                         |
| Step               | Individual script or task                   |
| Artifact           | Packaged output of the build                |
| Environment        | Deployment target such as Dev or Production |
| Service Connection | Secure connection to Azure                  |
| Variable Group     | Stores shared configuration and variables   |
| Approval           | Controls deployment authorization           |

The execution hierarchy is:

**Pipeline**

**Stage**

**Job**

**Steps**

Tasks / Bash / PowerShell / Scripts

Microsoft documentation: [Azure Pipelines key concepts](https://learn.microsoft.com/en-us/azure/devops/pipelines/get-started/key-pipelines-concepts?view=azure-devops\&utm_source=chatgpt.com).

## **6.1 CI vs CD**

**Continuous Integration (CI)**

Developers frequently merge code into a shared repository.

The CI pipeline performs:

- Code checkout.
- Dependency installation.
- Compilation/build.
- Unit testing.
- Code quality analysis.
- Security scanning.
- Artifact publishing.

**Continuous Delivery/Deployment (CD)**

Takes the validated artifact and deploys it into target environments.

Example:

```plaintext
Developer Push
      |
      v
Azure Repos
      |
      v
CI Pipeline
      |
      +--> Build
      +--> Unit Test
      +--> SonarQube
      +--> Security Scan
      |
      v
Publish Artifact
      |
      v
CD Pipeline
      |
      v
Deploy DEV
      |
      v
Deploy QA
      |
      v
Manual Approval
      |
      v
Deploy PROD
      |
      v
Health Check
```

## **6.2 Multi-Stage YAML Pipeline**

A multi-stage pipeline allows us to manage build and deployment activities in one YAML file.

Example:

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

stages:

# Stage 1: Build
- stage: Build
  displayName: Build Application

  jobs:
  - job: BuildJob

    steps:
    - checkout: self

    - script: |
        echo "Installing dependencies"
        echo "Building application"
        echo "Running unit tests"
      displayName: Build and Test

    - publish: $(Build.SourcesDirectory)
      artifact: application

# Stage 2: Deploy Dev
- stage: Deploy_Dev
  dependsOn: Build

  jobs:
  - deployment: DeployDev

    environment: Dev

    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: application

          - script: |
              echo "Deploying to DEV"

# Stage 3: Deploy QA
- stage: Deploy_QA
  dependsOn: Deploy_Dev

  jobs:
  - deployment: DeployQA

    environment: QA

    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: application

          - script: |
              echo "Deploying to QA"

# Stage 4: Deploy Production
- stage: Deploy_Prod
  dependsOn: Deploy_QA

  jobs:
  - deployment: DeployProd

    environment: Production

    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: application

          - script: |
              echo "Deploying to PROD"
```

**Important:** This is a learning skeleton. The build and deployment commands are placeholders. In a real pipeline, configure actual build tools, publish a deployable package, download that same package and use the appropriate Azure deployment task or CLI command.

### **Important YAML keywords**

| Keyword       | Purpose                          |
| ------------- | -------------------------------- |
| `trigger`     | Automatically starts pipeline    |
| `pool`        | Defines agent pool               |
| `stages`      | Defines pipeline stages          |
| `jobs`        | Defines jobs                     |
| `steps`       | Defines tasks and scripts        |
| `dependsOn`   | Defines stage/job dependency     |
| `condition`   | Controls execution               |
| `environment` | Specifies deployment environment |
| `strategy`    | Defines deployment approach      |
| `deployment`  | Creates a deployment job         |
| `publish`     | Publishes an artifact            |
| `download`    | Downloads an artifact            |

Microsoft documentation: [Azure Pipelines stages](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/stages?tabs=yaml\&view=azure-devops\&utm_source=chatgpt.com).

# **7. Azure DevOps Environments**

An environment represents the target where an application is deployed.

Typical environments:

| Environment | Purpose                     |
| ----------- | --------------------------- |
| DEV         | Developer testing           |
| QA          | Quality assurance           |
| UAT         | User acceptance testing     |
| STAGING     | Production-like validation  |
| PROD        | Live production environment |

### **Why use environments?**

- Track deployment history.
- Manage deployment approvals.
- Control access to production.
- Maintain environment-specific deployment records.
- Apply checks before deployment.

Example:

```yaml
- deployment: DeployProduction

  environment: Production

  strategy:
    runOnce:
      deploy:
        steps:
        - script: echo "Deploying application"
```

### **Approvals and Checks**

Suppose a developer pushes code and the pipeline successfully completes Dev and QA deployment.

Before Production deployment, an approval is required from the authorized manager.

Workflow:

```plaintext
QA Deployment Successful
          |
          v
Production Stage
          |
          v
Approval Required
          |
     +----+----+
     |         |
   Approve   Reject
     |         |
     v         v
 Deploy     Stop Pipeline
 Production
```

**Important interview concept:** Configure production approvals and checks on the Azure DevOps Environment or other protected resource. These checks are managed outside the YAML file, so pipeline authors cannot simply remove them by changing YAML.

Microsoft documentation:

- [Azure DevOps Environments](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/environments?view=azure-devops\&utm_source=chatgpt.com)
- [Approvals and checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops\&utm_source=chatgpt.com)

# **8. Azure Service Connections**

A service connection allows Azure DevOps to securely authenticate with external services such as Azure subscriptions.

Example:

```plaintext
Azure DevOps Pipeline
        |
        v
Service Connection
        |
        v
Microsoft Entra ID
        |
        v
Azure Subscription
        |
        v
Azure Resources
```

### **Types of authentication**

1. Service Principal with client secret.
2. Service Principal with certificate.
3. Workload Identity Federation (WIF).

### **Workload Identity Federation**

WIF allows Azure DevOps to authenticate with Microsoft Entra ID without maintaining a long-lived client secret.

Working:

1. Azure DevOps requests an identity token.
2. Microsoft Entra ID validates the federated identity.
3. Entra ID issues an access token.
4. Pipeline uses the access token to access authorized Azure resources.

**Advantages:**

- No long-lived client secret.
- Reduced secret management.
- Improved security.
- Supports automated deployments.

### **Best practices**

- Use WIF wherever supported.
- Apply least-privilege RBAC permissions.
- Avoid Owner permissions unless required.
- Separate service connections for environments when appropriate.
- Restrict production service connections to authorized pipelines.

# **9. Terraform vs Application Deployment**

This is particularly important in an Azure DevOps project.

Terraform and application deployment are two different activities.

| Terraform                     | Application Deployment                    |
| ----------------------------- | ----------------------------------------- |
| Infrastructure provisioning   | Application delivery                      |
| Creates Azure resources       | Deploys application code                  |
| Manages infrastructure state  | Manages application versions              |
| Uses `.tf` files              | Uses ZIP, WAR, JAR, container images etc. |
| Creates VM, VNet, App Service | Deploys application into those services   |

### **Real-world deployment architecture**

```plaintext
              Azure DevOps
                   |
          +--------+--------+
          |                 |
          v                 v
   Infrastructure CI     Application CI
          |                 |
          v                 v
     Terraform Plan      Build & Test
          |                 |
       Approval           Artifact
          |                 |
          v                 v
     Terraform Apply     Application CD
          |                 |
          v                 v
     Azure Resources <-- Deploy Application
          |
          v
    Azure App Service
       / AKS / VM
```

### **Example**

Suppose you are deploying a Python FastAPI application.

**Infrastructure pipeline:**

- Create Resource Group.
- Create VNet and subnet.
- Create App Service Plan.
- Create App Service.
- Configure Managed Identity.
- Configure Key Vault access.

**Application pipeline:**

- Checkout FastAPI source code.
- Install dependencies.
- Run tests.
- Create deployment package.
- Deploy package to App Service.
- Validate application endpoint.

**Important:** Infrastructure should normally be provisioned before application deployment, although infrastructure and application pipelines can be independently maintained and triggered.

# **10. Container-Based Deployment**

In modern DevOps, applications are frequently packaged into Docker images and deployed using container platforms.

### **Container deployment architecture**

[ACR - Azure Container Registry](https://images.openai.com/static-rsc-4/ZaJnlQvFZpkVTK8uXbYQABp9dDMrfTTroMVySKpGdaUjNUmsDWeWS8qaT_-QjqbsNu0EJyKainwopMTCy5yZIaH1HKVPvr3zNbuqWPXxIDnI2cexRIbW509LMnNRhdG0jYkAnSS9dU0NW3gyrJUKfWepnE49PdMpAksWXcbLWfM?purpose=inline)

[pt.linkedin.com](https://pt.linkedin.com/pulse/acr-azure-container-registry-erick-medeiros?utm_source=chatgpt.com)

Typical workflow:

```plaintext
Developer
    |
    v
Git Repository
    |
    v
Azure DevOps CI Pipeline
    |
    v
Docker Build
    |
    v
Docker Image
    |
    v
Azure Container Registry (ACR)
    |
    v
AKS / Azure Container Apps
    |
    v
Application Running
```

## **10.1 Azure Container Registry (ACR)**

ACR is a private container registry used to store and manage Docker and OCI container images.

Example:

```bash
# Login to Azure
az login

# Login to ACR
az acr login --name myregistry

# Build image
docker build -t myregistry.azurecr.io/nextops:1.0 .

# Push image
docker push myregistry.azurecr.io/nextops:1.0
```

## **10.2 Deploying to AKS**

AKS (Azure Kubernetes Service) is a managed Kubernetes service.

After pushing the image to ACR, Kubernetes can pull the image and deploy it.

Example Kubernetes deployment:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nextops-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nextops

  template:
    metadata:
      labels:
        app: nextops

    spec:
      containers:
      - name: nextops
        image: myregistry.azurecr.io/nextops:1.0

        ports:
        - containerPort: 8000
```

Deploy:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Check application logs:

```bash
kubectl logs <pod-name>
```

Check deployment rollout:

```bash
kubectl rollout status deployment/nextops-app
```

Rollback:

```bash
kubectl rollout undo deployment/nextops-app
```

### **Important AKS deployment concepts**

| Concept         | Purpose                                        |
| --------------- | ---------------------------------------------- |
| Deployment      | Manages application replicas                   |
| Pod             | Smallest deployable Kubernetes unit            |
| Service         | Exposes application networking                 |
| Ingress         | Manages external HTTP/HTTPS access             |
| ConfigMap       | Stores non-sensitive configuration             |
| Secret          | Stores sensitive configuration data            |
| HPA             | Automatically scales pod replicas              |
| Readiness Probe | Checks whether a container can receive traffic |
| Liveness Probe  | Checks whether a container is healthy          |

# **11. Configuration and Secrets Management**

Applications require different configurations for different environments.

Example:

| Configuration        | DEV        | QA        | PROD        |
| -------------------- | ---------- | --------- | ----------- |
| Database             | Dev DB     | QA DB     | Prod DB     |
| API URL              | Dev API    | QA API    | Prod API    |
| Log Level            | Debug      | Info      | Warning     |
| Database Credentials | Dev secret | QA secret | Prod secret |

### **Where should we store configurations?**

- Azure App Service Application Settings.
- Azure DevOps Variable Groups.
- Azure Key Vault.
- Kubernetes ConfigMaps.
- Kubernetes Secrets.
- Environment variables.

### **Azure Key Vault integration**

Key Vault provides secure storage for:

- Passwords.
- API keys.
- Connection strings.
- Certificates.
- Encryption keys.

Recommended architecture:

```plaintext
Azure DevOps Pipeline
         |
         v
Managed Identity / Service Connection
         |
         v
Azure Key Vault
         |
         v
Retrieve Authorized Secrets
         |
         v
Application Deployment
```

**Best practices:**

1. Never hardcode credentials in source code.
2. Do not commit secrets to Git.
3. Use Key Vault for sensitive values.
4. Use separate secrets for different environments.
5. Apply least-privilege access.
6. Rotate credentials when necessary.
7. Prefer Managed Identity for application-to-Azure authentication.

# **12. Deployment Approaches for Different Azure Services**

Different Azure services have different deployment mechanisms.

| Azure Service        | Deployment Method                              |
| -------------------- | ---------------------------------------------- |
| Virtual Machine      | SSH/RDP, scripts, Ansible, extensions          |
| App Service          | ZIP Deploy, deployment slots, container        |
| Azure Functions      | Functions Core Tools, Azure DevOps, ZIP Deploy |
| AKS                  | kubectl, Helm, Azure DevOps                    |
| Azure Container Apps | Container image, revisions                     |
| Static Web Apps      | GitHub Actions, Azure Pipelines                |
| Azure SQL            | DACPAC, SQL scripts                            |
| Azure Storage        | Azure CLI, AzCopy                              |
| Azure Data Factory   | ARM/Bicep templates, CI/CD integration         |

### **Application vs Infrastructure deployment**

For an enterprise environment, deployments are often divided into:

- Infrastructure deployment: Terraform, Bicep or ARM.
- Application deployment: Azure Pipelines, GitHub Actions.
- Database deployment: DACPAC or migration scripts.
- Configuration deployment: Key Vault, App Settings, ConfigMaps.

# **13. Database Deployment and Migration**

Application deployments often require database schema changes.

Example:

An existing application has a `Users` table. A new application version requires an additional `EmailVerified` column.

A database migration changes the schema while preserving existing data.

### **Types of database changes**

- Schema migration.
- Table creation.
- Column addition or modification.
- Stored procedure updates.
- Index creation.
- Data migration.

### **Important concept: Backward-compatible migration**

Suppose version 1 of an application is running in production.

You want to deploy version 2, which requires a new database column.

A safer approach is:

1. Add the new column without breaking version 1.
2. Deploy version 2.
3. Migrate or populate existing data.
4. Validate the new application.
5. Remove obsolete database structures in a later release.

This approach is useful for rolling and blue-green deployments because old and new application versions may coexist temporarily.

**Interview point:** Never assume that rolling back application code automatically rolls back database schema changes.

# **14. Deployment Rollback and Recovery**

Rollback means restoring the application to a previously working version when a deployment fails.

### **Common rollback methods**

| Deployment Type   | Rollback Method                   |
| ----------------- | --------------------------------- |
| App Service Slots | Swap slots back                   |
| AKS               | `kubectl rollout undo`            |
| VM Deployment     | Restore previous package/version  |
| Container Apps    | Activate previous revision        |
| Blue-Green        | Switch traffic back               |
| Canary            | Stop rollout and redirect traffic |

### **Example: App Service rollback**

Suppose:

- Production slot contains version 1.
- Staging slot contains version 2.
- Version 2 is swapped into production.
- After deployment, application errors increase.

Solution:

Swap the slots again to return the previous production version.

[Azure Release Pipelines-DevOps. A Release Pipeline consumes the… | by Always learning | Medium](https://images.openai.com/static-rsc-4/a-3237Tqurirox_z-dUK1R8ALUHLYJkpq6IC-r9ZwlfBQRQxbSQJSCTBRVxivr7A0BBGgxZI89AWiG53O6AsPXo4OAF46MtrTpAQHDcmUwDnSdk-8nfwluJ5BI8JAPU6tloTPaEt1lXnOfcC__GZRVOT-PugzsSIOWBYPforAe8?purpose=inline)

[ibrahims.medium.com](https://ibrahims.medium.com/azure-release-pipelines-devops-c23bd4c43066?utm_source=chatgpt.com)

### **Important difference**

**Rollback vs Rollforward**

- Rollback: Return to the previous stable version.
- Rollforward: Fix the problem and deploy a new corrected version.

### **Deployment health checks**

After deployment, validate:

- Application availability.
- HTTP response status.
- CPU and memory usage.
- Application exceptions.
- Database connectivity.
- API response time.
- Dependency availability.

Example:

```bash
curl -f https://myapp.azurewebsites.net/health
```

If the health endpoint returns an unsuccessful HTTP status, the deployment validation should fail.

# **15. Deployment Monitoring**

Deployment does not finish simply because the pipeline reports success.

We must validate whether the application is working properly.

### **Azure monitoring services**

| Service              | Purpose                              |
| -------------------- | ------------------------------------ |
| Azure Monitor        | Central monitoring platform          |
| Application Insights | Application performance monitoring   |
| Log Analytics        | Central log analysis                 |
| Azure Alerts         | Notifications for defined conditions |
| Activity Log         | Tracks Azure resource operations     |
| Container Insights   | Monitors container workloads         |

### **Important metrics**

- HTTP 5xx errors.
- HTTP 4xx errors.
- Request duration.
- Failed requests.
- CPU utilization.
- Memory utilization.
- Pod restart count.
- Application availability.

Example KQL query:

```kusto
requests
| where timestamp > ago(1h)
| where success == false
| summarize FailedRequests = count()
    by bin(timestamp, 5m)
```

This helps identify unsuccessful application requests over time.

### **Deployment validation workflow**

```plaintext
Deployment Completed
        |
        v
Health Check
        |
        v
Application Insights
        |
        v
Check Error Rate
        |
        v
Check Response Time
        |
   +----+----+
   |         |
 Healthy   Unhealthy
   |         |
   v         v
Continue   Rollback /
Release    Troubleshoot
```

# **16. Deployment Security Best Practices**

Security must be integrated into the complete deployment lifecycle.

| Security Practice            | Purpose                                |
| ---------------------------- | -------------------------------------- |
| RBAC                         | Restrict resource access               |
| Managed Identity             | Avoid application credentials          |
| Workload Identity Federation | Secure pipeline authentication         |
| Key Vault                    | Secure secret management               |
| Private Endpoint             | Private resource connectivity          |
| NSG                          | Control network traffic                |
| Azure Firewall               | Centralized network security           |
| Defender for Cloud           | Security posture and threat protection |
| Image Scanning               | Identify container vulnerabilities     |
| Branch Policies              | Protect source code                    |
| Approval Checks              | Control production deployment          |

### **Enterprise-level deployment controls**

1. Only authorized users can approve production deployments.
2. Production deployment must use approved artifacts.
3. Secrets must never be exposed in pipeline logs.
4. Service connections should follow least privilege.
5. Container images should be scanned.
6. Deployment activities should be audited.
7. Separate development and production permissions.
8. Protect production resources using environment checks.

# **17. Real-World Enterprise Deployment Architecture**

Consider a project named **NextOps**, where frontend, backend and database are maintained in separate repositories.

### **Repository structure**

```plaintext
NextOps/
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── azure-pipelines.yml
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── azure-pipelines.yml
│
├── database/
│   ├── migrations/
│   └── azure-pipelines.yml
│
└── infrastructure/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── azure-pipelines.yml
```

### **End-to-end architecture**

[Case Studies](https://images.openai.com/static-rsc-4/jbDTnODiHihbJqXbxp6x_SCVze60PW8PzZQisSmGRSnD_lSe5lcyoA81j9UD2s9TE8XTZtm3B_X_QBdraFUjV1pSpvMV5jWXNQWNzOO5MCBM3wooT-HYFDMMMb-Din6CBk736tqubk-h3o55U_z_Daf012UDxFcRrhXVfjc7vpM?purpose=inline)

[mohsinrubel.com](https://mohsinrubel.com/case_studies?utm_source=chatgpt.com)

### **Deployment execution flow**

**Step 1: Infrastructure deployment**

Terraform provisions:

- Resource Groups.
- Virtual Networks.
- Subnets.
- Azure Container Registry.
- AKS.
- Key Vault.
- Monitoring resources.

**Step 2: Frontend deployment**

- Pull frontend repository.
- Install Node.js dependencies.
- Run tests.
- Build frontend.
- Publish artifact or container image.
- Deploy to the hosting service.

**Step 3: Backend deployment**

- Pull backend repository.
- Install Python dependencies.
- Run unit tests.
- Build Docker image.
- Push image to ACR.
- Deploy to AKS.

**Step 4: Database deployment**

- Execute migration scripts.
- Validate schema.
- Verify database connectivity.

**Step 5: Environment deployment**

```plaintext
DEV
 |
 v
QA
 |
 v
UAT
 |
 v
Production Approval
 |
 v
PROD
 |
 v
Monitoring
```

**Step 6: Post-deployment validation**

- Check frontend accessibility.
- Check backend API.
- Validate database connectivity.
- Check application logs.
- Check monitoring alerts.

This is a typical enterprise pattern. Actual hosting choices and deployment ordering depend on the application architecture.

# **18. Advanced Azure DevOps Deployment Concepts**

These concepts are important for senior DevOps and Azure Cloud interviews.

| Concept               | Explanation                                                        |
| --------------------- | ------------------------------------------------------------------ |
| Immutable Artifact    | Build once and deploy the same artifact across environments        |
| Artifact Versioning   | Maintain version information for each build                        |
| Deployment Gates      | Automated checks before allowing deployment                        |
| Environment Approvals | Manual authorization before deployment                             |
| Feature Flags         | Enable/disable features without redeployment                       |
| Deployment Freeze     | Temporarily stop production releases                               |
| Automated Rollback    | Automatically recover from deployment failure                      |
| Infrastructure Drift  | Difference between actual infrastructure and desired configuration |
| Deployment Lock       | Prevent simultaneous deployments                                   |
| GitOps                | Manage deployment state through Git repositories                   |
| Progressive Delivery  | Gradually expose new application versions                          |
| Shift-left Security   | Perform security checks early in CI/CD                             |

## **18.1 Build Once, Deploy Anywhere**

This is a very important DevOps principle.

Suppose a pipeline generates artifact version `1.0.5`.

The same artifact should be deployed to:

```plaintext
Build Artifact: 1.0.5
       |
       v
     DEV
       |
       v
      QA
       |
       v
     UAT
       |
       v
     PROD
```

We should not rebuild the application separately for every environment.

Why?

- Ensures consistency.
- Reduces build-related differences.
- Improves traceability.
- Simplifies troubleshooting.
- Makes rollback easier.

Environment-specific configurations should be injected during deployment or application startup.

## **18.2 GitOps**

GitOps is an operational approach where Git acts as the source of truth for the desired state of infrastructure and applications.

Example:

- Developer changes Kubernetes deployment YAML.
- Changes are committed to Git.
- GitOps controller detects changes.
- Controller reconciles the Kubernetes cluster with the desired configuration.

Popular tools:

- Argo CD.
- Flux CD.

**Traditional CI/CD vs GitOps**

| Traditional CI/CD                     | GitOps                              |
| ------------------------------------- | ----------------------------------- |
| Pipeline often pushes changes         | Controller pulls desired state      |
| Pipeline executes deployment commands | Controller reconciles cluster state |
| Deployment credentials in pipeline    | Cluster-side controller identity    |
| Commonly imperative                   | Commonly declarative                |

# **19. Common Deployment Issues and Troubleshooting**

| Problem                      | Possible Cause                             | Solution                                    |
| ---------------------------- | ------------------------------------------ | ------------------------------------------- |
| 401 Unauthorized             | Authentication failure                     | Check identity and credentials              |
| 403 Forbidden                | Insufficient permissions                   | Verify RBAC                                 |
| 404 Not Found                | Incorrect application route                | Check routing and application configuration |
| 500 Internal Server Error    | Application exception                      | Check application logs                      |
| 502 Bad Gateway              | Backend unavailable                        | Check backend health                        |
| 503 Service Unavailable      | App unavailable or overloaded              | Check capacity and application status       |
| Docker image pull failure    | ACR authentication issue                   | Check registry permissions                  |
| Pod CrashLoopBackOff         | Application/container crash                | Inspect pod logs and events                 |
| Pipeline deployment failure  | Incorrect task/configuration               | Inspect pipeline logs                       |
| Terraform deployment failure | Resource conflict or permission issue      | Inspect plan and Azure activity logs        |
| Database connection failure  | Incorrect connection string/network access | Check Key Vault, firewall and connectivity  |

### **Useful troubleshooting commands**

**Azure CLI**

```bash
az account show

az webapp list \
  --resource-group my-rg

az webapp log tail \
  --name myapp \
  --resource-group my-rg
```

**Docker**

```bash
docker ps
docker images
docker logs <container-id>
docker inspect <container-id>
```

**Kubernetes**

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events
kubectl rollout status deployment/myapp
```

**Terraform**

```bash
terraform validate
terraform plan
terraform state list
terraform show
```

# **20. Deployment Best Practices – Interview Checklist**

Use this checklist when designing a production-ready deployment pipeline.

- Build and test application automatically.
- Perform code quality and security scanning.
- Publish versioned artifacts.
- Use the same artifact across environments.
- Separate infrastructure and application deployment.
- Use Azure DevOps environments.
- Configure production approvals and checks.
- Use Workload Identity Federation.
- Store secrets in Azure Key Vault.
- Use deployment slots or progressive deployment where appropriate.
- Perform post-deployment health checks.
- Enable monitoring and alerting.
- Maintain a rollback strategy.
- Track deployment history.
- Protect production branches and resources.

# **21. Important Azure Deployment Interview Questions**

## **Basic Level**

**Q1. What is deployment?**

Deployment is the process of delivering application code, configuration and dependencies to a target environment so that the application can run.

**Q2. What is the difference between CI and CD?**

CI focuses on integrating, building and testing code. CD focuses on delivering validated application artifacts to target environments.

**Q3. What is an artifact?**

An artifact is the output of the build process, such as ZIP, JAR, WAR or Docker image, which is used for deployment.

**Q4. What is an Azure DevOps Environment?**

It is a logical collection of deployment targets such as VMs, Kubernetes clusters and other resources, with deployment history and control capabilities.

**Q5. What is a service connection?**

It provides secure authentication between Azure DevOps and external services such as an Azure subscription.

## **Intermediate Level**

**Q6. Explain Blue-Green deployment.**

Two equivalent environments are maintained. The new version is deployed and validated in the inactive environment, and traffic is switched when validation succeeds.

**Q7. What is Canary deployment?**

A new application version is initially exposed to a small percentage of users. Traffic is increased gradually after successful monitoring.

**Q8. What is the difference between Rolling and Blue-Green deployment?**

Rolling updates existing instances gradually. Blue-Green uses two separate environments and switches traffic between them.

**Q9. How do you achieve zero-downtime deployment in Azure?**

Depending on architecture, use App Service Deployment Slots, AKS rolling updates, Blue-Green deployment or progressive traffic routing, along with health checks and backward-compatible changes.

**Q10. How do you roll back an Azure App Service deployment?**

If using deployment slots, swap the previous production version back into production. Alternatively, redeploy the previous known-good artifact.

## **Advanced Level**

**Q11. How do you deploy the same artifact across Dev, QA and Production?**

Publish a versioned artifact during CI and download that same artifact in each CD stage. Apply environment-specific configuration during deployment.

**Q12. How do you secure Azure DevOps production deployments?**

Use WIF, least-privilege RBAC, protected service connections, environment approvals, branch policies and Key Vault.

**Q13. What happens if a deployment succeeds but the application becomes unavailable?**

Check application logs, health endpoints, network connectivity, dependencies and monitoring metrics. If the issue is caused by the new version, initiate rollback.

**Q14. How do you deploy applications to AKS?**

Build a Docker image, push it to ACR, update the Kubernetes deployment manifest or Helm chart, and deploy using `kubectl` or Helm through Azure DevOps.

**Q15. How do you manage database changes during application deployment?**

Use version-controlled migration scripts and backward-compatible changes. Validate database changes before removing old schema elements.

**Q16. How do you implement automatic rollback?**

Define post-deployment health checks and failure conditions. If validation fails, trigger a rollback procedure using a previous artifact, deployment slot or previous container version.

**Q17. What is the difference between Deployment Job and Agent Job?**

An Agent Job executes steps on an agent. A Deployment Job is specifically designed to deploy to an environment and provides deployment history and deployment strategies.

**Q18. What deployment strategies are supported by Azure DevOps YAML deployment jobs?**

- `runOnce`
- `rolling`
- `canary`

Note: Azure DevOps currently supports the built-in rolling deployment strategy for VM resources. Canary strategy also has specific supported target/resource requirements.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



# **22. Microsoft Official Documentation**

Use these resources as your primary references while preparing your notes.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

**Microsoft Learn – Deployment Resources**

**1.** [Azure App Service Deployment Best Practices](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices?utm_source=chatgpt.com)

Build pipelines, deployment mechanisms and deployment slots.

**2.** [Azure Pipelines Key Concepts](https://learn.microsoft.com/en-us/azure/devops/pipelines/get-started/key-pipelines-concepts?view=azure-devops\&utm_source=chatgpt.com)

Pipelines, agents, stages, jobs and artifacts.

**3.** [Azure DevOps Deployment Jobs](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/deployment-jobs?view=azure-devops\&utm_source=chatgpt.com)

runOnce, rolling and canary strategies.

**4.** [App Service Deployment Slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

Staging, slot swapping and zero-downtime deployment.

**5.** [Azure Pipeline Approvals and Checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops\&utm_source=chatgpt.com)

Production approvals and deployment controls.

**6.** [Azure Well-Architected Safe Deployments](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

Enterprise deployment and progressive rollout principles.

# **23. Final Revision – What You Must Remember**

**10 essential deployment concepts**

1. CI builds and tests; CD delivers and deploys.
2. Artifacts are the outputs of the build.
3. Build once, deploy the same artifact everywhere.
4. Terraform provisions infrastructure; deployment pipelines deliver application code.
5. Blue-Green uses two environments.
6. Canary gradually increases traffic to a new version.
7. Rolling updates instances gradually.
8. Azure DevOps Environments provide deployment tracking and controls.
9. Key Vault and WIF improve deployment security.
10. Monitoring, health checks and rollback complete the deployment lifecycle.

## **Self-assessment**

**Deployment knowledge test**

0/5 answered

**1. Which strategy uses two identical environments?**

Rolling

Blue-Green

Recreate

A/B

**2. What should be reused across DEV, QA and PROD?**

Source branch only

Different builds

Same versioned artifact

Different Dockerfiles

**3. Which service stores application secrets?**

Azure Monitor

Azure Key Vault

Azure Load Balancer

Azure DNS

**4. Which Azure DevOps job is designed for deployment tracking?**

Deployment Job

Agent Pool

Build Task

Variable Group

**5. What is the main purpose of Canary deployment?**

Stop all instances

Replace infrastructure

Gradually expose a new version

Build Docker images

Submit answers

**Recommended next topic:** Azure DevOps CI/CD Pipeline – complete practical implementation using YAML, Terraform, service connections, WIF, environments, approvals, artifacts and production deployment.

This will connect all your Azure infrastructure concepts into one practical end-to-end DevOps project.