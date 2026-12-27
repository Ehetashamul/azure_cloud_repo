# **Complete Azure Cloud Adoption Framework (CAF) Notes**

Beginner to Advanced | Azure Cloud | DevOps | Terraform | Enterprise Architecture | Interview Preparation

These notes are structured as a learning document, starting from fundamental concepts and gradually moving towards enterprise-level Azure architecture. The aim is to help you understand the concepts, connect them with real-world implementation, and explain them confidently in DevOps interviews.

# **Part 1: Understanding Azure Cloud Adoption Framework**

## **1. What is Azure CAF?**

**Azure Cloud Adoption Framework (CAF)** is Microsoft's collection of guidance, best practices, tools and methodologies that help organisations adopt Microsoft Azure successfully.

It helps organisations throughout their cloud journey, from initial planning to deployment, security, governance, operations and continuous improvement.

### **Why do organisations need CAF?**

Imagine an organisation has:

- 200 on-premises servers.
- Multiple databases.
- 50 business applications.
- Different development teams.
- Strict security and compliance requirements.

The organisation wants to migrate everything to Azure.

Without proper planning, it may face:

- Uncontrolled cloud spending.
- Security vulnerabilities.
- Poor network architecture.
- Unnecessary resource creation.
- Compliance issues.
- Difficult infrastructure management.

CAF provides a structured approach to avoid these problems.

## **2. Main objectives of CAF**

1. Plan cloud adoption according to business requirements.
2. Design a secure and scalable cloud architecture.
3. Migrate existing infrastructure and applications.
4. Modernise applications using cloud technologies.
5. Implement governance and compliance.
6. Maintain cloud infrastructure efficiently.
7. Optimise performance and operational costs.

## **3. Azure CAF lifecycle**

Azure CAF has six major methodologies.

## **Six CAF methodologies**

1. **Strategy**

   Define why the organisation wants to adopt cloud.
2. **Plan**

   Assess existing infrastructure and prepare a cloud adoption plan.
3. **Ready**

   Prepare Azure infrastructure and establish the Landing Zone.
4. **Adopt**

   Migrate existing workloads or build new cloud applications.
5. **Govern**

   Establish security, compliance, policies and cost controls.
6. **Manage**

   Monitor, maintain and optimise cloud infrastructure.

**Cross-cutting disciplines**

- Secure: Security across the entire cloud lifecycle.
- Organize: Teams, responsibilities and accountability.

# **Part 2: Detailed explanation of each CAF methodology**

## **4. Strategy – Define the cloud business objectives**

Strategy is the first step in cloud adoption.

Before moving anything to Azure, an organisation must understand why it needs cloud infrastructure.

### **Key activities**

- Define business goals.
- Identify cloud adoption benefits.
- Estimate cloud costs and expected savings.
- Identify business risks.
- Define expected business outcomes.
- Get management approval.

### **Example**

A company currently runs applications on physical servers in its own data centre.

Its business objectives are:

| Existing challenge    | Cloud objective                    |
| --------------------- | ---------------------------------- |
| Expensive hardware    | Reduce infrastructure investment   |
| Limited scalability   | Scale resources when required      |
| Hardware failures     | Improve availability               |
| Manual deployment     | Automate deployments               |
| Difficult maintenance | Simplify infrastructure management |

### **Important terms**

**Business justification:** Why does the organisation need Azure?

**Business outcome:** What measurable improvement should Azure deliver?

**Cloud strategy:** The overall direction and approach for cloud adoption.

**Key Performance Indicator (KPI):** A measurable value used to evaluate success.

Example KPIs:

- Reduce infrastructure costs by 20%.
- Improve application availability.
- Reduce deployment time from hours to minutes.

## **5. Plan – Assess and prepare the migration roadmap**

Once the strategy is defined, the organisation needs a practical implementation plan.

Planning identifies what needs to move, how it will move, and when it will happen.

### **Key activities**

1. Assess existing infrastructure.
2. Identify servers and applications.
3. Understand application dependencies.
4. Identify databases and storage requirements.
5. Estimate Azure infrastructure costs.
6. Identify required skills and resources.
7. Prepare migration phases.

### **Example**

Suppose an organisation has:

| Resource        | Quantity |
| --------------- | -------- |
| Windows Servers | 60       |
| Linux Servers   | 40       |
| SQL Databases   | 15       |
| Applications    | 25       |
| Storage Systems | 10       |

The cloud team assesses each resource and decides the migration approach.

### **Application migration strategies: The 6 Rs**

These are common migration strategies.

| Strategy    | Meaning                            | Example                              |
| ----------- | ---------------------------------- | ------------------------------------ |
| Rehost      | Move without major changes         | On-prem VM to Azure VM               |
| Replatform  | Make limited optimisations         | Move database to Azure SQL           |
| Refactor    | Modify application architecture    | Convert application to microservices |
| Rearchitect | Redesign application significantly | Build cloud-native architecture      |
| Repurchase  | Replace with SaaS                  | Move to Dynamics 365                 |
| Retire      | Remove unused applications         | Decommission an old application      |

**Remember:** These are workload migration approaches, not six CAF methodologies.

## **6. Ready – Prepare the Azure environment**

This is one of the most important stages for Azure infrastructure and DevOps engineers.

Before migrating applications, the organisation must prepare its Azure environment.

The central concept here is the **Azure Landing Zone**.

### **What is an Azure Landing Zone?**

An Azure Landing Zone is a well-designed, secure, scalable and governed Azure foundation where an organisation can deploy and operate its applications and workloads.

Think of it like preparing the foundation of a building before constructing the rooms.

You first prepare:

- Electricity.
- Water supply.
- Security.
- Roads.
- Connectivity.

Similarly, before deploying applications to Azure, you prepare:

