# **Azure App Service – Complete DevOps Notes (Basic to Advanced)**



Azure PaaS

DevOps & Cloud Engineering



Azure App Service is one of the most important Azure services for DevOps Engineer interviews because it connects application hosting, networking, deployment automation, scaling, monitoring, security and CI/CD pipelines.

These notes cover the concepts from fundamentals to production-level implementation, including Azure Portal, Azure CLI, Terraform, Azure DevOps and real-world scenarios.

## **1. What is Azure App Service?**

**Azure App Service** is a fully managed Platform as a Service (PaaS) offering from Microsoft Azure that allows developers to build, deploy and host web applications, REST APIs and mobile application backends without managing the underlying infrastructure.

In simple words:

You provide the application code, and Azure manages the underlying hosting infrastructure, operating system maintenance (within the supported platform), runtime hosting and platform availability features.

[Arquiteturas comuns de aplicativos Web - .NET | Microsoft Learn](https://images.openai.com/static-rsc-4/5oQ-PSNwa6_75KNnJMaptTXiC23S71sP4a4y-LLtkhIPL2ROjN1MKk53qd_Y4d4FOlSAhWC2Y73h9Zgda4O3m_3gJopBkVp-e_c8V-rorhOVxtJyrfu7BdmCtxEhkZpm7jbMZm5Yjgpe_8Xa6TQ3AJ_GsPmRXCw6kjZ518XXyWM?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-pt/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures?utm_source=chatgpt.com)

### **Example**

Suppose you have developed a Python application using FastAPI.

Without App Service:

- Create a virtual machine.
- Install Linux.
- Install Python.
- Configure Uvicorn or Gunicorn.
- Configure Nginx.
- Manage OS patching.
- Configure monitoring and scaling.
- Maintain infrastructure availability.

With Azure App Service:

- Create an App Service Plan.
- Create a Web App.
- Configure the Python runtime.
- Deploy your application.
- Configure scaling and monitoring.

Azure manages much of the underlying hosting infrastructure.

**Important:** App Service does not mean you have zero infrastructure responsibility. You still manage application configuration, deployment, security, networking, availability settings and application-level troubleshooting.

## **2. Azure App Service – What can we host?**

Azure App Service supports different application types.

| Application type       | Description                              | Example                     |
| ---------------------- | ---------------------------------------- | --------------------------- |
| Web Apps               | Host websites and web applications       | Python, Java, .NET, Node.js |
| Web APIs               | Host REST APIs                           | FastAPI, ASP.NET Core API   |
| Web App for Containers | Host containerized applications          | Docker images               |
| Mobile Apps            | Backend services for mobile applications | Mobile application APIs     |

Common supported runtimes include:

- .NET
- Java
- Node.js
- Python
- PHP

Runtime availability depends on the operating system and App Service platform support.

### **Real-world use case**

Imagine your organization has developed:

- React frontend
- Python FastAPI backend
- Azure SQL Database

You can deploy:

| Component          | Azure service                        |
| ------------------ | ------------------------------------ |
| React frontend     | Azure Static Web Apps or App Service |
| Python backend     | Azure App Service                    |
| Database           | Azure SQL Database                   |
| Image/file storage | Azure Blob Storage                   |
| Secrets            | Azure Key Vault                      |
| Monitoring         | Application Insights                 |

## **3. Understanding App Service Plan vs Web App**

Very important interview topic

This is one of the most frequently asked Azure App Service questions.

### **3.1 What is an App Service Plan?**

An **App Service Plan** defines the compute resources and hosting capacity on which your Web Apps run.

It determines:

- CPU resources
- Memory resources
- Number of instances
- Pricing tier
- Scaling capabilities
- Operating system of the hosting plan

Think of an App Service Plan as the hosting environment and a Web App as the application running inside it.

### **3.2 What is a Web App?**

A Web App is the actual application hosted on the App Service Plan.

For example:

- `frontend-prod`
- `backend-api-prod`
- `customer-portal`

### **3.3 Architecture**

[Solución de problemas de Azure RBAC | Microsoft Learn](https://images.openai.com/static-rsc-4/GpCAYLN47sLdMaDcHlvGte3btLWhn7ti0Q4I6fHuCBdB2JxgkBW5NPF4FksyyJpbSEZmNimTga8lXcxP7CWDk0vyu40yr1vGWL7xWfh23Mrnb3v7Qu-FIrSTu89Bsn4_ZIA-fDnZNLN6FgVBf8OEE-Ognaxq9bYhq3eWzRc7pFU?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/es-es/azure/role-based-access-control/troubleshooting?utm_source=chatgpt.com)

One App Service Plan can host multiple Web Apps.

Example:

**App Service Plan – ASP-Production**

Linux · Premium v3 · 3 instances

**Web App 1**

Frontend

**Web App 2**

Backend API

**Web App 3**

Admin Portal

All three applications share the compute resources of the same App Service Plan.

### **3.4 Important differences**

| App Service Plan          | Web App                                   |
| ------------------------- | ----------------------------------------- |
| Provides hosting compute  | Hosts application code                    |
| Defines pricing tier      | Has application configuration             |
| Defines OS for the plan   | Uses the plan's OS                        |
| Controls instance scaling | Runs on plan instances                    |
| Can host multiple apps    | Belongs to one App Service Plan at a time |

**Interview question: Can multiple Web Apps share one App Service Plan?**

Yes. Multiple Web Apps can share the same App Service Plan and its compute resources.

However, heavy workloads on one application can affect the performance of other applications sharing the same plan.

## **4. App Service Hosting Plans – Pricing Tiers**

Azure App Service provides different pricing tiers.

| Tier             | Main purpose                      | Typical use                     |
| ---------------- | --------------------------------- | ------------------------------- |
| Free (F1)        | Basic experimentation             | Learning                        |
| Shared (D1)      | Shared infrastructure             | Basic testing                   |
| Basic (B1–B3)    | Dedicated compute                 | Small production workloads      |
| Standard (S1–S3) | Production hosting                | Business applications           |
| Premium v3       | Higher-performance production     | Enterprise workloads            |
| Isolated v2      | Dedicated App Service Environment | Advanced isolation requirements |

The available features, quotas and scaling limits depend on the tier and region.

### **Why does the pricing tier matter?**

Because it determines the capabilities available to your application.

For example:

- Free and Shared are intended for development and testing.
- Basic supports dedicated compute and manual scaling.
- Standard provides features such as deployment slots and autoscaling.
- Premium provides more advanced performance and scaling capabilities.
- Isolated provides dedicated hosting in an App Service Environment.

**Important:** Always verify current regional availability, quotas and feature support before selecting a production tier.

## **5. App Service – Windows vs Linux**

Azure App Service supports both Windows and Linux hosting.

| Windows App Service                                | Linux App Service                                       |
| -------------------------------------------------- | ------------------------------------------------------- |
| Windows-based hosting environment                  | Linux-based hosting environment                         |
| Supports .NET, Java, Node.js and PHP, among others | Supports .NET, Java, Node.js, Python, PHP, among others |
| Windows-specific runtime requirements              | Linux-specific runtime requirements                     |
| Supports Windows-compatible application stacks     | Supports Linux-compatible application stacks            |

### **Example**

If you are deploying:

- ASP.NET Framework application: Windows hosting may be required.
- Python FastAPI application: Linux hosting is a common choice.
- Node.js application: Either supported hosting environment may work depending on requirements.

**Important:** You cannot change the operating system of an existing App Service Plan in place. Plan OS is selected when the plan is created.

## **6. App Service Architecture and Request Flow**

Understand how an HTTP request reaches an application hosted on App Service.

[A Heavy Lift: Bringing Kestrel + YARP to Azure App Services - Azure App Service](https://images.openai.com/static-rsc-4/8tYOQ7z3wkl3a7oq2kn80mxIkrtns36_WZNu2d6P6oUVOasnvATw10BrhZ6nQPk3zTliOgnLRzG3LwhyHzo-XVjQ7G53GvA6_NHsLcR2b2mcy2PqXgVZ3Txz2HR-_SPZ-lmanIhjBDlHxPqeXHGprcSEMVTBWSW1hLNqNksPFxU?purpose=inline)

[azure.github.io](https://azure.github.io/AppService/2022/08/16/A-Heavy-Lift.html?utm_source=chatgpt.com)

### **Request flow**

1. User enters the application URL.
2. DNS resolves the domain to the App Service endpoint.
3. The request reaches the Azure App Service front end.
4. The platform routes the request to an appropriate worker instance.
5. The application processes the request.
6. The application returns the response to the user.

### **Important terminology**

| Component             | Responsibility                              |
| --------------------- | ------------------------------------------- |
| DNS                   | Resolves application domain                 |
| App Service Front End | Receives and routes incoming requests       |
| Worker Instance       | Runs application workloads                  |
| App Service Plan      | Provides compute capacity                   |
| Web App               | Contains application configuration and code |
| Application Insights  | Collects application telemetry              |

**Interview point:** App Service is a managed PaaS service. You don't normally manage the underlying worker VMs, their operating system patching or load-balancing infrastructure.

## **7. App Service Scaling – Scale Up vs Scale Out**

Very important interview topic

Azure App Service provides two major scaling approaches.

### **7.1 Scale Up (Vertical Scaling)**

Scale Up means increasing the compute capacity of the App Service Plan.

For example:

- B1 → B2
- B2 → S1
- S1 → P1v3

You increase the available compute resources by moving to a higher pricing tier or instance size.

[Deploying Frontends on Azure - Site24x7 Learn](https://images.openai.com/static-rsc-4/caV-7_1FQEO4QRtOPV8tZCwetCPNj4MGu61k4CzNE2ApMUZ8rKraW0rM0Yl01DEIaeEayzjmhrb7iGyTh7tbJjgR1R259PfDazCGmeiLPKJyOl9i7Y4JwA01en-wFJGwpwXrodoicS9Da22eFADB1n5lrbqzJpBGzEY3RVPSJ0I?purpose=inline)

[site24x7.com](https://www.site24x7.com/learn/deploy-frontends-on-azure.html?utm_source=chatgpt.com)

**When to use:**

- Application requires more CPU.
- Application requires more memory.
- Current instance size is insufficient.
- You need features available in a higher pricing tier.

### **7.2 Scale Out (Horizontal Scaling)**

Scale Out means increasing the number of instances running your application.

Example:

**Before scaling**

**1 instance**

**After scaling**

VM 1

VM 2

VM 3

VM 4

For example:

- Before: 1 instance.
- After: 4 instances.

Azure distributes application requests across available instances through its managed platform infrastructure.

**When to use:**

- High user traffic.
- Increased concurrent requests.
- Need for more application processing capacity.
- Improved availability through multiple instances.

### **7.3 Difference between Scale Up and Scale Out**

| Scale Up                                   | Scale Out                 |
| ------------------------------------------ | ------------------------- |
| Vertical scaling                           | Horizontal scaling        |
| Increases instance size                    | Increases instance count  |
| More CPU and memory per instance           | More instances            |
| Changes pricing tier or size               | Changes instance count    |
| Useful for resource-intensive applications | Useful for traffic growth |

### **7.4 Manual Scaling vs Autoscaling**

**Manual scaling:** You manually change the number of instances.

**Autoscaling:** Azure automatically changes instance count based on configured conditions.

Example:

| Condition                | Action           |
| ------------------------ | ---------------- |
| CPU above 70%            | Scale out        |
| CPU below 30%            | Scale in         |
| High HTTP request volume | Add instances    |
| Traffic decreases        | Reduce instances |

These are illustrative rules, not universal production thresholds.

Autoscale capabilities depend on the App Service tier and configuration.

**Important:** Scaling an App Service Plan normally affects all applications sharing that plan. Per-app scaling is a separate capability with its own constraints.

## **8. Deployment Slots**

Essential for production deployments

### **8.1 What is a Deployment Slot?**

A deployment slot is a separate live application environment within an App Service.

It has its own hostname and can run a different version of your application.

The most common example is:

- Production slot
- Staging slot

### **8.2 Why do we need deployment slots?**

Imagine you have a production application receiving thousands of requests.

You want to deploy a new version without directly replacing the production application.

Without deployment slots:

- Deploy the new version to production.
- Application may restart.
- Users might experience downtime or temporary errors.
- Rollback may require another deployment.

With deployment slots:

- Deploy the new version to staging.
- Test the staging application.
- Validate functionality.
- Swap staging with production.
- Roll back by swapping again if necessary.

[WordPress on App Service stage deployments](https://images.openai.com/static-rsc-4/cUMMsVkiBA8a3mRCKGrcNUiCrOrSbTqj-1dLTDNW7bWPwwEoejLAqOCO4wLHi1i7HSSyGb1FxhnxoFZAg-aF8waEyJmG4STKRBMgHk93os7-cup7bjonUsDv6jW-1uIDySRagj9X0ltb5kPuCOQAHHTNRVrrjoP5SxOLzpe9-3o?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/appsonazureblog/how-to-setup-stagingdeployment-slots---wordpress-on-azure-app-service/3973504?utm_source=chatgpt.com)

### **8.3 Deployment Slot workflow**

1. **Production slot**

   Live application

   Version 1.0 serves users.
2. **Deploy to staging**

   Testing

   Version 2.0 is deployed separately.
3. **Validate staging**

   Run smoke tests, health checks and application validation.
4. **Swap slots**

   Promote the tested version to production.
5. **Monitor production**

   Check errors, response time and application health.

### **8.4 Slot swapping**

When you swap staging and production:

- App content and applicable slot-specific configuration are exchanged.
- The platform performs swap preparation and warm-up.
- The production hostname remains associated with the production slot.
- The tested application version becomes live in production.

### **8.5 Slot-specific settings**

Some configuration settings should remain associated with a particular slot.

Examples:

- Database connection strings.
- Environment-specific API URLs.
- External service endpoints.
- Environment-specific credentials.

These can be marked as deployment slot settings (also called sticky settings).

**Example:**

| Setting      | Production     | Staging    |
| ------------ | -------------- | ---------- |
| Database     | Production DB  | Staging DB |
| Environment  | Production     | Staging    |
| API endpoint | Production API | Test API   |

**Interview question: Why use deployment slots instead of deploying directly to production?**

Deployment slots support safer releases, pre-production testing, warm-up and fast rollback through slot swaps.

**Important:** Deployment slots are not automatically disaster recovery. They normally reside in the same App Service Plan and region.

## **9. App Service Networking**

This is particularly important because you have already studied VNet, NSG, ASG, UDR, Azure Firewall and Hub-and-Spoke architecture.

App Service has different networking capabilities for controlling inbound and outbound connectivity.

### **9.1 Inbound networking**

Inbound networking determines how users or other systems access your application.

Common options:

1. Public access through the App Service endpoint.
2. Access restrictions using IP addresses or service tags.
3. Private Endpoint for private inbound access.
4. App Service Environment for dedicated network isolation.

### **9.2 Outbound networking**

Outbound networking determines how the application accesses external resources.

Examples:

- Azure SQL Database.
- Azure Storage.
- Private endpoints.
- Virtual machines.
- On-premises systems.

VNet Integration is commonly used to enable outbound access to resources in a virtual network.

### **9.3 VNet Integration**

Outbound connectivity

VNet Integration allows an App Service application to access resources inside a Virtual Network.

Example:

Your App Service needs to connect to:

- Azure SQL Database through a private endpoint.
- Azure Key Vault through a private endpoint.
- Internal API hosted on a VM.
- On-premises resources through VPN or ExpressRoute.

[Scenarios and samples for Mounting Azure Storage as a local share in a container app in App Service](https://images.openai.com/static-rsc-4/Pq-C4dpYo37VZ6cRdpBHYZsLcN48S1JwDa03EvFCo8Iy7t2WVsgKAbaWAO6Pprl8nHTnjraebVb_zm2zoo-IFE4osKfF-9Kw5vES87ObcoEJ9r8v6VynkY-FnO7mtRZu7nFxnhJlbfogAf5tSegPJA8QEvkmX7Y4Ez0iK6ixI90?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/appsonazureblog/scenarios-and-samples-for-mounting-azure-storage-as-a-local-share-in-a-container/2898095?utm_source=chatgpt.com)

**Important:** VNet Integration provides outbound connectivity. It does not make your Web App privately accessible from the VNet.

### **9.4 Private Endpoint**

Inbound private connectivity

Private Endpoint allows clients inside a private network to access your App Service through a private IP address in a VNet.

Example:

- Your App Service has a private endpoint.
- The endpoint receives a private IP.
- Internal users access the application using private DNS resolution.
- Public access can be disabled or restricted.

[Tutoriel : Créer une application web multiniveau sécurisée - Azure App Service | Microsoft Learn](https://images.openai.com/static-rsc-4/s29s5EyxdJJxj0mCIwZ9TawHN8TmMO9Q73EauTGX1kU-HNvXgqyXYU9se8J9CELjHQoK0OxDebsFglhkuZISsREySxGQ5UT7oZZ4THGr3Fdn92uE0pMBxi_92Fcr2fLRD39mEGkdn7haA9nCKOloKtk0JyrlFf938lHQ5-5c0IE?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/fr-fr/azure/app-service/tutorial-secure-ntier-app?utm_source=chatgpt.com)

### **9.5 VNet Integration vs Private Endpoint**

Frequently asked interview question

| VNet Integration                       | Private Endpoint                                  |
| -------------------------------------- | ------------------------------------------------- |
| Outbound connectivity                  | Inbound private connectivity                      |
| App Service to VNet resources          | VNet clients to App Service                       |
| Uses integration subnet                | Uses private endpoint subnet                      |
| App Service accesses private resources | Private clients access App Service                |
| Requires supported App Service tier    | Requires supported private endpoint configuration |

**Remember:**

- VNet Integration = App Service goes into the VNet.
- Private Endpoint = VNet connects privately to App Service.

### **9.6 App Service Environment (ASE)**

App Service Environment is an advanced hosting option that provides dedicated and isolated App Service infrastructure within a customer's Azure Virtual Network.

Use cases:

- Strict network isolation.
- Enterprise applications.
- High-scale workloads requiring isolated hosting.
- Applications requiring dedicated infrastructure.

ASE uses the Isolated pricing family.

Do not confuse ASE with ordinary regional VNet Integration.

## **10. App Service Configuration and Application Settings**

Application settings allow you to configure your application without hardcoding values into your source code.

Examples:

```plaintext
APP_ENV=Production
DATABASE_HOST=sql-prod.database.windows.net
LOG_LEVEL=INFO
API_VERSION=v1
```

In App Service, application settings are exposed to the application as environment variables.

### **Connection strings**

You can configure connection strings separately.

Example:

```plaintext
DefaultConnection=Server=...;Database=...
```

### **Why is this important for DevOps?**

Your code should be the same across environments, while the configuration changes.

| Environment | Database   |
| ----------- | ---------- |
| Development | dev-db     |
| QA          | qa-db      |
| Staging     | staging-db |
| Production  | prod-db    |

Avoid committing passwords, access keys or connection secrets to Git repositories.

Use:

- Azure Key Vault.
- Managed Identity.
- Key Vault references in App Service settings.

## **11. Managed Identity and Key Vault Integration**

Production security

Managed Identity allows Azure resources to authenticate to other Azure services without storing credentials in application code.

Example:

Your Python application running in App Service needs to retrieve a secret from Azure Key Vault.

Without Managed Identity:

- Store a service principal secret.
- Configure credentials in application settings.
- Rotate credentials periodically.

With Managed Identity:

1. Enable System-Assigned Managed Identity on App Service.
2. Assign the required Key Vault permissions.
3. Configure the application to authenticate using Azure Identity.
4. Retrieve secrets without storing credentials in code.

[Conexión segura a recursos de Azure - Azure App Service | Microsoft Learn](https://images.openai.com/static-rsc-4/GidPkcdl7JIez0pgwrf6OJEPLfVBR8PDpVsLw8ilzsFr3Otmc5yjO1Nn4e2n5toLJhH5CKw_1YByAV2CYy7bE1haNSxB89vLNYbZ1e43XwadOy3DP66yolVeXhzXmFgoYg9syqU5Ht8eKOkT24OCQOKf4Rb2C1yFgiUuO2Ms1oI?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/es-es/azure/app-service/tutorial-connect-overview?utm_source=chatgpt.com)

### **Two types of Managed Identity**

| System-assigned                                         | User-assigned                                     |
| ------------------------------------------------------- | ------------------------------------------------- |
| Created with Azure resource                             | Created as separate Azure resource                |
| Lifecycle tied to resource                              | Independent lifecycle                             |
| Deleted when resource identity is removed with resource | Can be shared across multiple supported resources |
| Usually one per resource                                | Can attach multiple identities where supported    |

**Interview question: What is the benefit of Managed Identity?**

It eliminates the need to store and manage application credentials for supported Azure service authentication.

## **12. CI/CD Deployment to Azure App Service**

Core DevOps practical skill

Azure App Service supports deployment through multiple CI/CD tools.

Common deployment methods:

- Azure DevOps Pipelines.
- GitHub Actions.
- Azure CLI.
- ZIP deployment.
- Container image deployment.
- Visual Studio and other development tools.

### **12.1 Real-world DevOps architecture**

Consider a project with three separate repositories:

- Frontend repository.
- Backend repository.
- Database repository.

Your backend application is developed using Python FastAPI.

A typical deployment architecture:

[Chapter 13: Continuous Integration and Deployment in Azure DevOps | Azure Architecture Explained](https://images.openai.com/static-rsc-4/Lk8ksUjUlFSx3ysKSPw9Dgu8ALmtFZ_zYzkER0hiiVS2OmzYeEbvCEY2o1YK-K3avfLDFxFZuQVOf0USzhbnu4R7J4LzHcF0m0lQubq7F_WMM2oC6f8sZdACPY_A0HIGZ02vZ8SDOKV9jQY1rDrGOyhTJBGD1nImgmAdlRr3oQM?purpose=inline)

[subscription.packtpub.com](https://subscription.packtpub.com/book/cloud-and-networking/9781837634811/16/ch16lvl1sec86/ci-cd-baseline-architecture-using-azure-pipelines?utm_source=chatgpt.com)

### **End-to-end deployment flow**

1. **Developer commits code**

   Push changes to Azure Repos or GitHub.
2. **CI pipeline triggers**

   Install dependencies, lint, test and scan code.
3. **Build application**

   Create a deployable package or container image.
4. **Publish artifact**

   Store the build artifact for deployment.
5. **CD pipeline triggers**

   Deploy the artifact to the staging slot.
6. **Validation**

   Run smoke tests and application health checks.
7. **Production release**

   Approve and swap staging with production.

### **12.2 Azure DevOps pipeline example**

A simplified YAML pipeline for a Python application:

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: '3.12'

  - script: |
      python -m pip install --upgrade pip
      pip install -r requirements.txt
      pytest
    displayName: Install dependencies and test

  - task: ArchiveFiles@2
    inputs:
      rootFolderOrFile: '$(Build.SourcesDirectory)'
      includeRootFolder: false
      archiveType: zip
      archiveFile: '$(Build.ArtifactStagingDirectory)/app.zip'
      replaceExistingArchive: true

  - publish: '$(Build.ArtifactStagingDirectory)/app.zip'
    artifact: drop
```

This is the CI stage. It installs dependencies, runs tests, packages the application and publishes the artifact.

### **12.3 Deploy to App Service**

You can use the Azure App Service deployment task:

```yaml
- task: AzureWebApp@1
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    appType: 'webAppLinux'
    appName: 'my-production-api'
    package: '$(Pipeline.Workspace)/drop/app.zip'
```

For a staging deployment, configure the task to target the appropriate deployment slot.

**Important:** The application startup command, runtime configuration and package structure must match the chosen App Service runtime.

### **12.4 Production deployment strategy**

Recommended approach:

| Stage      | Action                     |
| ---------- | -------------------------- |
| CI         | Build and test             |
| CD         | Deploy to staging          |
| QA         | Functional and smoke tests |
| Approval   | Manual production approval |
| Release    | Swap staging to production |
| Monitoring | Validate logs and health   |

For production deployments, prefer immutable build artifacts: promote the same tested artifact rather than rebuilding different code for each environment.

Microsoft reference: [App Service deployment best practices](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices?utm_source=chatgpt.com).

## **13. Web App for Containers**

Azure App Service can also host applications packaged as Docker containers.

This is useful when you need more control over the application runtime and dependencies.

### **13.1 Traditional App Service vs Container App Service**

| Code-based App Service                 | Container-based App Service                  |
| -------------------------------------- | -------------------------------------------- |
| Deploy application code                | Deploy container image                       |
| Azure provides supported runtime       | You package your runtime and dependencies    |
| Platform manages runtime environment   | You manage the container image               |
| Suitable for standard web applications | Suitable for custom application environments |

### **13.2 Container deployment architecture**

[Bereitstellen eines Python Web App-Containers in Azure App Service - Python on Azure | Microsoft Learn](https://images.openai.com/static-rsc-4/HXfYtwJoSAq79foOrQQTg9wIoCYdX9A7pJ7MfJffY6xctrJrHg51mhUbOdQlKLfzVXf9zzkdtFPwtHgPxZ2in1Vp4QqzZugTCfmqFwq21k9Or8-N0D0_20M57a1tP2WeHBAxKX5tAaIWP2cwZt1gtF9nsojvpa3TF9ZfCdGeGlQ?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/de-de/azure/developer/python/tutorial-containerize-deploy-python-web-app-azure-04?utm_source=chatgpt.com)

### **Container deployment flow**

1. Developer writes application code.
2. Dockerfile defines the application environment.
3. Docker builds an image.
4. Image is pushed to Azure Container Registry (ACR).
5. App Service pulls the container image.
6. App Service starts the container.
7. Users access the application through the App Service URL.

### **13.3 Example Dockerfile**

For your FastAPI learning:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### **13.4 Example workflow**

```bash
# Build image
docker build -t myfastapi:v1 .

# Login to Azure Container Registry
az acr login --name myregistry

# Tag image
docker tag myfastapi:v1 myregistry.azurecr.io/myfastapi:v1

# Push image
docker push myregistry.azurecr.io/myfastapi:v1
```

Then configure your App Service to use:

```plaintext
myregistry.azurecr.io/myfastapi:v1
```

Use Managed Identity and appropriate ACR permissions for secure image pulls rather than embedding registry passwords.

**Interview question: What is the advantage of using a container in App Service?**

It provides a consistent application environment with control over runtime dependencies, libraries and startup behavior while Azure manages the hosting platform.

## **14. Custom Domain and SSL/TLS**

By default, Azure provides a hostname:

```plaintext
https://myapp.azurewebsites.net
```

In production, organizations generally use their own domain.

Example:

```plaintext
https://api.company.com
```

### **14.1 Custom domain configuration**

Typical process:

1. Register a domain.
2. Configure DNS records with the domain provider.
3. Verify domain ownership.
4. Add the custom domain to App Service.
5. Bind an appropriate TLS certificate.
6. Enable HTTPS Only.

### **14.2 SSL/TLS certificate options**

App Service supports:

- App Service managed certificates.
- App Service Certificates.
- Certificates imported from Azure Key Vault.
- Certificates from third-party certificate authorities.

### **14.3 HTTPS Only**

Enable HTTPS Only to redirect HTTP requests to HTTPS.

Use TLS 1.2 or higher as your minimum TLS configuration where compatible with your application requirements.

**Important:** Secure both the application endpoint and deployment/SCM endpoint appropriately.

## **15. Monitoring and Logging**

Production troubleshooting

Monitoring helps you understand application health, performance and failures.

Azure provides several monitoring capabilities.

| Service              | Purpose                              |
| -------------------- | ------------------------------------ |
| Application Insights | Application performance monitoring   |
| Azure Monitor        | Metrics, alerts and monitoring       |
| Log Analytics        | Centralized log analysis             |
| App Service logs     | Application and web server logs      |
| Health Check         | Monitors application instance health |

### **15.1 Application Insights**

Application Insights helps monitor:

- Request response time.
- Failed requests.
- Exceptions.
- Dependency calls.
- Application availability.
- Performance issues.

Example:

Suppose your FastAPI application becomes slow.

Application Insights can help you identify:

- Which API endpoint is slow.
- Whether database calls are taking longer.
- Whether exceptions are occurring.
- Whether failures are application-related or dependency-related.

### **15.2 App Service diagnostic logs**

You can enable different logging options:

- Application logging.
- Web server logging.
- Detailed error messages.
- Failed request tracing.
- Container logging, where applicable.

Logs can be sent to supported destinations such as Azure Storage and Log Analytics, depending on the diagnostic configuration.

### **15.3 Health Check**

Health Check helps App Service identify unhealthy instances.

For example, create an endpoint:

```plaintext
https://myapp.azurewebsites.net/health
```

Your application returns:

```json
{
  "status": "healthy"
}
```

Configure `/health` as the Health Check path.

App Service periodically checks the configured endpoint and can remove unhealthy instances from serving requests.

A healthy endpoint should validate critical dependencies where appropriate, rather than simply returning a successful response when the application cannot perform its core function.

Microsoft reference: [App Service Health Check](https://learn.microsoft.com/azure/app-service/monitor-instances-health-check?utm_source=chatgpt.com).

## **16. App Service Backup and Restore**

App Service supports backup and restore capabilities on supported pricing tiers.

### **What can be backed up?**

Depending on configuration, supported backups can include:

- Application content.
- Configuration.
- Supported linked database content.

### **Backup types**

| Type             | Description                                 |
| ---------------- | ------------------------------------------- |
| Scheduled backup | Runs automatically on a configured schedule |
| On-demand backup | Manually initiated backup                   |

Backups can be restored to an existing application or to a new application or slot, subject to supported scenarios.

**Important:** App Service backup is not a complete disaster recovery strategy for every application dependency. You must separately plan recovery for databases, storage, networking, DNS and other services.

Microsoft reference: [Back up and restore an App Service application](https://learn.microsoft.com/en-us/azure/app-service/manage-backup?utm_source=chatgpt.com).

## **17. Terraform – Azure App Service Implementation**

This is one of the most important practical sections for your Terraform and Azure DevOps preparation.

We will create:

1. Resource Group.
2. App Service Plan.
3. Linux Web App.
4. Application Settings.
5. Staging Deployment Slot.
6. Managed Identity.

### **17.1 Create App Service Plan**

```hcl
resource "azurerm_service_plan" "app_plan" {
  name                = "asp-prod-linux"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location

  os_type  = "Linux"
  sku_name = "P1v3"

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

### **17.2 Create Linux Web App**

```hcl
resource "azurerm_linux_web_app" "api" {
  name                = "my-production-api"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location

  service_plan_id = azurerm_service_plan.app_plan.id

  https_only = true

  site_config {
    always_on = true

    application_stack {
      python_version = "3.12"
    }
  }

  app_settings = {
    APP_ENV   = "Production"
    LOG_LEVEL = "INFO"
  }

  identity {
    type = "SystemAssigned"
  }

  tags = {
    Environment = "Production"
  }
}
```

### **17.3 Create a Deployment Slot**

```hcl
resource "azurerm_linux_web_app_slot" "staging" {
  name           = "staging"
  app_service_id = azurerm_linux_web_app.api.id

  https_only = true

  site_config {
    always_on = true

    application_stack {
      python_version = "3.12"
    }
  }

  app_settings = {
    APP_ENV = "Staging"
  }
}
```

### **17.4 Configure scaling**

For a dedicated App Service Plan, you can configure a fixed instance count:

```hcl
resource "azurerm_service_plan" "app_plan" {
  name                = "asp-prod-linux"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location

  os_type  = "Linux"
  sku_name = "P1v3"

  worker_count = 2
}
```

This example illustrates two plan workers. In a real project, don't define the same resource twice; combine the configuration into your existing App Service Plan resource.

### **17.5 Terraform execution**

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

### **17.6 Important Terraform resources to remember**

| Terraform resource                                     | Purpose                                                              |
| ------------------------------------------------------ | -------------------------------------------------------------------- |
| `azurerm_service_plan`                                 | Creates App Service Plan                                             |
| `azurerm_linux_web_app`                                | Creates Linux Web App                                                |
| `azurerm_windows_web_app`                              | Creates Windows Web App                                              |
| `azurerm_linux_web_app_slot`                           | Creates Linux deployment slot                                        |
| `azurerm_windows_web_app_slot`                         | Creates Windows deployment slot                                      |
| `azurerm_app_service_virtual_network_swift_connection` | Configures VNet Integration for supported App Service configurations |
| `azurerm_private_endpoint`                             | Creates private endpoint                                             |
| `azurerm_monitor_diagnostic_setting`                   | Configures diagnostic settings                                       |

Official Terraform documentation:

- [Service Plan](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/service_plan?utm_source=chatgpt.com)
- [Linux Web App](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_web_app?utm_source=chatgpt.com)
- [Linux Web App Slot](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_web_app_slot?utm_source=chatgpt.com)

**DevOps recommendation:** Create reusable modules for App Service Plan, Web App and networking. Keep environment-specific variables in separate `.tfvars` files.

## **18. Azure CLI – Important Commands**

These commands are useful for real-world operations and troubleshooting.

### **Create App Service Plan**

```bash
az appservice plan create \
  --name asp-prod \
  --resource-group rg-production \
  --location centralindia \
  --sku P1v3 \
  --is-linux
```

### **Create Linux Web App**

```bash
az webapp create \
  --resource-group rg-production \
  --plan asp-prod \
  --name my-production-api \
  --runtime "PYTHON:3.12"
```

### **List Web Apps**

```bash
az webapp list \
  --resource-group rg-production \
  --output table
```

### **Show Web App details**

```bash
az webapp show \
  --resource-group rg-production \
  --name my-production-api
```

### **Create deployment slot**

```bash
az webapp deployment slot create \
  --resource-group rg-production \
  --name my-production-api \
  --slot staging
```

### **Swap staging with production**

```bash
az webapp deployment slot swap \
  --resource-group rg-production \
  --name my-production-api \
  --slot staging \
  --target-slot production
```

### **Restart Web App**

```bash
az webapp restart \
  --resource-group rg-production \
  --name my-production-api
```

### **Configure application setting**

```bash
az webapp config appsettings set \
  --resource-group rg-production \
  --name my-production-api \
  --settings APP_ENV=Production
```

### **Stream logs**

```bash
az webapp log tail \
  --resource-group rg-production \
  --name my-production-api
```

## **19. App Service vs Other Azure Compute Services**

This is important when an interviewer asks why you selected App Service instead of a VM, AKS or Azure Container Apps.

| Feature                | App Service       | Azure VM            | AKS                                                                   | Container Apps                        |
| ---------------------- | ----------------- | ------------------- | --------------------------------------------------------------------- | ------------------------------------- |
| Service type           | PaaS              | IaaS                | Managed Kubernetes                                                    | Managed container platform            |
| OS management          | Azure managed     | Customer managed    | Node infrastructure managed by Azure, workload responsibility remains | Azure managed                         |
| Application deployment | Code or container | Manual/automated    | Container                                                             | Container                             |
| Kubernetes required    | No                | No                  | Yes                                                                   | No                                    |
| Infrastructure control | Limited           | High                | High at orchestration level                                           | Limited                               |
| Best suited for        | Web apps and APIs | Custom OS workloads | Complex container orchestration                                       | Microservices and container workloads |

### **When should you use which service?**

**App Service:**

- Traditional web applications.
- REST APIs.
- FastAPI or Node.js backends.
- Applications requiring managed hosting.

**Azure VM:**

- Custom operating system configuration.
- Legacy applications.
- Applications requiring OS-level access.

**AKS:**

- Large microservices environments.
- Kubernetes-based orchestration.
- Advanced container networking and scheduling.

**Azure Container Apps:**

- Microservices.
- Event-driven applications.
- Containerized applications without managing Kubernetes clusters directly.

## **20. Real-World Production Scenarios**

### **Scenario 1: App Service is running slowly**

**Possible causes:**

- CPU utilization is high.
- Memory consumption is high.
- Database queries are slow.
- Too many concurrent requests.
- Insufficient App Service Plan capacity.

**Troubleshooting:**

1. Check CPU and memory metrics.
2. Inspect Application Insights.
3. Review failed requests.
4. Check database performance.
5. Evaluate Scale Up or Scale Out.

### **Scenario 2: Application returns HTTP 500**

Possible causes:

- Application exception.
- Incorrect environment variables.
- Database connection failure.
- Missing dependencies.
- Incorrect startup command.
- Container startup failure.

Troubleshooting:

```bash
az webapp log tail \
  --resource-group rg-production \
  --name my-production-api
```

Review application logs and startup errors.

### **Scenario 3: App Service cannot connect to Azure SQL**

Possible causes:

- Incorrect database connection string.
- Firewall configuration.
- Missing private DNS configuration.
- VNet Integration not configured.
- Private Endpoint configuration problem.
- Missing database permissions.

Troubleshooting:

1. Verify DNS resolution.
2. Check VNet Integration.
3. Verify private endpoint connectivity.
4. Check NSG and UDR.
5. Check SQL authentication and authorization.

### **Scenario 4: New deployment breaks production**

Recommended approach:

1. Keep the previous version in the production slot.
2. Deploy the new version to staging.
3. Run smoke tests.
4. Swap staging and production.
5. Monitor Application Insights.
6. If issues occur, swap back to restore the previous version.

### **Scenario 5: App Service needs secure access to Key Vault**

Solution:

1. Enable Managed Identity.
2. Grant appropriate Key Vault permissions.
3. Configure Key Vault references or application-level secret retrieval.
4. Avoid storing secrets in source code.
5. Validate access and audit logs.

## **21. Production Best Practices**

| Area           | Recommended practice                                  |
| -------------- | ----------------------------------------------------- |
| Hosting        | Select appropriate App Service Plan                   |
| Scaling        | Configure autoscaling based on workload               |
| Availability   | Use multiple instances for production                 |
| Deployment     | Use staging slots and controlled swaps                |
| Security       | Enable HTTPS Only and modern TLS                      |
| Authentication | Use Managed Identity                                  |
| Secrets        | Use Azure Key Vault                                   |
| Networking     | Use VNet Integration and Private Endpoint as required |
| Monitoring     | Configure Application Insights                        |
| Health         | Configure Health Check                                |
| Backup         | Configure appropriate backup and recovery             |
| CI/CD          | Automate deployments through Azure DevOps             |
| Infrastructure | Provision using Terraform                             |
| Governance     | Apply tags, RBAC and Azure Policy                     |

## **22. Important Interview Questions – Basic to Advanced**

### **Basic**

**Q1. What is Azure App Service?**

Azure App Service is a managed PaaS offering used to host web applications, REST APIs and mobile application backends without managing the underlying hosting infrastructure.

**Q2. What is an App Service Plan?**

It defines the compute resources, operating system, region, pricing tier and instance capacity used by Web Apps.

**Q3. Can multiple Web Apps use one App Service Plan?**

Yes. Multiple applications can share the same plan and its compute resources.

**Q4. What happens if one application consumes high CPU in a shared App Service Plan?**

It can affect the performance of other applications sharing the same compute resources.

**Q5. What is the difference between Windows and Linux App Service?**

They use different operating system hosting environments and have different runtime and platform compatibility requirements.

### **Intermediate**

**Q6. What is the difference between Scale Up and Scale Out?**

Scale Up increases compute capacity per instance, while Scale Out increases the number of application instances.

**Q7. What are deployment slots?**

Deployment slots are separate live environments used to test and validate application releases before promoting them to production.

**Q8. What is the difference between VNet Integration and Private Endpoint?**

VNet Integration provides outbound connectivity from App Service to VNet resources. Private Endpoint provides private inbound access to App Service.

**Q9. What is Always On?**

Always On helps keep an application loaded and prevents it from being unloaded due to inactivity. It is available on supported dedicated tiers.

**Q10. What is Application Insights?**

It is an application performance monitoring service that collects requests, dependencies, exceptions and other telemetry.

### **Advanced**

**Q11. How do you achieve zero-downtime deployments?**

Use staging deployment slots, warm up the application, perform validation and swap the staging slot into production. The application and dependencies must also be designed to handle transient interruptions.

**Q12. Can an App Service access a private Azure SQL Database?**

Yes. Configure VNet Integration for outbound connectivity, the SQL Private Endpoint and appropriate private DNS resolution and access controls.

**Q13. How do you secure secrets in App Service?**

Use Managed Identity with Azure Key Vault instead of hardcoding secrets or storing credentials in source code.

**Q14. How do you troubleshoot an application returning HTTP 503?**

Check application availability, instance health, CPU/memory utilization, startup errors, application logs, dependency failures and platform health.

**Q15. What is App Service Environment?**

ASE is a dedicated and isolated App Service hosting environment deployed into a customer's virtual network.

**Q16. Can App Service host Docker containers?**

Yes. It supports custom container images from supported container registries, including Azure Container Registry.

**Q17. How does App Service autoscaling work?**

Autoscale adjusts the number of instances based on configured metrics and schedules, subject to plan capabilities and configured limits.

**Q18. What is the difference between App Service and AKS?**

App Service provides managed web application hosting, whereas AKS provides Kubernetes orchestration for containerized workloads.

**Q19. What is the purpose of a staging slot?**

It provides a production-like environment where a new application version can be validated before promotion.

**Q20. Does a deployment slot provide disaster recovery?**

No. It is primarily a deployment and release management feature. Cross-region disaster recovery requires a separate architecture.

## **23. Quick Revision Cheat Sheet**

## **Azure App Service – Revision**

| Concept                 | Remember                      |
| ----------------------- | ----------------------------- |
| Service model           | PaaS                          |
| Hosting unit            | App Service Plan              |
| Application             | Web App                       |
| Vertical scaling        | Scale Up                      |
| Horizontal scaling      | Scale Out                     |
| Production deployment   | Deployment Slots              |
| Outbound private access | VNet Integration              |
| Inbound private access  | Private Endpoint              |
| Dedicated isolation     | ASE                           |
| Secret management       | Key Vault                     |
| Authentication          | Managed Identity              |
| Monitoring              | Application Insights          |
| Health monitoring       | Health Check                  |
| Infrastructure as Code  | Terraform                     |
| CI/CD                   | Azure DevOps / GitHub Actions |
| Container hosting       | Web App for Containers        |

## **24. Microsoft Official Documentation**

Use Microsoft Learn as the primary source for your notes.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

**Microsoft Learn – Azure App Service**

- [App Service Overview](https://learn.microsoft.com/en-us/azure/app-service/app-service-web-overview?utm_source=chatgpt.com)
- [App Service Plans](https://learn.microsoft.com/en-us/Azure/app-service/overview-hosting-plans?utm_source=chatgpt.com)
- [Deployment Slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots?utm_source=chatgpt.com)
- [VNet Integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration?utm_source=chatgpt.com)
- [App Service Security](https://learn.microsoft.com/en-us/azure/app-service/overview-security?utm_source=chatgpt.com)
- [Health Check](https://learn.microsoft.com/azure/app-service/monitor-instances-health-check?utm_source=chatgpt.com)
- [Backup and Restore](https://learn.microsoft.com/en-us/azure/app-service/manage-backup?utm_source=chatgpt.com)
- [Deployment Best Practices](https://learn.microsoft.com/en-us/azure/app-service/deploy-best-practices?utm_source=chatgpt.com)

## **25. Practical Hands-on Assignment**

Theory alone is not enough. Complete this exercise to understand App Service as a DevOps engineer.

Recommended practical project

**Project: Deploy a Python FastAPI application to Azure App Service using Terraform and Azure DevOps.**

**Project completion**

# **0%**

Create a Python FastAPI application locally.

Create a Git repository and push your application code.

Create an Azure Resource Group using Terraform.

Create a Linux App Service Plan.

Create a Linux Web App using Terraform.

Configure application settings and Managed Identity.

Deploy the application through an Azure DevOps CI/CD pipeline.

Create a staging deployment slot.

Deploy a new version to staging and test it.

Swap staging with production.

Configure Application Insights and Health Check.

Configure VNet Integration and test access to a private resource.

Configure Key Vault access using Managed Identity.

Simulate an application failure and troubleshoot it.

0 of 14 completed

Reset

## **26. Recommended Learning Sequence After App Service**

Continue your Azure compute and application hosting journey in this order:

| Order | Topic                    | Learning objective                |
| ----- | ------------------------ | --------------------------------- |
| 1     | Azure App Service        | Web application hosting           |
| 2     | Azure Functions          | Serverless computing              |
| 3     | Azure Container Apps     | Containerized application hosting |
| 4     | Azure Container Registry | Container image management        |
| 5     | Azure Kubernetes Service | Kubernetes orchestration          |
| 6     | Azure API Management     | API publishing and governance     |
| 7     | Application Insights     | Application monitoring            |

**My recommendation:** Spend extra time on App Service Plan vs Web App, deployment slots, Scale Up vs Scale Out, VNet Integration vs Private Endpoint, Managed Identity and Terraform implementation. These are particularly important for practical Azure DevOps interviews.

Your next topic should be **Azure Functions – Complete Notes (Basic to Advanced)**.