- Identity.
- Networking.
- Security.
- Governance.
- Monitoring.
- Subscription structure.

### **Why is a Landing Zone required?**

Without a Landing Zone, every development team might create its own:

- Virtual Network.
- Network Security Group.
- Public IP.
- Virtual Machine.
- Storage Account.
- Access permissions.

This can result in inconsistent architecture and security problems.

With a Landing Zone, the organisation establishes standardised infrastructure and controls.

### **Azure Landing Zone – Main components**

## **Landing Zone architecture components**

**1. Identity and Access Management**

- Microsoft Entra ID
- Azure RBAC
- Managed Identities
- Privileged Identity Management (PIM)

**2. Networking**

- Virtual Networks
- Subnets
- Azure Firewall
- Network Security Groups
- VPN Gateway
- ExpressRoute
- Private Endpoints
- Private DNS

**3. Governance**

- Management Groups
- Azure Policy
- Resource Locks
- Tags
- Compliance

**4. Security**

- Microsoft Defender for Cloud
- Azure Key Vault
- Network Security
- Security Monitoring
- Microsoft Sentinel

**5. Monitoring and Management**

- Azure Monitor
- Log Analytics Workspace
- Application Insights
- Alerts
- Backup and Recovery

**6. Cost Management**

- Azure Cost Management
- Budgets
- Cost Analysis
- Azure Advisor

## **7. Adopt – Migrate or innovate**

After the Azure environment is ready, the organisation can start deploying applications.

CAF's Adopt methodology covers two major approaches.

### **A. Migrate**

Moving existing applications and infrastructure from on-premises to Azure.

Example:

- Physical server → Azure Virtual Machine.
- On-premises SQL Server → Azure SQL Managed Instance.
- On-premises storage → Azure Storage Account.

### **B. Innovate**

Building new applications or modernising existing applications using Azure services.

Example:

- Build APIs using Azure App Service.
- Deploy containers using Azure Kubernetes Service (AKS).
- Use Azure Functions for serverless processing.
- Use Azure AI services for intelligent applications.

### **Typical migration process**

1. Discover existing workloads.
2. Assess dependencies.
3. Prepare target Azure infrastructure.
4. Replicate or migrate data.
5. Test migrated workloads.
6. Perform cutover.
7. Validate application performance.
8. Decommission old infrastructure when appropriate.

### **Important concepts**

**Cutover:** The point when production traffic is switched from the old environment to the new Azure environment.

**Downtime:** The period when an application is unavailable.

**RPO (Recovery Point Objective):** The maximum acceptable amount of data loss, measured in time.

**RTO (Recovery Time Objective):** The maximum acceptable time to restore a service.

Example:

- RPO = 15 minutes.
- RTO = 2 hours.

This means the business accepts up to 15 minutes of data loss and expects service restoration within two hours.

## **8. Govern – Control the Azure environment**

Governance ensures that Azure resources follow organisational standards, policies and compliance requirements.

Imagine a company has 100 subscriptions and multiple development teams.

The organisation needs centralised controls to ensure:

- Only approved Azure regions are used.
- Resources follow naming conventions.
- Required tags are present.
- Unauthorised access is restricted.
- Security standards are maintained.
- Cloud spending is controlled.

### **Main governance services**

| Service               | Purpose                      |
| --------------------- | ---------------------------- |
| Management Groups     | Organise subscriptions       |
| Azure Policy          | Enforce organisational rules |
| Azure RBAC            | Control user permissions     |
| Resource Locks        | Protect important resources  |
| Azure Cost Management | Monitor spending             |
| Microsoft Purview     | Data governance              |

### **Example Azure Policies**

**Policy 1: Allowed locations**

Allow resource creation only in approved regions, such as Central India and South India.

**Policy 2: Required tags**

Every resource must have:

```plaintext
Environment = Production
Owner       = DevOps
Project     = Banking
```

**Policy 3: Allowed resource types**

Restrict deployments to approved resource types.

### **Azure Policy vs RBAC**

| Azure Policy                                              | Azure RBAC                                 |
| --------------------------------------------------------- | ------------------------------------------ |
| Controls what resources can do or how they are configured | Controls who can access resources          |
| Enforces organisational standards                         | Grants permissions                         |
| Example: Restrict public IP creation                      | Example: Give Developer Contributor access |

## **9. Manage – Operate and optimise Azure**

Manage focuses on maintaining the cloud environment after workloads are deployed.

### **Key responsibilities**

- Monitor infrastructure health.
- Monitor application performance.
- Configure alerts.
- Manage incidents.
- Perform backup and recovery.
- Maintain availability.
- Optimise resource utilisation.
- Control cloud spending.

### **Important Azure services**

| Service              | Purpose                                   |
| -------------------- | ----------------------------------------- |
| Azure Monitor        | Infrastructure and application monitoring |
| Log Analytics        | Query and analyse logs                    |
| Application Insights | Application performance monitoring        |
| Azure Backup         | Backup and recovery                       |
| Azure Site Recovery  | Disaster recovery                         |
| Azure Advisor        | Recommendations for optimisation          |

### **Example**

Suppose an Azure Virtual Machine experiences high CPU utilisation.

Azure Monitor detects the issue.

An alert is triggered.

The DevOps team investigates the logs and either optimises the application or scales the infrastructure.

This is an example of the Manage methodology.

## **10. Secure – Security throughout cloud adoption**

Security is not something that should be implemented only after deployment.

It must be considered throughout the entire cloud adoption lifecycle.

Important areas:

- Identity security.
- Network security.
- Data protection.
- Application security.
- Vulnerability management.
- Threat detection.
- Security compliance.

Example services:

- Microsoft Entra ID.
- Microsoft Defender for Cloud.
- Azure Key Vault.
- Azure Firewall.
- Microsoft Sentinel.
- Private Endpoints.

## **11. Organize – Define teams and responsibilities**

Organize focuses on how an organisation structures its cloud adoption teams and responsibilities.

Example:

| Team                | Responsibility                         |
| ------------------- | -------------------------------------- |
| Cloud Strategy Team | Business objectives                    |
| Cloud Platform Team | Landing Zone and shared infrastructure |
| Security Team       | Security and compliance                |
| Networking Team     | Connectivity                           |
| DevOps Team         | Automation and CI/CD                   |
| Application Team    | Application development                |

The objective is to make sure everyone understands their responsibilities.

# **Part 3: Advanced Azure Landing Zone Architecture**

## **12. Important update: Current CAF structure**

Microsoft reorganised its CAF documentation in December 2026. For your notes, distinguish the traditional CAF model from the current structure.

The traditional model is still useful for understanding the cloud journey, but the latest Microsoft documentation presents CAF as two complementary areas:

## **Current Microsoft CAF structure**

**A. Azure Foundation**

1. Strategy
2. Planning
3. Architecture (Ready)
4. Governance
5. Security
6. Management

**B. Common Adoption Scenarios**

- Migration
- Modernization
- Cloud-native development
- AI adoption
- AI agents
- Unified data platform
- Sovereignty
- Azure VMware Solution

The former overarching Adopt methodology has been reorganised into separate migration, modernization and cloud-native scenarios.

For current professional and interview preparation, learn both:

- Traditional CAF: Strategy → Plan → Ready → Adopt → Govern → Manage.
- Current CAF: Foundation + Common Scenarios.

Source: [Microsoft CAF December 2026 changes](https://learn.microsoft.com/en-in/azure/cloud-adoption-framework/whats-new?utm_source=chatgpt.com) and [Current CAF overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview?azure-portal=true\&utm_source=chatgpt.com).

## **13. Azure Resource Hierarchy**

Before understanding Landing Zone architecture, you must understand how Azure resources are organised.

Azure follows a hierarchical structure.

**Microsoft Entra Tenant**

Identity boundary

**Management Groups**

Organise subscriptions and apply governance

**Subscriptions**

Billing, access and resource management boundary

**Resource Groups**

Logical containers for Azure resources

**Resources**

VMs, VNets, Storage, SQL, AKS, etc.

### **13.1 Microsoft Entra Tenant**

A tenant is a dedicated instance of Microsoft Entra ID representing an organisation.

It manages:

- Users.
- Groups.
- Applications.
- Service principals.
- Identity authentication.

Example: A company has 5,000 employees. Their identities can be managed centrally through its Entra tenant.

### **13.2 Management Groups**

Management Groups organise multiple Azure subscriptions.

Their main purpose is centralised governance.

Example:

```plaintext
Tenant Root Group
       |
       ├── Production
       |      ├── Prod-Subscription-01
       |      └── Prod-Subscription-02
       |
       ├── Non-Production
       |      ├── Dev-Subscription
       |      └── Test-Subscription
       |
       └── Sandbox
              └── Sandbox-Subscription
```

Benefits:

- Centralised policy assignments.
- Inherited RBAC permissions.
- Subscription organisation.
- Consistent governance.

**Important:** Policies and role assignments can be inherited from parent management groups, subject to scope and assignment behaviour.

### **13.3 Subscription**

A subscription is a logical boundary for Azure resource management and billing.

Organisations commonly separate subscriptions for:

- Production.
- Development.
- Testing.
- Networking.
- Security.
- Shared services.

Why separate Production and Development?

1. Better isolation.
2. Independent access control.
3. Separate budgets.
4. Reduced risk of accidental changes.
5. Independent resource management.

### **13.4 Resource Groups**

A Resource Group is a logical container that holds related Azure resources.

Example:

```plaintext
Subscription: Production

Resource Group: rg-web-prod
    ├── App Service
    ├── Application Insights
    └── Key Vault

Resource Group: rg-network-prod
    ├── Virtual Network
    ├── NSG
    └── Public IP
```

Important points:

- Every resource belongs to a resource group.
- A resource group belongs to one subscription.
- Resources can be in different regions from their resource group.
- Deleting a resource group normally deletes its contained resources.

### **13.5 Resources**

Resources are the actual services deployed in Azure.

Examples:

- Virtual Machines.
- Storage Accounts.
- Virtual Networks.
- App Services.
- Azure SQL Database.
- AKS Clusters.

## **14. Platform Landing Zone vs Application Landing Zone**

This is a very important enterprise architecture concept.

Azure Landing Zones are commonly divided into two categories.

### **A. Platform Landing Zone**

The Platform Landing Zone provides centralised shared services for the organisation.

It is usually managed by the Cloud Platform or Infrastructure Team.

Common components:

- Identity.
- Connectivity.
- Security.
- Monitoring.
- Shared services.

Example:

```plaintext
Platform Landing Zone
       |
       ├── Identity Subscription
       |       └── Identity Services
       |
       ├── Connectivity Subscription
       |       ├── Hub VNet
       |       ├── Azure Firewall
       |       ├── VPN Gateway
       |       └── ExpressRoute
       |
       └── Management Subscription
               ├── Log Analytics
               ├── Azure Monitor
               └── Automation
```

### **B. Application Landing Zone**

The Application Landing Zone is where application teams deploy their workloads.

Example:

```plaintext
Application Landing Zones
       |
       ├── Production Subscription
       |       ├── HR Application
       |       ├── CRM Application
       |       └── Database
       |
       ├── Development Subscription
       |       ├── Development VMs
       |       └── Development App Service
       |
       └── Testing Subscription
               ├── Test Application
               └── Test Database
```

### **Comparison**

| Platform Landing Zone              | Application Landing Zone          |
| ---------------------------------- | --------------------------------- |
| Shared infrastructure              | Application workloads             |
| Managed by platform team           | Managed by application teams      |
| Centralised services               | Business-specific resources       |
| Identity, connectivity, monitoring | VMs, AKS, App Services, databases |

**Remember:** Platform Landing Zone supports the organisation; Application Landing Zones host business workloads.

## **15. Azure Networking Architecture – Hub and Spoke**

Hub-and-Spoke is a common network topology used in enterprise Azure Landing Zones.

### **What is Hub-and-Spoke?**

It is a networking architecture where one central Virtual Network (Hub) provides shared connectivity and services to multiple application Virtual Networks (Spokes).

[GitHub - BaldbullTech/002-HubSpokeTopology: Sample code to build hub-spoke network in Azure · GitHub](https://images.openai.com/static-rsc-4/ogh4lgGYBet00O-YuOzQfeitG_zm-idgxvBf9dXvmfle495DLOQ5xi0W_KfuE6xMu5_6ELUvwuWxz3R7NzCkSw3UC8hkjVkIURE2BAOCts5EWxoF5QHiW_GjqtCSrdk_1p4ESwGWcp4z_MztbNavP83v91t6miEILAWxA58RRtU?purpose=inline)

[github.com](https://github.com/BaldbullTech/002-HubSpokeTopology?utm_source=chatgpt.com)

### **Hub VNet**

The Hub VNet is the central networking environment.

It commonly contains:

- Azure Firewall.
- VPN Gateway.
- ExpressRoute Gateway.
- Azure Bastion.
- DNS forwarding infrastructure.
- Shared networking services.

### **Spoke VNets**

Spoke VNets host individual applications or environments.

Example:

```plaintext
                    On-Premises
                         |
                 VPN / ExpressRoute
                         |
                    Hub VNet
                         |
             +-----------+-----------+
             |           |           |
          Firewall    Bastion       DNS
             |
       +-----+----------+-----+
       |          |           |
   Prod Spoke  Dev Spoke  Test Spoke
       |          |           |
      AKS         VM       App Service
      SQL       Storage     Database
```

### **VNet Peering**

VNet Peering connects two Azure Virtual Networks using Microsoft's backbone network.

Benefits:

- Private connectivity.
- Low-latency communication.
- No public internet required for peered VNet traffic.

### **Azure Firewall**

Azure Firewall is a managed, stateful network security service.

It provides:

- Network traffic filtering.
- Application rules.
- Network rules.
- Centralised traffic control.
- Threat intelligence-based filtering.

### **Network Security Group (NSG)**

An NSG controls inbound and outbound network traffic using security rules.

Example:

| Priority | Port | Action      |
| -------- | ---- | ----------- |
| 100      | 443  | Allow HTTPS |
| 110      | 22   | Deny SSH    |
| 120      | 3389 | Deny RDP    |

Lower priority numbers are evaluated first.

### **Azure Bastion**

Azure Bastion provides secure RDP/SSH connectivity to Azure VMs through the Azure portal or supported client connections without exposing VM management ports directly to the public internet.

### **VPN Gateway vs ExpressRoute**

| VPN Gateway                              | ExpressRoute                                         |
| ---------------------------------------- | ---------------------------------------------------- |
| Encrypted connectivity over the internet | Private connectivity through a connectivity provider |
| Uses IPsec/IKE VPN tunnels               | Does not traverse the public internet                |
| Usually simpler to establish             | Requires provider and circuit setup                  |
| Internet-dependent                       | Provider-backed private connectivity                 |

### **Private Endpoint**

A Private Endpoint provides a private IP address in your VNet for connecting to an Azure service over Private Link.

Example: Accessing an Azure Storage Account privately without exposing its service endpoint to the public internet.

### **User Defined Routes (UDR)**

UDRs allow administrators to control how network traffic is routed.

Example:

You want all outbound traffic from a spoke VNet to pass through Azure Firewall.

You can configure a route table with:

```plaintext
Address Prefix: 0.0.0.0/0
Next Hop Type: Virtual Appliance
Next Hop Address: Azure Firewall Private IP
```

Associate the route table with the appropriate spoke subnet.

**Important:** UDRs, NSGs, and Azure Firewall serve different purposes:

- UDR: Controls the traffic path.
- NSG: Allows or denies network traffic.
- Firewall: Provides centralised network traffic inspection and filtering.

# **Part 4: Identity, Security and Governance – Advanced Concepts**

## **16. Microsoft Entra ID**

Microsoft Entra ID (formerly Azure Active Directory) is Microsoft's cloud-based identity and access management service.

It manages authentication and identity for users, applications and services.

### **Important concepts**

| Concept            | Meaning                                   |
| ------------------ | ----------------------------------------- |
| Authentication     | Verifying who you are                     |
| Authorization      | Determining what you can access           |
| MFA                | Additional verification during sign-in    |
| Conditional Access | Applying access rules based on conditions |
| Service Principal  | Identity used by an application           |
| Managed Identity   | Azure-managed identity for a resource     |
| PIM                | Just-in-time privileged access management |

### **Authentication vs Authorization**

Example:

You log in to Azure using your company credentials.

- Authentication: Azure verifies your identity.
- Authorization: Azure checks whether you have permission to create a VM.

## **17. Azure RBAC**

RBAC stands for Role-Based Access Control.

It determines what actions a user, group, service principal or managed identity can perform on Azure resources.

### **Three important elements**

1. Security Principal – Who receives access?
2. Role Definition – What permissions are granted?
3. Scope – Where does the permission apply?

Example:

```plaintext
User: Developer01

Role: Contributor

Scope: Resource Group
       rg-development
```

This user can manage supported resources in that resource group but cannot automatically manage the entire subscription.

### **Common built-in roles**

| Role                      | Permission                                     |
| ------------------------- | ---------------------------------------------- |
| Owner                     | Full access, including access management       |
| Contributor               | Manage resources, but cannot grant RBAC access |
| Reader                    | View resources                                 |
| User Access Administrator | Manage access assignments                      |
| Network Contributor       | Manage networking resources                    |

### **RBAC scope hierarchy**

RBAC assignments can be made at:

- Management Group.
- Subscription.
- Resource Group.
- Individual Resource.

Permissions generally inherit down the hierarchy.

## **18. Managed Identity vs Service Principal**

Both can provide identities for applications and automation, but they differ in credential management.

| Managed Identity                                              | Service Principal                                            |
| ------------------------------------------------------------- | ------------------------------------------------------------ |
| Managed by Azure                                              | Application identity in Entra ID                             |
| Azure manages credentials                                     | Credentials or federated identity are configured             |
| Best suited to supported Azure-hosted workloads               | Suitable for applications and automation across environments |
| No client secret required for managed identity authentication | Can use certificates, secrets or workload federation         |

**Example:** An Azure VM needs to read secrets from Key Vault.

Instead of storing a password in the VM, assign a Managed Identity and grant it the required Key Vault permission.

## **19. Azure Policy**

Azure Policy is used to enforce organisational standards and assess resource compliance.

### **Important terminology**

**Policy Definition:** The rule that describes what is allowed or required.

**Initiative:** A collection of policy definitions.

**Assignment:** Applying a policy or initiative to a particular scope.

**Compliance:** Whether resources satisfy the assigned policies.

### **Example**

Policy: Only allow resources in approved regions.

If someone tries to deploy a resource in an unapproved region, Azure Policy can deny the deployment.

### **Azure Policy effects**

| Effect            | Purpose                                              |
| ----------------- | ---------------------------------------------------- |
| Deny              | Blocks non-compliant requests                        |
| Audit             | Records non-compliance                               |
| Append            | Adds properties to a request                         |
| Modify            | Modifies resource properties                         |
| DeployIfNotExists | Deploys supporting resources when conditions are met |
| AuditIfNotExists  | Audits missing related resources                     |
| Disabled          | Disables the policy effect                           |

## **20. Resource Locks**

Resource Locks protect important Azure resources against accidental modification or deletion.

Two common types:

| Lock         | Behaviour                                                                   |
| ------------ | --------------------------------------------------------------------------- |
| CanNotDelete | Resource can be modified but not deleted                                    |
| ReadOnly     | Resource cannot be modified or deleted through normal management operations |

Example:

Apply a CanNotDelete lock to a production database.

This helps prevent accidental deletion.

## **21. Azure Security Services**

| Service                      | Purpose                                                 |
| ---------------------------- | ------------------------------------------------------- |
| Microsoft Defender for Cloud | Cloud security posture management and threat protection |
| Azure Key Vault              | Store secrets, keys and certificates                    |
| Azure Firewall               | Centralised network security                            |
| NSG                          | Network traffic filtering                               |
| Microsoft Sentinel           | Cloud-native SIEM and SOAR                              |
| Private Link                 | Private connectivity to supported services              |
| Microsoft Entra ID           | Identity and access management                          |

### **Azure Key Vault**

Key Vault securely stores:

- Passwords.
- API keys.
- Certificates.
- Cryptographic keys.

Example:

An application requires a database connection string.

Instead of hardcoding it in the source code, store it in Key Vault and allow the application to retrieve it using an appropriately authorised identity.

**Important:** Never store secrets directly in Terraform files, Git repositories or pipeline YAML.

# **Part 5: Infrastructure as Code – Terraform and Azure CAF**

## **22. What is Infrastructure as Code?**

Infrastructure as Code (IaC) means creating and managing infrastructure using configuration files instead of manually creating resources through a graphical interface.

Example:

Traditionally, an engineer manually creates:

- Resource Group.
- Virtual Network.
- Subnet.
- NSG.
- Virtual Machine.

Using Terraform, these resources can be defined in configuration files and deployed automatically.

### **Benefits of IaC**

1. Automation.
2. Repeatability.
3. Version control.
4. Consistency.
5. Reduced human error.
6. Faster deployment.
7. Easier infrastructure auditing.

## **23. Terraform in Azure Landing Zones**

Terraform is commonly used to automate Azure Landing Zone infrastructure.

It can provision:

- Management Groups.
- Subscriptions, where permissions and subscription vending arrangements support it.
- Resource Groups.
- Virtual Networks.
- Subnets.
- Azure Firewall.
- Route Tables.
- Azure Policies.
- RBAC assignments.
- Monitoring resources.
- Key Vault.

### **Example Terraform project structure**

```plaintext
azure-landing-zone/
│
├── backend.tf
├── providers.tf
├── versions.tf
├── variables.tf
├── outputs.tf
├── main.tf
│
├── modules/
│   ├── management-groups/
│   ├── networking/
│   ├── firewall/
│   ├── policies/
│   ├── role-assignments/
│   ├── monitoring/
│   └── keyvault/
│
├── environments/
│   ├── dev/
│   ├── test/
│   └── prod/
│
└── pipelines/
    └── azure-pipelines.yml
```

### **Why use Terraform modules?**

Modules allow us to create reusable infrastructure components.

For example, instead of writing VNet configuration repeatedly for Dev, Test and Production, we create one reusable networking module and provide different input variables.

### **Terraform commands**

| Command                | Purpose                                     |
| ---------------------- | ------------------------------------------- |
| `terraform init`       | Initialise the working directory            |
| `terraform fmt`        | Format configuration files                  |
| `terraform validate`   | Validate configuration syntax and structure |
| `terraform plan`       | Preview infrastructure changes              |
| `terraform apply`      | Apply infrastructure changes                |
| `terraform destroy`    | Destroy managed infrastructure              |
| `terraform state list` | List resources in state                     |

## **24. Terraform State Management**

Terraform State is an important concept.

Terraform uses its state file to track the relationship between configuration and deployed infrastructure.

By default, it creates:

```plaintext
terraform.tfstate
```

In an enterprise environment, local state files are generally avoided for shared deployments.

### **Remote Backend**

An Azure Storage Account can store Terraform state remotely.

Typical configuration:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "stterraformstate"
    container_name       = "tfstate"
    key                  = "prod.tfstate"
  }
}
```

Benefits:

- Centralised state.
- Team collaboration.
- State locking and concurrency protection.
- Controlled access.
- Better operational management.

**Important:** Configure access to the storage backend securely. Azure Blob Storage provides state locking and consistency mechanisms; Terraform's AzureRM backend uses them to protect concurrent operations.

## **25. Azure DevOps Pipeline for Landing Zone**

An enterprise can automate Landing Zone provisioning using Azure DevOps.

### **Typical CI/CD workflow**

1. Developer writes Terraform configuration.
2. Pushes code to Git repository.
3. Creates Pull Request.
4. Run Terraform formatting and validation.
5. Run security scanning using tfsec or Checkov.
6. Run Terraform Plan.
7. Review and approve the changes.
8. Run Terraform Apply.
9. Validate deployed Azure resources.

### **Pipeline stages**

| Stage         | Purpose                                   |
| ------------- | ----------------------------------------- |
| Checkout      | Download source code                      |
| Init          | Initialise Terraform                      |
| Format        | Check code formatting                     |
| Validate      | Validate Terraform configuration          |
| Security Scan | Identify infrastructure misconfigurations |
| Plan          | Preview changes                           |
| Approval      | Obtain required approval                  |
| Apply         | Deploy infrastructure                     |
| Validation    | Verify deployment                         |

### **Authentication**

For enterprise Azure DevOps pipelines, prefer secure, non-interactive authentication such as:

- Workload Identity Federation (WIF).
- Managed Identity where supported by the execution environment.

Avoid hardcoding service principal secrets in pipeline YAML.

### **Important distinction**

There are two different deployment pipelines:

**Infrastructure pipeline:** Creates and manages Azure infrastructure.

**Application pipeline:** Builds, tests and deploys application code.

Both work together, but they have different responsibilities.

# **Part 6: Migration, Modernization and Cloud-Native Architecture**

## **26. Migration**

Migration means moving existing infrastructure, applications or data from on-premises or another cloud to Azure.

### **Common migration tools**

| Tool                             | Purpose                                             |
| -------------------------------- | --------------------------------------------------- |
| Azure Migrate                    | Assess and migrate servers, databases and workloads |
| Azure Database Migration Service | Database migration                                  |
| Azure Storage Mover              | File and storage migration scenarios                |
| Azure Site Recovery              | Replication and disaster recovery                   |
| Azure Data Box                   | Physical transfer of large datasets                 |

### **Typical migration architecture**

```plaintext
       On-Premises Data Centre
                 |
        VPN / ExpressRoute
                 |
            Azure Hub
                 |
        Azure Landing Zone
                 |
        Migration Services
                 |
       Azure Virtual Machines
                 |
       Application Validation
                 |
          Production Cutover
```

### **Example**

A company wants to migrate 50 Windows servers from its data centre to Azure.

The migration team:

1. Discovers existing servers.
2. Assesses dependencies.
3. Selects target VM sizes.
4. Prepares Azure Landing Zone.
5. Replicates server data.
6. Tests migrated VMs.
7. Performs production cutover.
8. Monitors the migrated environment.

## **27. Modernization**

Modernization means improving existing applications to take advantage of cloud capabilities.

Example:

An organisation currently runs a traditional application on a Windows Server.

Instead of simply moving that VM to Azure, it may:

- Move the web application to Azure App Service.
- Move the database to Azure SQL.
- Use Azure Functions for background processing.
- Introduce API-based communication.
- Implement CI/CD automation.

### **Migration vs Modernization**

| Migration                          | Modernization                       |
| ---------------------------------- | ----------------------------------- |
| Moves existing workloads           | Improves or redesigns workloads     |
| Can preserve existing architecture | Can change application architecture |
| Rehosting is one example           | Refactoring is one example          |

## **28. Cloud-Native Development**

Cloud-native means designing applications specifically to take advantage of cloud infrastructure.

Common technologies:

- Microservices.
- Containers.
- Kubernetes.
- Serverless computing.
- APIs.
- Event-driven architecture.
- Automated CI/CD.
- Infrastructure as Code.

### **Example Azure architecture**

```plaintext
              Internet
                  |
             Azure Front Door
                  |
             Application Gateway
                  |
              AKS Cluster
                  |
        +---------+----------+
        |         |          |
      User     Payment    Notification
     Service   Service      Service
        |         |          |
        +---------+----------+
                  |
              Databases
```

This is an illustrative architecture; the exact services depend on application requirements.

# **Part 7: Enterprise Operations and Advanced Concepts**

## **29. Azure Monitoring and Observability**

Monitoring helps organisations understand the health, availability and performance of infrastructure and applications.

### **Three important observability pillars**

| Pillar  | Meaning                                    |
| ------- | ------------------------------------------ |
| Metrics | Numerical measurements                     |
| Logs    | Records of events and activities           |
| Traces  | Request flow across distributed components |

### **Azure Monitor**

Azure Monitor is Microsoft's central monitoring platform for Azure resources and applications.

It collects and analyses:

- Metrics.
- Logs.
- Traces.
- Alerts.

### **Log Analytics Workspace**

A Log Analytics Workspace stores and allows querying of log data using Kusto Query Language (KQL).

Example:

```kusto
AzureActivity
| where ActivityStatusValue == "Failure"
| project TimeGenerated,
          Caller,
          OperationNameValue
| order by TimeGenerated desc
```

This query helps identify failed Azure management operations.

### **Application Insights**

Application Insights helps monitor application performance.

It can track:

- Request duration.
- Application failures.
- Dependencies.
- Exceptions.
- Application availability.

## **30. Backup and Disaster Recovery**

### **Backup**

Backup means creating recoverable copies of data and systems.

Azure Backup provides backup capabilities for supported workloads.

### **Disaster Recovery**

Disaster Recovery (DR) means restoring services when a major failure affects the primary environment.

Azure Site Recovery supports replication and recovery scenarios.

### **High Availability vs Disaster Recovery**

| High Availability                  | Disaster Recovery                         |
| ---------------------------------- | ----------------------------------------- |
| Reduces service interruption       | Restores service after a major disruption |
| Focuses on continuous availability | Focuses on recovery                       |
| Example: Availability Zones        | Example: Cross-region recovery            |

### **Availability Zones**

Availability Zones are physically separate locations within an Azure region, each with independent power, cooling and networking.

They help protect workloads against certain datacentre-level failures.

### **Multi-Region Architecture**

An organisation can deploy workloads in:

- Primary region.
- Secondary region.

Example:

```plaintext
          Global Users
                |
          Azure Front Door
                |
        +-------+-------+
        |               |
    Primary Region   Secondary Region
        |               |
     App Service      App Service
        |               |
     Database        Replicated DB
```

The actual failover design depends on the application's data replication, recovery objectives and service capabilities.

## **31. Azure Cost Management and FinOps**

FinOps is an operational approach that helps organisations manage cloud spending and maximise business value from cloud investments.

### **Important practices**

1. Set budgets.
2. Monitor spending.
3. Apply resource tags.
4. Right-size VMs.
5. Remove unused resources.
6. Use autoscaling where appropriate.
7. Review Azure Advisor recommendations.
8. Allocate costs to business units and projects.

### **Example**

A Development VM is not required during weekends.

An organisation can automate its shutdown outside working hours to reduce unnecessary compute costs.

# **Part 8: Putting Everything Together – Real Enterprise Scenario**

## **32. End-to-end Azure CAF implementation**

Imagine a banking organisation wants to move its existing data centre infrastructure to Azure.

It has:

- 100 servers.
- 20 applications.
- 10 databases.
- Multiple development teams.
- Strict security requirements.

How would it approach the project?

## **End-to-end implementation**

1. **Strategy**

   Identify business objectives, expected savings, security requirements and adoption goals.
2. **Planning**

   Inventory 100 servers, assess application dependencies, and create migration waves.
3. **Architecture / Ready**

   Design Landing Zones, tenant hierarchy, identity, connectivity, monitoring and security.
4. **Migration / Modernization / Cloud-native**

   Move suitable workloads, modernise selected applications and build new cloud-native services.
5. **Governance**

   Implement Management Groups, Azure Policy, RBAC, budgets and compliance controls.
6. **Security**

   Implement least privilege, MFA, Defender for Cloud, Key Vault, network controls and threat detection.
7. **Management**

   Configure Azure Monitor, Log Analytics, backup, DR, alerting and cost optimisation.

## **33. What would a DevOps Engineer do in this project?**

This is where your Azure, Terraform and CI/CD knowledge connects with CAF.

| Area           | DevOps responsibility                                  |
| -------------- | ------------------------------------------------------ |
| Infrastructure | Provision resources using Terraform                    |
| Networking     | Automate VNet, subnets, NSGs and route tables          |
| Security       | Integrate Key Vault and secure pipeline authentication |
| Governance     | Implement Azure Policy and RBAC through IaC            |
| CI/CD          | Build infrastructure and application pipelines         |
| Monitoring     | Configure diagnostics, alerts and dashboards           |
| Operations     | Support incidents and infrastructure changes           |
| Cost           | Automate resource management and optimise usage        |

**Important:** In large enterprises, the Landing Zone is often already provided by the central Cloud Platform Team. Application DevOps engineers generally consume that foundation rather than independently redesigning the entire enterprise Landing Zone.

# **Part 9: Important Interview Questions and Answers**

These questions are particularly relevant to Azure DevOps, Cloud Infrastructure and Terraform roles.

## **34. Fundamental questions**

**Q1. What is Azure CAF?**

Azure Cloud Adoption Framework is Microsoft's guidance for helping organisations plan, design, adopt, govern, secure and manage Azure environments.

**Q2. What is an Azure Landing Zone?**

An Azure Landing Zone is a secure, scalable and governed Azure foundation that provides standardised identity, networking, security, governance and monitoring for application workloads.

**Q3. Is Azure Landing Zone an Azure service?**

No. It is an architectural approach and implementation framework built using Azure services and best practices.

**Q4. Why should we create a Landing Zone before migrating applications?**

To ensure the target environment has proper identity, networking, security, governance and monitoring before workloads are deployed.

**Q5. What is the difference between CAF and Landing Zone?**

CAF provides the overall cloud adoption guidance. Landing Zone provides the actual Azure architectural foundation.

## **35. Architecture questions**

**Q6. What is the difference between Platform and Application Landing Zones?**

Platform Landing Zones provide shared services such as identity, networking, security and monitoring. Application Landing Zones host business applications and workloads.

**Q7. Why do we use Management Groups?**

To organise subscriptions and apply policies and access controls centrally.

**Q8. Why do enterprises use multiple subscriptions?**

For isolation, billing, access management, governance and resource organisation.

**Q9. Explain Hub-and-Spoke architecture.**

It is a network topology where a central Hub VNet provides shared connectivity and network services to multiple Spoke VNets hosting applications.

**Q10. What is the difference between Azure Firewall and NSG?**

Azure Firewall provides centralised network traffic inspection and filtering. NSG controls inbound and outbound traffic using network security rules.

## **36. Governance and security questions**

**Q11. What is Azure Policy?**

Azure Policy enforces organisational standards and evaluates Azure resources for compliance.

**Q12. What is the difference between Azure Policy and RBAC?**

Policy controls resource configuration and compliance. RBAC controls who can perform actions on Azure resources.

**Q13. What is Managed Identity?**

It is an identity managed by Azure that allows supported resources to authenticate to other services without managing credentials manually.

**Q14. What is Azure Key Vault?**

It is a secure service for storing and managing secrets, keys and certificates.

**Q15. What is the principle of least privilege?**

Users and applications should receive only the permissions necessary to perform their tasks.

## **37. Terraform and DevOps questions**

**Q16. How do you automate Landing Zone provisioning?**

Using Terraform modules and Azure DevOps pipelines to provision networking, policies, identity, monitoring and other infrastructure components.

**Q17. How do you manage Terraform state in an enterprise?**

Using a remote Azure Storage backend with controlled access, state locking and appropriate state isolation.

**Q18. How do you authenticate Terraform with Azure?**

Using a service connection configured with Workload Identity Federation or an appropriate managed identity.

**Q19. How do you prevent insecure infrastructure deployments?**

Using Terraform validation, security scanners, Azure Policy, RBAC, code reviews and controlled approvals.

**Q20. What happens if Terraform Apply fails?**

Investigate the error, check the deployment and Terraform state, resolve the root cause, and rerun the deployment after validating the proposed changes. Avoid manually modifying state unless absolutely necessary.

# **Part 10: Important Terminology – Quick Revision**

| Term               | Simple meaning                       |
| ------------------ | ------------------------------------ |
| CAF                | Cloud adoption guidance              |
| Landing Zone       | Azure foundation                     |
| Tenant             | Identity boundary                    |
| Management Group   | Subscription organisation            |
| Subscription       | Resource and billing boundary        |
| Resource Group     | Logical resource container           |
| VNet               | Private Azure network                |
| Subnet             | Network subdivision                  |
| NSG                | Network traffic filtering            |
| UDR                | Custom network routing               |
| Azure Firewall     | Centralised network security         |
| Bastion            | Secure VM connectivity               |
| ExpressRoute       | Private connectivity to Azure        |
| VPN Gateway        | Encrypted VPN connectivity           |
| Private Endpoint   | Private access to supported services |
| RBAC               | Access permissions                   |
| Azure Policy       | Governance rules                     |
| Managed Identity   | Azure-managed workload identity      |
| Key Vault          | Secrets and key management           |
| Azure Monitor      | Monitoring platform                  |
| Log Analytics      | Log analysis                         |
| Defender for Cloud | Cloud security                       |
| Terraform          | Infrastructure automation            |
| IaC                | Infrastructure as Code               |
| CI/CD              | Continuous Integration and Delivery  |
| RPO                | Acceptable data loss                 |
| RTO                | Acceptable recovery time             |
| HA                 | High Availability                    |
| DR                 | Disaster Recovery                    |
| FinOps             | Cloud financial management           |

# **Part 11: Recommended Learning Sequence**

Don't try to memorise everything together. Study these subjects in sequence.

**Your CAF learning tracker**

0/11 completed

**1. CAF fundamentals**

Understand the framework, business objectives and adoption lifecycle.

**2. Azure Resource Hierarchy**

Tenant, Management Groups, Subscriptions and Resource Groups.

**3. Azure Landing Zone**

Platform and Application Landing Zones.

**4. Azure Networking**

VNet, Subnet, Peering, Hub-Spoke, NSG, Firewall, UDR.

**5. Identity and Governance**

Entra ID, RBAC, Managed Identity and Azure Policy.

**6. Azure Security**

Defender for Cloud, Key Vault, Private Link and Sentinel.

**7. Terraform Implementation**

Modules, state, remote backend and reusable code.

**8. Azure DevOps Automation**

Infrastructure pipelines, WIF, approvals and security scanning.

**9. Migration and Modernization**

Azure Migrate, 6 Rs, application modernization.

**10. Monitoring and DR**

Azure Monitor, KQL, Backup, Site Recovery, RPO and RTO.

**11. Enterprise Architecture**

Multi-subscription, multi-region and end-to-end architecture.

Reset progress

# **Part 12: Official Microsoft Learning Resources**

Use these as your reference material while preparing your notes.

1. [Microsoft Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/?utm_source=chatgpt.com) – Overall framework.
2. [What is the Cloud Adoption Framework?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview?azure-portal=true\&utm_source=chatgpt.com) – Current architecture and foundation.
3. [Prepare your secure cloud estate](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/ready?utm_source=chatgpt.com) – Landing Zone readiness and security.
4. [Azure Landing Zone design areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/?utm_source=chatgpt.com) – Landing Zone architecture.
5. [Azure Landing Zone architecture guidance](https://learn.microsoft.com/en-us/azure/architecture/landing-zones/?utm_source=chatgpt.com) – Enterprise architecture.
6. [Microsoft Learn CAF training](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/?utm_source=chatgpt.com) – Structured learning module.

## **My recommendation for your preparation**

Since you're already working with Azure, Terraform and Azure DevOps, don't study CAF only as theory.

Use this approach:

**Understand the concept → Draw the architecture → Identify Azure services → Implement using Terraform → Automate using Azure DevOps → Explain in an interview.**

One important distinction for your notes: CAF is the overall decision-making framework, whereas Azure Landing Zone is its architectural foundation. Also, Microsoft's December 2026 reorganisation means you should use the current Foundation and Common Scenarios structure when referencing the latest documentation.

**Next, I recommend studying Azure Landing Zone architecture in depth, including its complete enterprise hierarchy and Terraform implementation.** This will connect almost everything you've learned in Azure infrastructure and DevOps.