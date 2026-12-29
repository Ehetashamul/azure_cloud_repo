# **Azure Security – Complete Notes from Basic to Advanced**

Azure Security is one of the most important topics for Azure Cloud and DevOps Engineers. It covers how to protect cloud infrastructure, applications, identities, networks, data, secrets, and CI/CD pipelines.

In a production environment, security is not a single Azure service. It is a combination of multiple security controls working together.

**The core objective is to protect:**

1. Identity – Who can access resources?
2. Network – Who can communicate with resources?
3. Infrastructure – How are cloud resources protected?
4. Data – How is sensitive information secured?
5. Applications – How are applications protected from attacks?
6. Secrets – How are passwords, certificates, and keys stored?
7. Operations – How are threats detected and security incidents handled?

## **1. What is Azure Security?**

Azure Security refers to the tools, services, policies, and practices used to protect Azure environments against unauthorised access, data breaches, malware, misconfiguration, and other security threats.

Imagine an enterprise application hosted in Azure:

```plaintext
             Internet Users
                   |
                   v
             Azure Front Door
                   |
                   v
           Application Gateway
                (WAF)
                   |
                   v
             Azure Firewall
                   |
                   v
             Virtual Network
                   |
          +--------+--------+
          |                 |
       Frontend           Backend
          |                 |
          +--------+--------+
                   |
                   v
              Azure SQL
                   |
                   v
              Application Data

     Identity: Microsoft Entra ID
     Secrets: Azure Key Vault
     Posture: Microsoft Defender for Cloud
     Threat Detection: Microsoft Sentinel
     Governance: Azure Policy
```

Each component has a different security responsibility.

## **2. Azure Security – Core security principles**

Before learning individual Azure services, understand these foundational concepts.

### **2.1 CIA Triad**

The CIA Triad is a fundamental information security model.

**Confidentiality**

Only authorised people can access data.

**Integrity**

Data remains accurate and unmodified.

**Availability**

Systems and data remain accessible.

Example:

- Confidentiality: Only authorised users can access payroll data.
- Integrity: Unauthorised users cannot modify employee salary records.
- Availability: The payroll application remains available during failures.

### **2.2 Defence in Depth**

Defence in Depth means implementing multiple security layers rather than relying on a single security control.

[Introduction - KodeKloud](https://images.openai.com/static-rsc-4/I1VT8bgY_-nZqdRQIVPQ1Z3X6cUG_bu31vY9jKS_OnsgZyXH0PTV-29KmpnAzl0KIZXYfSIIWpeYiLnEpIB50ehwUORwG-HqIeSChauWAYJHzIvZI_MBOkk1zlPElEKAo3gukrn--il8xQhbry7ZG6VqqKukON5JL-kRrHNnAXw?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/Microsoft-Azure-Security-Technologies-AZ-500/Database-Security/Introduction/page?utm_source=chatgpt.com)

Typical security layers:

| Layer       | Security control                            |
| ----------- | ------------------------------------------- |
| Physical    | Datacenter security managed by Microsoft    |
| Identity    | Microsoft Entra ID, MFA, Conditional Access |
| Perimeter   | Azure DDoS Protection, WAF                  |
| Network     | NSG, Azure Firewall, Private Endpoint       |
| Compute     | VM security, patching, endpoint protection  |
| Application | Secure coding, authentication, WAF          |
| Data        | Encryption, access control, Key Vault       |

If one security layer is compromised, other layers can help prevent or limit the damage.

### **2.3 Zero Trust Security**

Zero Trust is a security model based on the principle:

> Never trust, always verify.

Instead of automatically trusting a user or device because it is inside the corporate network, verify access continuously using identity, device, location, risk, and resource context.

The three main principles are:

1. Verify explicitly.
2. Use least-privilege access.
3. Assume breach.

Example:

An employee tries to access a production Azure environment.

- Verify the employee's identity.
- Check MFA.
- Evaluate device compliance and sign-in risk.
- Grant only the required permissions.
- Monitor the activity.

### **2.4 Shared Responsibility Model**

Microsoft and the customer share responsibility for cloud security.

The responsibility depends on the cloud service model.

| Responsibility                | IaaS      | PaaS      | SaaS      |
| ----------------------------- | --------- | --------- | --------- |
| Physical datacenter           | Microsoft | Microsoft | Microsoft |
| Physical network              | Microsoft | Microsoft | Microsoft |
| Host infrastructure           | Microsoft | Microsoft | Microsoft |
| Guest OS                      | Customer  | Microsoft | Microsoft |
| Application                   | Customer  | Customer  | Microsoft |
| Data and access configuration | Customer  | Customer  | Customer  |

Example:

- Azure VM: You manage the guest OS, patching, application, and access configuration.
- Azure App Service: Microsoft manages the underlying OS platform, but you secure your application, identity, settings, and data.
- Microsoft 365: Microsoft manages the SaaS application infrastructure, but you still manage user identities, permissions, and data governance.

## **3. Microsoft Entra ID – Identity and Access Management**

Very important for DevOps interviews

Microsoft Entra ID (formerly Azure Active Directory or Azure AD) is Microsoft's cloud-based identity and access management service.

It manages identities and controls authentication and access to Azure resources and applications.

### **What does Entra ID manage?**

- User identities
- Groups
- Service principals
- Managed identities
- Application registrations
- Authentication
- Multi-Factor Authentication (MFA)
- Conditional Access

### **Authentication vs Authorization**

These are two different security concepts.

| Authentication                     | Authorization                      |
| ---------------------------------- | ---------------------------------- |
| Verifies who you are               | Determines what you can access     |
| Checks identity                    | Checks permissions                 |
| Example: Username + password + MFA | Example: Permission to create a VM |

Example:

An employee signs into Azure using Microsoft Entra ID.

1. Entra ID authenticates the employee.
2. Azure checks the employee's assigned permissions.
3. If authorised, the employee can access the permitted resources.

### **3.1 Multi-Factor Authentication (MFA)**

MFA requires users to provide additional verification beyond their primary authentication method.

Examples:

- Password + Authenticator approval
- Password + security key
- Password + another supported verification method

Why use MFA?

Even if an attacker obtains a user's password, MFA provides an additional security layer.

### **3.2 Conditional Access**

Conditional Access evaluates signals and applies access policies.

For example:

```plaintext
User attempts login
        |
        v
Microsoft Entra ID
        |
        v
Conditional Access Policy
        |
    +---+---+
    |       |
  Trusted  Risky
  Context  Context
    |       |
    v       v
  Allow   Block / Require
          Additional MFA
```

Example policies:

- Require MFA for administrative users.
- Block sign-ins from specified locations.
- Require compliant devices.
- Require stronger authentication for sensitive applications.
- Block legacy authentication where appropriate.

Conditional Access is Microsoft's Zero Trust policy engine.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **3.3 Azure RBAC – Role-Based Access Control**

Azure RBAC controls what users, groups, service principals, and managed identities can do on Azure resources.

For example:

You have a production Resource Group and want to give a developer read-only access.

Assign the **Reader** role at the Resource Group scope.

The developer can view resources but cannot modify them.

### **Azure RBAC components**

RBAC has four important elements:

1. Security principal – Who receives access?
2. Role definition – What permissions are granted?
3. Scope – Where are permissions applied?
4. Role assignment – The relationship between the principal, role, and scope.

```plaintext
Security Principal
(User / Group / Managed Identity)
             |
             v
        Role Definition
       (Reader / Contributor)
             |
             v
            Scope
  (Subscription / RG / Resource)
             |
             v
        Role Assignment
             |
             v
        Access Granted
```

### **Common Azure built-in roles**

| Role                          | Permissions                                          |
| ----------------------------- | ---------------------------------------------------- |
| Owner                         | Full access, including assigning roles               |
| Contributor                   | Manage resources, but cannot assign Azure RBAC roles |
| Reader                        | View resources                                       |
| User Access Administrator     | Manage user access                                   |
| Virtual Machine Contributor   | Manage VMs, subject to role permissions              |
| Network Contributor           | Manage network resources                             |
| Storage Blob Data Reader      | Read blob data                                       |
| Storage Blob Data Contributor | Read, write, and delete blob data                    |

**Important:** Azure resource roles and data-plane roles are different.

For example:

- `Reader` can view the Storage Account resource configuration.
- `Storage Blob Data Reader` can read blob contents.

Having one does not automatically grant the other.

### **Azure RBAC scope hierarchy**

[How to organize and inventory servers using hierarchies, tagging, and reporting - Azure Arc | Microsoft Learn](https://images.openai.com/static-rsc-4/zwNsHp45hnN8Srhey1YJZeH5MJf1ST3l-PdTrEgROtdgG_U1_R7_-YaD5nD9YNu-Gfsmm3nURZ_zWNPPWTjIyFAsc6FYw0oeANFJCjroeNpBvfPOhxmK4ukHM2qg3kld7Z02YxafuwbzxiXfiZjwxumfO7YZJk8TnkJVCosUEfk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/azure-arc/servers/organize-inventory-servers?utm_source=chatgpt.com)

```plaintext
Management Group
       |
       v
Subscription
       |
       v
Resource Group
       |
       v
Individual Resource
```

Permissions assigned at a parent scope are inherited by child scopes, subject to applicable conditions and deny assignments.

**Example:**

Assign Contributor at a Resource Group level. The user can manage supported resources within that Resource Group, but not resources in unrelated Resource Groups.

### **3.4 RBAC vs Microsoft Entra roles**

| Azure RBAC                                          | Microsoft Entra roles                          |
| --------------------------------------------------- | ---------------------------------------------- |
| Controls Azure resource access                      | Controls Entra directory administration        |
| Scope: Management group, subscription, RG, resource | Scope: Tenant or supported directory scope     |
| Example: Contributor                                | Example: Global Administrator                  |
| Used for Azure infrastructure                       | Used for identity and directory administration |

Do not confuse Azure Owner with Microsoft Entra Global Administrator.

## **4. Managed Identity – Secure authentication without passwords**

Must-know DevOps concept

Managed Identity is an identity automatically managed by Microsoft Entra ID for an Azure resource.

It allows applications and Azure services to authenticate to other services without storing passwords, client secrets, or certificates in application code.

### **The problem without Managed Identity**

Suppose your application runs on Azure App Service and needs to access Azure Key Vault.

Without Managed Identity:

```plaintext
Application
     |
     v
Hardcoded Client ID
Client Secret
     |
     v
Microsoft Entra ID
     |
     v
Azure Key Vault
```

Problems:

- Secrets need to be stored.
- Secrets can leak through source code.
- Secrets require rotation.
- Developers may accidentally commit credentials to Git.

### **The solution: Managed Identity**

```plaintext
Azure App Service
       |
       v
System-Assigned Identity
       |
       v
Microsoft Entra ID
       |
       v
Access Token
       |
       v
Azure Key Vault
       |
       v
Secret Retrieved
```

The application obtains an access token through the Azure identity platform and uses it to access the authorised resource.

### **Types of Managed Identity**

| System-assigned                                 | User-assigned                                 |
| ----------------------------------------------- | --------------------------------------------- |
| Created as part of an Azure resource            | Created as an independent Azure resource      |
| Lifecycle tied to that resource                 | Independent lifecycle                         |
| Deleted when the associated resource is deleted | Can be reused by multiple supported resources |
| Simple for one-resource scenarios               | Useful for shared identity scenarios          |

### **Example: Enable system-assigned identity**

Azure CLI:

```bash
az webapp identity assign \
  --resource-group rg-production \
  --name my-production-app
```

Retrieve the identity:

```bash
az webapp identity show \
  --resource-group rg-production \
  --name my-production-app
```

Assign the identity a Key Vault secrets-reading role:

```bash
az role assignment create \
  --assignee <PRINCIPAL_ID> \
  --role "Key Vault Secrets User" \
  --scope <KEY_VAULT_RESOURCE_ID>
```

### **Python example**

Install:

```bash
pip install azure-identity azure-keyvault-secrets
```

Application code:

```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

key_vault_url = "https://my-vault.vault.azure.net/"

credential = DefaultAzureCredential()

client = SecretClient(
    vault_url=key_vault_url,
    credential=credential
)

secret = client.get_secret("database-password")

print("Secret retrieved successfully")
```

Avoid printing the actual secret value in production logs.

### **Managed Identity vs Service Principal**

| Managed Identity                                       | Service Principal                                         |
| ------------------------------------------------------ | --------------------------------------------------------- |
| Azure-managed identity lifecycle                       | Application identity managed through Entra ID             |
| No client secret required for normal token acquisition | May use a secret or certificate, or federated credentials |
| Ideal for Azure-hosted workloads                       | Useful for automation and external workloads              |
| Credentials are managed by Azure                       | Credential lifecycle is your responsibility               |

**Interview example:** An Azure VM needs to access an Azure Storage Account. I would prefer Managed Identity with a narrowly scoped Storage Blob Data role rather than storing a storage account key inside the VM.

## **5. Azure Key Vault – Secrets, Keys and Certificates**

Azure Key Vault is a managed service used to securely store and control access to sensitive information.

[Day 7: Azure Identity Security — Key Vault, Managed Identity, and Secret Access | by Vinoth Subbiah | Medium](https://images.openai.com/static-rsc-4/RT2kCIfz6Robtq2bURrIH87TltabS1ViZxuEaok5GPTdT2vOIpo39ZmPnoAm4MEa7Ddpnfi0kwyT2bq1aJ2yLMreP30Mze-tj31kgO2hfocJm7Mmm9hCK0vFFUqS2MkKeuZqcwX86VcKeWRQ5tOM8tC0knKXafT6zEyp9bgOmRw?purpose=inline)

[medium.com](https://medium.com/%40vinoji2005/day-7-azure-identity-security-key-vault-managed-identity-and-secret-access-bf22b0baebbd?utm_source=chatgpt.com)

### **What can Key Vault store?**

| Object       | Example                                   |
| ------------ | ----------------------------------------- |
| Secrets      | Passwords, connection strings, API tokens |
| Keys         | Encryption and cryptographic keys         |
| Certificates | TLS/SSL certificates                      |

### **Example: Without Key Vault**

```python
DATABASE_PASSWORD = "MyPassword123"
```

This is dangerous because secrets can be exposed in:

- Git repositories
- Pipeline logs
- Application source code
- Configuration files
- Container images

### **Example: With Key Vault**

```plaintext
Application
     |
     v
Managed Identity
     |
     v
Microsoft Entra ID
     |
     v
Azure Key Vault
     |
     v
Database Password
```

The application retrieves the secret at runtime using its authorised identity.

### **Key Vault access models**

Azure Key Vault supports Azure RBAC and the vault access policy permission model.

For modern deployments, Azure RBAC is generally preferred because it provides centralised role-based access management.

Example roles:

- Key Vault Reader – Read metadata.
- Key Vault Secrets User – Read secret contents.
- Key Vault Secrets Officer – Manage secrets.
- Key Vault Administrator – Broad Key Vault data-plane permissions.

Be careful with broad roles: a Key Vault Administrator is not the same as a read-only secret consumer.

### **Key Vault network security**

You can restrict access through:

- Public network access configuration.
- Firewall and virtual network rules.
- Private Endpoint.
- Private DNS.
- Managed Identity and RBAC.

### **Soft Delete and Purge Protection**

| Feature          | Purpose                                                                   |
| ---------------- | ------------------------------------------------------------------------- |
| Soft Delete      | Allows recovery of deleted vault objects during the retention period      |
| Purge Protection | Prevents permanently purging deleted objects during the protection period |

These controls protect against accidental or malicious deletion.

Key Vault security guidance recommends separating vaults by application, region, and environment where appropriate.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **6. Network Security in Azure**

Network security controls which traffic is allowed to enter, leave, and move between Azure resources.

You have already studied NSG, ASG, Azure Firewall, Private Endpoint, and Hub-Spoke. Now understand how they work together as a security architecture.

### **6.1 Network Security Group (NSG)**

An NSG is a stateful network traffic filtering mechanism.

It controls inbound and outbound traffic using:

- Source IP address
- Source port
- Destination IP address
- Destination port
- Protocol

Example:

You have a backend VM that should accept traffic only from the frontend subnet.

```plaintext
Frontend Subnet
      |
      | TCP 8080
      v
Backend Subnet
      |
      v
Backend VM
```

Example NSG rules:

| Priority | Rule                  | Port | Action |
| -------- | --------------------- | ---- | ------ |
| 100      | Allow frontend subnet | 8080 | Allow  |
| 200      | Allow Azure Bastion   | 22   | Allow  |
| 300      | Deny internet inbound | Any  | Deny   |

Lower priority numbers are evaluated first.

**Important:** NSGs provide network-layer filtering. They do not perform deep application-layer inspection or user authentication.

### **6.2 Application Security Groups (ASG)**

ASGs logically group VM network interfaces based on application roles.

For example:

```plaintext
ASG-Frontend
    |
    +---- Frontend VM 1
    +---- Frontend VM 2

ASG-Backend
    |
    +---- Backend VM 1
    +---- Backend VM 2
```

You can create an NSG rule allowing traffic from `ASG-Frontend` to `ASG-Backend` without maintaining individual VM IP addresses.

### **6.3 Azure Firewall**

Azure Firewall is a centrally managed, stateful network security service.

It controls and inspects traffic flowing through your Azure network.

Typical use cases:

- Control outbound internet access.
- Restrict communication between network segments.
- Apply application and network rules.
- Use threat intelligence-based filtering.
- Centralise network security in a Hub-Spoke architecture.

[Implementing Azure Firewall - KodeKloud](https://images.openai.com/static-rsc-4/pRMs5eVfIFTj8m64v6jcmltVNszm5F67Qwv5thIt_Wfh0d8-WK8gcTz7L9WEBnrAPdTUcYrSmIbEQIyHBeCKCLUyNZlqUYfSPtV9YSttAEAMzKmpDvsZIVDKjuzNTkLDwiW9ylDNE-y8rislylKp_Ir-PAI3_BDKdJTIHj-HKWw?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/Microsoft-Azure-Security-Technologies-AZ-500/Perimeter-Security/Implementing-Azure-Firewall/page?utm_source=chatgpt.com)

Example:

```plaintext
                Internet
                    |
                    v
              Azure Firewall
                    |
             Hub Virtual Network
                    |
           +--------+--------+
           |                 |
       Spoke VNet 1      Spoke VNet 2
           |                 |
        Frontend          Backend
           |                 |
           +--------+--------+
                    |
                 Database
```

### **6.4 WAF – Web Application Firewall**

WAF protects web applications from HTTP-layer attacks.

Examples:

- SQL Injection
- Cross-Site Scripting (XSS)
- Malicious HTTP requests
- Common OWASP application-layer attacks

WAF can be associated with supported services such as:

- Azure Application Gateway WAF
- Azure Front Door WAF

**Difference between Azure Firewall and WAF:**

| Azure Firewall                          | WAF                                       |
| --------------------------------------- | ----------------------------------------- |
| Network security and traffic inspection | Web application security                  |
| Filters network and application traffic | Inspects HTTP/HTTPS requests              |
| Used for central network security       | Used to protect web applications          |
| Can control outbound traffic            | Protects web-facing application endpoints |

### **6.5 DDoS Protection**

Distributed Denial of Service (DDoS) attacks attempt to overwhelm an application or network with excessive traffic.

Azure DDoS Protection helps defend public IP resources against supported network-layer DDoS attacks.

Example:

```plaintext
Normal Users --------+
                     |
Malicious Traffic ---+----> Public Endpoint
                     |
                     v
              DDoS Protection
                     |
                     v
              Application
```

### **6.6 Private Endpoint and Private Link**

A Private Endpoint provides a private IP address in your VNet for accessing a supported Azure service.

Example:

Instead of accessing Azure SQL through its public endpoint, an application can access it through a Private Endpoint.

```plaintext
Application Subnet
       |
       v
Private Endpoint
       |
       v
Private IP Address
       |
       v
Azure SQL Database
```

Private Link keeps the service connectivity on the Microsoft backbone rather than exposing the service through its public endpoint.

However, Private Endpoint alone does not automatically disable public access. You should configure the target service's public network access and firewall settings appropriately.

### **6.7 Service Endpoint vs Private Endpoint**

| Service Endpoint                                                 | Private Endpoint                                       |
| ---------------------------------------------------------------- | ------------------------------------------------------ |
| Extends VNet identity to a supported Azure service               | Creates a private IP in your VNet                      |
| Uses the service's public endpoint                               | Uses a private endpoint                                |
| Traffic remains on Azure backbone                                | Private Link connectivity                              |
| No private IP for the service in your subnet                     | Private IP is assigned                                 |
| Supported service firewall can restrict access to selected VNets | Can support private access with public access disabled |

Microsoft's network security guidance covers NSGs, Private Link, Firewall, DDoS protection, and WAF as separate but complementary controls.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **7. Microsoft Defender for Cloud**

Important enterprise security service

Microsoft Defender for Cloud is a cloud security platform that helps organisations improve security posture and protect workloads.

It provides two major categories of capabilities:

1. Cloud Security Posture Management (CSPM).
2. Cloud Workload Protection Platform (CWPP).

### **7.1 CSPM – Cloud Security Posture Management**

CSPM identifies security misconfigurations and recommends improvements.

Example:

Your Storage Account allows public access.

Defender for Cloud can identify this as a security risk and recommend restricting public access.

Other examples:

- VM management ports exposed to the internet.
- Missing security configurations.
- Insecure storage settings.
- Unprotected workloads.
- Missing security controls.

### **7.2 CWPP – Cloud Workload Protection Platform**

CWPP protects running workloads against threats.

It provides workload-specific protection for supported:

- Virtual machines
- Containers
- Databases
- Storage
- App Services and other workloads

### **7.3 Defender for Cloud architecture**

[Microsoft Defender for Cloudの概要 - Microsoft Defender for Cloud | Microsoft Learn](https://images.openai.com/static-rsc-4/FHVEjX4X_5NgP_qCPt3qTngUuyCeTvv6fnpPkwLgywo4NGzbUeh8Ssm-Hm-5qbtuHRHSK3AWdV32LJ64-pXiTTjI-8ixrmv5-rIToxssk-4Ed5PVMOPLN4VYTIpWq80BiJiClfe8FIzyBD47Qvdyt4uj_5Zcd5PpjKtishRNFn8?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ja-jp/azure/defender-for-cloud/defender-for-cloud-introduction?utm_source=chatgpt.com)

```plaintext
Azure Subscription
        |
        v
Microsoft Defender for Cloud
        |
   +----+-----+
   |          |
   v          v
  CSPM       CWPP
   |          |
   v          v
Misconfig.  Threat Detection
   |          |
   v          v
Security    Workload
Recommendations Protection
   |          |
   +----+-----+
        |
        v
  Security Dashboard
```

### **7.4 Secure Score**

Secure Score helps you evaluate and improve your cloud security posture.

It aggregates security findings and recommendations into a score.

Example:

| Security recommendation           | Status    |
| --------------------------------- | --------- |
| Enable MFA for privileged users   | Unhealthy |
| Restrict public access to Storage | Healthy   |
| Secure management ports           | Unhealthy |
| Enable encryption                 | Healthy   |

Improving security recommendations can improve your score.

Do not treat a high Secure Score as proof that your environment is completely secure. It is an indicator of assessed security posture, not a guarantee against attacks.

### **7.5 Microsoft Cloud Security Benchmark (MCSB)**

MCSB provides security recommendations and controls for Azure and supported multicloud environments.

It covers areas such as:

- Identity management
- Network security
- Data protection
- Asset management
- Logging and threat detection
- Vulnerability management
- Incident response

Defender for Cloud includes foundational CSPM capabilities, with additional advanced features available through paid plans.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **8. Microsoft Sentinel – SIEM and SOAR**

Microsoft Sentinel is Microsoft's cloud-native security information and event management platform.

It helps security teams detect, investigate, hunt, and respond to security threats.

### **What is SIEM?**

SIEM stands for Security Information and Event Management.

It collects and analyses security-related events from multiple sources to detect suspicious activities.

Example sources:

- Microsoft Entra ID
- Azure Activity Logs
- Virtual Machines
- Firewalls
- Microsoft Defender
- Network security devices
- Third-party security tools

### **What is SOAR?**

SOAR stands for Security Orchestration, Automation and Response.

It helps automate security incident response.

Example:

If Sentinel detects suspicious sign-in activity, an automated playbook can:

1. Generate an incident.
2. Notify the security team.
3. Trigger an approval workflow.
4. Execute an authorised response, such as disabling a compromised account.

### **Sentinel architecture**

[Moving to Next-Gen SIEM with Microsoft Sentinel](https://images.openai.com/static-rsc-4/neBnBhyrSC-ujTeP1R40HBxdo6fXcxtDshu8dEcwl4sobawtrVY1b1tiWX3niio6WDyRN46rjPW4kiujp7uoLuGjI7BEJZE-ImcaRCxbnaRKJ7wnW05xn-0McqC83k8YidN_x4y8t49hv7hIcjjxqBkV8Jk8ZQirNtk1ai1xVt4?purpose=inline)

[microsoft.com](https://www.microsoft.com/insidetrack/blog/moving-to-next-generation-siem-at-microsoft-with-microsoft-azure-sentinel/?utm_source=chatgpt.com)

```plaintext
Security Data Sources
       |
       v
Data Connectors
       |
       v
Log Analytics / Sentinel
       |
       v
Analytics Rules
       |
       v
Security Incidents
       |
       v
Investigation
       |
       v
Automation Rules
       |
       v
Logic Apps Playbooks
       |
       v
Security Response
```

### **Defender for Cloud vs Sentinel**

| Defender for Cloud                                        | Microsoft Sentinel                                       |
| --------------------------------------------------------- | -------------------------------------------------------- |
| Focuses on cloud security posture and workload protection | Focuses on security event analysis and incident response |
| Identifies misconfigurations                              | Detects suspicious patterns across connected data        |
| Provides security recommendations                         | Provides incidents, hunting, and investigations          |
| Protects supported cloud workloads                        | Supports security operations across multiple platforms   |

**Easy way to remember:**

- Defender for Cloud identifies and helps protect cloud security weaknesses.
- Sentinel analyses security events and helps coordinate incident response.

Microsoft describes Sentinel as a cloud-native SIEM platform with threat detection, investigation, hunting, and response capabilities.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **9. Azure Policy – Enforcing Security Standards**

Azure Policy helps enforce organisational rules across Azure resources.

Example:

Your company wants to ensure that nobody can create a Storage Account with public network access enabled.

You can use Azure Policy to enforce this requirement.

### **Important Azure Policy concepts**

| Concept           | Meaning                                                     |
| ----------------- | ----------------------------------------------------------- |
| Policy Definition | Individual rule                                             |
| Initiative        | Collection of related policies                              |
| Assignment        | Applies a policy or initiative to a scope                   |
| Exemption         | Excludes a resource from a policy under approved conditions |
| Compliance        | Shows whether resources satisfy assigned policies           |
| Remediation       | Corrects supported non-compliant resources                  |

### **Azure Policy effects**

| Effect              | Purpose                                                        |
| ------------------- | -------------------------------------------------------------- |
| `Audit`             | Reports non-compliant resources                                |
| `Deny`              | Blocks non-compliant resource operations                       |
| `Append`            | Adds properties to supported requests                          |
| `Modify`            | Modifies supported resource properties                         |
| `DeployIfNotExists` | Deploys related resources when required conditions are not met |
| `AuditIfNotExists`  | Audits whether a related resource exists                       |

### **Example: Security governance**

```plaintext
Management Group
       |
       v
Azure Policy Initiative
       |
       +---- Allowed Locations
       |
       +---- Require HTTPS
       |
       +---- Restrict Public Access
       |
       +---- Require Diagnostic Settings
       |
       +---- Enforce Secure Configuration
       |
       v
Subscription / Resource Groups
       |
       v
Policy Evaluation
       |
       v
Compliant / Non-Compliant
```

### **Audit vs Deny**

Suppose you want to prevent public IP addresses on certain VM deployments.

- Audit: Allows deployment but reports the configuration as non-compliant.
- Deny: Blocks the deployment if it violates the policy.

**Best practice:** Start with Audit, understand the impact, and then introduce Deny after validating the policy.

Azure Policy supports policy definitions, initiatives, assignments, and remediation workflows.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **10. Data Security – Encryption at Rest and in Transit**

Data security is another important part of Azure security architecture.

### **10.1 Encryption at Rest**

Encryption at Rest protects stored data.

Examples:

- Azure Storage data
- Azure Managed Disks
- Azure SQL data
- Database backups

Azure Storage uses service-side encryption by default.

### **10.2 Encryption in Transit**

Encryption in Transit protects data while moving between systems.

Examples:

- HTTPS
- TLS
- Encrypted VPN connections
- Secure API communication

### **10.3 Encryption Key Management**

Azure provides two important key management approaches.

| Microsoft-managed keys                         | Customer-managed keys                           |
| ---------------------------------------------- | ----------------------------------------------- |
| Microsoft manages the encryption key lifecycle | Customer controls the key in supported services |
| Simpler to manage                              | Greater control over rotation and access        |
| Default for many Azure services                | Requires additional configuration               |
| Less operational overhead                      | More operational responsibility                 |

Customer-managed keys for supported services can be stored in Azure Key Vault or Managed HSM.

### **Example architecture**

```plaintext
Azure Storage Account
        |
        v
Customer-Managed Key
        |
        v
Azure Key Vault
        |
        v
Encryption / Decryption
```

Azure Storage uses encryption at rest, and customer-managed keys are available for supported configurations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **11. Azure DevOps Pipeline Security**

Highly relevant to your DevOps preparation

A CI/CD pipeline can become a security risk if attackers gain access to source code, service connections, credentials, or build agents.

You should secure the entire software delivery process.

### **11.1 Common CI/CD security risks**

| Risk                             | Example                                     |
| -------------------------------- | ------------------------------------------- |
| Hardcoded secrets                | Password stored in YAML                     |
| Excessive permissions            | Pipeline has subscription Owner access      |
| Unprotected branches             | Anyone can change production pipeline code  |
| Insecure agents                  | Compromised self-hosted build agent         |
| Dependency vulnerabilities       | Application uses vulnerable Python packages |
| Container vulnerabilities        | Docker image contains vulnerable packages   |
| Secret leakage                   | Password appears in pipeline logs           |
| Unrestricted service connections | Every pipeline can access production Azure  |

### **11.2 Secure Azure service connections**

In Azure DevOps, a service connection allows a pipeline to authenticate to Azure.

For example, your Terraform pipeline uses an Azure Resource Manager service connection to create infrastructure.

Recommended security practices:

1. Prefer Workload Identity Federation (WIF) over long-lived client secrets.
2. Assign only the permissions required by the pipeline.
3. Restrict the service connection to authorised pipelines.
4. Scope permissions to the required Resource Group or resources where possible.
5. Use approval checks for production deployments.
6. Review service connection usage regularly.

### **11.3 Workload Identity Federation**

WIF uses OpenID Connect (OIDC) to authenticate Azure DevOps pipelines to Microsoft Entra ID without maintaining a client secret.

```plaintext
Azure DevOps Pipeline
         |
         v
OIDC Token
         |
         v
Microsoft Entra ID
         |
         v
Federated Identity Validation
         |
         v
Azure Access Token
         |
         v
Azure Resources
```

This reduces the risk associated with storing and rotating service principal secrets.

### **11.4 Secure pipeline secrets using Key Vault**

Never store passwords directly in YAML.

Bad example:

```yaml
variables:
  DB_PASSWORD: "MyPassword123"
```

Better approach:

```plaintext
Azure DevOps Pipeline
         |
         v
Azure Key Vault
         |
         v
Retrieve Authorised Secret
         |
         v
Deploy Application
```

You can integrate Azure Key Vault with Azure DevOps through a Key Vault-linked variable group or a suitably configured pipeline task.

### **11.5 Secure branch and pipeline access**

For production repositories:

- Protect the `main` branch.
- Require pull requests.
- Require code reviews.
- Enable branch policies.
- Restrict pipeline permissions.
- Protect production environments with approvals and checks.
- Prevent unauthorised changes to deployment YAML.
- Limit repository access to the required teams.

### **11.6 Security scanning in CI/CD**

A secure DevOps pipeline should include several security checks.

| Tool / Check          | Purpose                                        |
| --------------------- | ---------------------------------------------- |
| TFLint                | Terraform linting                              |
| tfsec / Trivy         | Infrastructure configuration security scanning |
| Checkov               | Infrastructure as Code security scanning       |
| TruffleHog / Gitleaks | Secret detection                               |
| Bandit                | Python security analysis                       |
| pip-audit             | Python dependency vulnerability checking       |
| Trivy                 | Container image vulnerability scanning         |

Example pipeline flow:

```plaintext
Developer Push
      |
      v
Pull Request
      |
      v
Code Review
      |
      v
Security Scanning
      |
      +---- Secret Scan
      +---- SAST
      +---- Dependency Scan
      +---- Terraform Scan
      +---- Container Scan
      |
      v
Build and Test
      |
      v
Approval
      |
      v
Production Deployment
```

### **Example: Terraform security stage in Azure DevOps**

```yaml
stages:
- stage: Security
  jobs:
  - job: SecurityScan
    steps:
    - script: |
        terraform fmt -check -recursive
        terraform validate
      displayName: Terraform Validation

    - script: |
        trufflehog filesystem . --fail
      displayName: Secret Scanning

    - script: |
        tfsec .
      displayName: Terraform Security Scan
```

This is a simplified illustration. The tools must be installed or available on the build agent, and their versions should be pinned.

Microsoft recommends minimising service connection permissions, securing repository access, and using workload identity federation where possible.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **12. Container and Kubernetes Security**

If your application runs in Docker, ACR, Container Apps, or AKS, container security becomes important.

### **Container security areas**

1. Base image security.
2. Vulnerability scanning.
3. Image signing and provenance.
4. Non-root container execution.
5. Secrets management.
6. Network isolation.
7. Image access control.
8. Runtime monitoring.

### **Secure container image example**

Bad Dockerfile:

```dockerfile
FROM python:latest

COPY . /app

WORKDIR /app

RUN pip install -r requirements.txt

CMD ["python", "main.py"]
```

Potential problems:

- Floating `latest` tag.
- No controlled dependency versions.
- Application may run as root.
- Unnecessary files may enter the image.

Improved example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd --create-home appuser

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

USER appuser

CMD ["python", "main.py"]
```

For production, pin base image digests and dependency versions, use a multi-stage build where appropriate, and scan the final image.

### **AKS security**

| Security area  | Control                                           |
| -------------- | ------------------------------------------------- |
| Identity       | Microsoft Entra integration and workload identity |
| Secrets        | Azure Key Vault integration                       |
| Network        | Network Policies and private cluster options      |
| Image security | Trusted images and vulnerability scanning         |
| Access         | Kubernetes RBAC                                   |
| Runtime        | Workload protection and threat detection          |
| Governance     | Azure Policy for Kubernetes                       |

**Important:** Azure RBAC and Kubernetes RBAC are different permission systems. They can work together, but assigning one does not automatically provide every permission in the other.

## **13. Azure Security – Important service comparison**

This is a useful interview revision table.

| Service            | Primary responsibility                         |
| ------------------ | ---------------------------------------------- |
| Microsoft Entra ID | Identity and authentication                    |
| Azure RBAC         | Azure resource authorisation                   |
| Conditional Access | Context-based access policies                  |
| Managed Identity   | Passwordless Azure workload authentication     |
| Azure Key Vault    | Secrets, keys and certificates                 |
| NSG                | Network traffic filtering                      |
| ASG                | Logical grouping of VM network interfaces      |
| Azure Firewall     | Centralised network traffic inspection         |
| WAF                | Web application attack protection              |
| DDoS Protection    | Protection against DDoS attacks                |
| Private Link       | Private connectivity to services               |
| Defender for Cloud | Cloud security posture and workload protection |
| Microsoft Sentinel | SIEM and security incident response            |
| Azure Policy       | Governance and compliance enforcement          |
| Azure Monitor      | Operational monitoring and alerts              |

## **14. Terraform – Azure Security Implementation**

For Infrastructure as Code, these are useful security resources to learn.

| Terraform resource                        | Purpose                         |
| ----------------------------------------- | ------------------------------- |
| `azurerm_role_assignment`                 | Assign Azure RBAC roles         |
| `azurerm_user_assigned_identity`          | Create a user-assigned identity |
| `azurerm_key_vault`                       | Create Key Vault                |
| `azurerm_key_vault_secret`                | Create a Key Vault secret       |
| `azurerm_network_security_group`          | Create an NSG                   |
| `azurerm_network_security_rule`           | Configure NSG rules             |
| `azurerm_private_endpoint`                | Create a Private Endpoint       |
| `azurerm_firewall`                        | Create Azure Firewall           |
| `azurerm_web_application_firewall_policy` | Configure WAF policy            |
| `azurerm_policy_definition`               | Define an Azure Policy          |
| `azurerm_policy_assignment`               | Assign an Azure Policy          |

### **Example 1: User-assigned Managed Identity**

```hcl
resource "azurerm_user_assigned_identity" "app" {
  name                = "identity-production-app"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

### **Example 2: Assign Key Vault access**

```hcl
resource "azurerm_role_assignment" "keyvault_access" {
  scope                = azurerm_key_vault.kv.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}
```

This allows the identity to read secrets, subject to the role's permissions and Key Vault configuration.

### **Example 3: Create a Key Vault**

```hcl
resource "azurerm_key_vault" "kv" {
  name                = "kv-production-example"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  tenant_id           = data.azurerm_client_config.current.tenant_id
  sku_name            = "standard"

  enable_rbac_authorization = true
  soft_delete_retention_days = 90
  purge_protection_enabled   = true

  public_network_access_enabled = false
}
```

For this example, you must also configure a suitable Private Endpoint, Private DNS, and network path. Otherwise, the application may not be able to reach the vault.

### **Example 4: Create an NSG**

```hcl
resource "azurerm_network_security_group" "backend" {
  name                = "nsg-backend"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  security_rule {
    name                       = "Allow-Frontend-8080"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "8080"
    source_address_prefix      = "10.0.1.0/24"
    destination_address_prefix = "*"
  }
}
```

### **Terraform security best practices**

- Never hardcode credentials in `.tf` files.
- Use WIF or managed identity for Terraform authentication where supported.
- Protect remote state with appropriate access controls.
- Restrict who can read or modify state.
- Avoid storing secret values in Terraform outputs.
- Use separate environments and state files.
- Scan Terraform code before deployment.
- Use policy enforcement to prevent insecure resources.

## **15. Azure CLI – Important Security Commands**

### **1. Show current Azure account**

```bash
az account show
```

### **2. List role assignments**

```bash
az role assignment list \
  --scope <RESOURCE_ID> \
  --output table
```

### **3. Assign Reader role**

```bash
az role assignment create \
  --assignee <USER_OBJECT_ID> \
  --role Reader \
  --scope <RESOURCE_GROUP_ID>
```

### **4. Create a Managed Identity**

```bash
az identity create \
  --name app-identity \
  --resource-group rg-production
```

### **5. Create a Key Vault**

```bash
az keyvault create \
  --name my-production-vault \
  --resource-group rg-production \
  --location centralindia \
  --enable-rbac-authorization true \
  --enable-purge-protection true
```

### **6. Add a secret**

```bash
az keyvault secret set \
  --vault-name my-production-vault \
  --name database-password \
  --value "example-secret"
```

Use a secure input method for real credentials; do not put actual production secrets in shell history or scripts.

### **7. List Key Vault secrets**

```bash
az keyvault secret list \
  --vault-name my-production-vault \
  --output table
```

### **8. Show Defender for Cloud status**

```bash
az security pricing list \
  --output table
```

### **9. List Azure Policy assignments**

```bash
az policy assignment list \
  --output table
```

### **10. Check NSG rules**

```bash
az network nsg rule list \
  --resource-group rg-production \
  --nsg-name nsg-backend \
  --output table
```

## **16. Production security best practices**

Use this checklist when designing enterprise Azure environments.

### **Identity security**

- Enable MFA for privileged users.
- Use Conditional Access policies.
- Follow least-privilege access.
- Avoid assigning Owner at subscription level unnecessarily.
- Prefer Managed Identity for Azure workloads.
- Use Privileged Identity Management (PIM) for eligible privileged roles.
- Regularly review inactive users and role assignments.

### **Network security**

- Use NSGs to restrict network traffic.
- Use Azure Firewall for centralised traffic inspection where required.
- Use WAF for public-facing web applications.
- Use DDoS Protection for appropriate public IP workloads.
- Prefer Private Endpoints for supported private PaaS connectivity.
- Disable public access where it is not required.
- Use network segmentation and Hub-Spoke architecture.

### **Data security**

- Enable encryption at rest.
- Enforce HTTPS/TLS.
- Store credentials in Key Vault.
- Enable Key Vault soft delete and purge protection.
- Restrict storage account access.
- Use customer-managed keys when business or compliance requirements demand them.
- Protect backups against unauthorised deletion.

### **DevOps security**

- Scan source code.
- Scan Terraform files.
- Scan container images.
- Detect hardcoded secrets.
- Use WIF for Azure DevOps service connections.
- Protect production branches.
- Configure deployment approvals.
- Restrict self-hosted agent permissions.
- Avoid exposing secrets in pipeline logs.

### **Monitoring and governance**

- Enable Defender for Cloud.
- Review security recommendations.
- Configure Azure Policy.
- Enable relevant diagnostic settings.
- Monitor Azure Activity Logs.
- Configure alerts for suspicious activities.
- Use Microsoft Sentinel where centralised SIEM is required.
- Regularly review security posture.

## **17. Real-world production security scenarios**

These are useful for explaining how you would apply Azure security in an interview.

### **Scenario 1: Developer needs access to a production VM**

**Requirement:** Developer needs to view VM details but must not modify it.

Solution:

- Assign Reader role at the appropriate scope.
- Avoid Contributor or Owner.
- Use controlled administrative access such as Azure Bastion if VM login is required separately.

### **Scenario 2: App Service needs a database password**

**Problem:** Application configuration contains a hardcoded SQL password.

Solution:

1. Store the password in Azure Key Vault.
2. Enable Managed Identity on App Service.
3. Assign Key Vault Secrets User to that identity.
4. Configure secure application access to the secret.
5. Rotate credentials according to policy.

### **Scenario 3: Production database must not be accessible publicly**

Solution:

1. Create a Private Endpoint for the database.
2. Configure Private DNS.
3. Connect the application through the private network.
4. Disable public network access where supported.
5. Verify connectivity from the application subnet.

### **Scenario 4: Terraform pipeline has excessive permissions**

**Problem:** The Azure DevOps service connection has Owner access at subscription level.

Solution:

- Create a dedicated pipeline identity.
- Use WIF.
- Assign only required roles.
- Restrict the service connection to authorised pipelines.
- Use separate identities or permissions for different environments.
- Protect production deployment through approvals.

### **Scenario 5: Storage Account is publicly exposed**

Solution:

1. Review public network access.
2. Check firewall and network rules.
3. Use Private Endpoint where required.
4. Restrict anonymous blob access.
5. Apply Azure Policy to prevent insecure configurations.
6. Monitor access logs.

### **Scenario 6: Attacker compromises an administrator account**

Solution:

- Enforce MFA and Conditional Access.
- Use PIM and just-in-time privileged access.
- Review sign-in logs and audit events.
- Revoke compromised sessions and credentials.
- Investigate suspicious activities using Defender and Sentinel.
- Review privileged role assignments.
- Rotate affected credentials and validate recovery controls.

### **Scenario 7: Developer commits an API key to Git**

Solution:

1. Detect the secret using TruffleHog or Gitleaks.
2. Revoke or rotate the exposed credential immediately.
3. Remove the secret from the source and history where appropriate.
4. Store the replacement in Key Vault.
5. Update the application to use Managed Identity or secure secret retrieval.
6. Add secret scanning to the CI pipeline.

**Important:** Deleting a secret from the latest Git commit does not guarantee that it is removed from Git history or previous clones.

## **18. Azure Security interview questions**

**Q1. What is Azure Security?**

Azure Security is the combination of identity, network, infrastructure, application, and data protection controls used to protect Azure environments.

**Q2. What is the CIA Triad?**

Confidentiality, Integrity, and Availability.

**Q3. What is Defence in Depth?**

Using multiple security layers so that one compromised control does not expose the entire environment.

**Q4. What is Zero Trust?**

A security model based on verifying explicitly, using least privilege, and assuming breach.

**Q5. What is the difference between Authentication and Authorization?**

Authentication verifies identity; authorization determines what that identity is allowed to do.

**Q6. What is Microsoft Entra ID?**

A cloud-based identity and access management service.

**Q7. What is Azure RBAC?**

Role-Based Access Control manages permissions to Azure resources.

**Q8. What is the difference between Owner and Contributor?**

Owner can manage resources and assign access. Contributor can manage resources but cannot assign Azure RBAC roles.

**Q9. What is Managed Identity?**

An Entra-backed identity managed by Azure that allows supported workloads to authenticate without storing credentials.

**Q10. What is the difference between System-Assigned and User-Assigned Managed Identity?**

System-assigned identity is tied to a resource's lifecycle. User-assigned identity is independent and can be reused by multiple supported resources.

**Q11. What is a Service Principal?**

An application identity in Microsoft Entra ID used to authenticate applications and automation.

**Q12. What is Azure Key Vault?**

A managed service for securely storing secrets, cryptographic keys, and certificates.

**Q13. What is the difference between Key Vault and Managed Identity?**

Key Vault stores secrets, keys, and certificates. Managed Identity provides an identity for authentication to supported services.

**Q14. What is the difference between NSG and Azure Firewall?**

NSG provides subnet/NIC-level stateful traffic filtering. Azure Firewall provides centrally managed network traffic inspection and filtering.

**Q15. What is WAF?**

A Web Application Firewall protects web applications against HTTP-layer attacks such as SQL injection and cross-site scripting.

**Q16. What is Defender for Cloud?**

A cloud security platform that provides security posture management and workload protection.

**Q17. What is Secure Score?**

A measurement that helps assess and improve the security posture based on security findings and recommendations.

**Q18. What is Microsoft Sentinel?**

A cloud-native SIEM platform used for threat detection, investigation, hunting, and security response.

**Q19. What is Azure Policy?**

A governance service that evaluates and enforces organisational rules for Azure resources.

**Q20. What is the difference between Audit and Deny in Azure Policy?**

Audit identifies non-compliant configurations. Deny blocks operations that violate the assigned policy.

**Q21. What is the difference between Encryption at Rest and Encryption in Transit?**

At Rest protects stored data; In Transit protects data moving between systems.

**Q22. What is Workload Identity Federation?**

It uses federated identity and OIDC tokens to authenticate workloads to Microsoft Entra ID without long-lived client secrets.

**Q23. How do you secure an Azure DevOps pipeline?**

Use WIF, least-privilege service connections, secure agents, branch protection, secret scanning, dependency scanning, and deployment approvals.

**Q24. How do you secure an Azure Storage Account?**

Use appropriate network restrictions, Private Endpoints where required, RBAC, encryption, secure transfer, and monitoring.

**Q25. How do you design a secure Azure production environment?**

I would use Entra ID and RBAC for identity, Managed Identity for workloads, Key Vault for secrets, NSGs and Firewall for network security, Private Endpoints for private connectivity, Defender for Cloud for posture management, Sentinel for security operations, and Azure Policy for governance.

## **19. Practical hands-on project – Secure an Azure production application**

Recommended security lab

Build a production-style secure architecture using the services you have already studied.

[Stratégies d’architecture pour la mise en réseau et la connectivité - Microsoft Azure Well-Architected Framework | Microsoft Learn](https://images.openai.com/static-rsc-4/jN5kSvY0pcxoRuwCHBh2E-o2OJehlCzgD2fsF7rKMR6m8qCZeaex6xlnYMGUpKyD6dNISjltlm4rxcZHPQwlb_3pTbJ1j3wRIQl5MF54ryVMFoBxBiPVJa5BNDg4qLGeHLP1cST7PTAQLQDhU9L9IPMubGBdfUm3jQBIm4KHiSo?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/fr-fr/azure/well-architected/security/networking?utm_source=chatgpt.com)

### **Architecture**

```plaintext
                  Internet
                     |
                     v
              Azure Front Door
                     |
                     v
            Application Gateway
                  (WAF)
                     |
                     v
                Azure Firewall
                     |
                     v
              Hub-Spoke Network
                     |
          +----------+----------+
          |                     |
      Frontend Subnet       Backend Subnet
          |                     |
       App Service            API
          |                     |
          +----------+----------+
                     |
                     v
              Private Endpoint
                     |
          +----------+----------+
          |                     |
      Azure SQL             Key Vault
          |                     |
          +----------+----------+
                     |
                Managed Identity
                     |
                     v
              Microsoft Entra ID

Security Monitoring:
Defender for Cloud + Azure Monitor + Sentinel

Governance:
Azure Policy + Azure RBAC
```

### **Hands-on checklist**

**Identity**

- Create a user-assigned Managed Identity.
- Assign Reader and Contributor roles at appropriate scopes.
- Understand role inheritance.
- Configure an application to authenticate using Managed Identity.

**Key Vault**

- Create a Key Vault.
- Enable RBAC authorization.
- Enable soft delete and purge protection.
- Store an application secret.
- Access the secret using Managed Identity.

**Network**

- Create an NSG.
- Configure inbound and outbound rules.
- Create a Private Endpoint for Key Vault.
- Configure Private DNS.
- Restrict public access where appropriate.

**Governance**

- Create an Azure Policy definition.
- Assign an Audit policy.
- Test a Deny policy in a non-production environment.
- Review compliance results.

**Security monitoring**

- Enable Defender for Cloud.
- Review security recommendations.
- Check Secure Score.
- Configure security-related alerts.
- Explore Microsoft Sentinel.

**DevOps**

- Configure an Azure DevOps WIF service connection.
- Restrict its permissions.
- Integrate Key Vault into the pipeline.
- Add TruffleHog or Gitleaks.
- Add Terraform security scanning.
- Protect the production branch.

## **20. Quick revision cheat sheet**

| Topic                 | Key concept                                       |
| --------------------- | ------------------------------------------------- |
| CIA Triad             | Confidentiality, Integrity, Availability          |
| Zero Trust            | Verify explicitly, least privilege, assume breach |
| Entra ID              | Identity management                               |
| MFA                   | Additional authentication                         |
| Conditional Access    | Context-based access control                      |
| Azure RBAC            | Resource permissions                              |
| Managed Identity      | Passwordless workload identity                    |
| Service Principal     | Application identity                              |
| Key Vault             | Secrets, keys, certificates                       |
| NSG                   | Network filtering                                 |
| ASG                   | Logical network grouping                          |
| Azure Firewall        | Central network inspection                        |
| WAF                   | Web application protection                        |
| DDoS Protection       | DDoS mitigation                                   |
| Private Endpoint      | Private service connectivity                      |
| Defender for Cloud    | Security posture and workload protection          |
| Sentinel              | SIEM and security response                        |
| Azure Policy          | Governance and compliance                         |
| Encryption at Rest    | Protect stored data                               |
| Encryption in Transit | Protect moving data                               |
| WIF                   | Secretless pipeline authentication                |

## **21. Official Microsoft documentation**

Keep these references in your Markdown learning repository.

**Identity and access management**

[Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/identity/?utm_source=chatgpt.com)[Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview?utm_source=chatgpt.com)[Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview?utm_source=chatgpt.com)[Managed Identities overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview?utm_source=chatgpt.com)

**Data and network security**

[Azure Key Vault overview](https://learn.microsoft.com/en-us/azure/key-vault/general/overview?utm_source=chatgpt.com)[Azure network security overview](https://learn.microsoft.com/en-us/%20azure/security/fundamentals/network-overview?utm_source=chatgpt.com)[Firewall, WAF and DDoS protection](https://learn.microsoft.com/en-us/azure/networking/security/network-security?toc=%2Fazure%2Fweb-application-firewall%2Ftoc.json\&utm_source=chatgpt.com)[Azure Storage encryption](https://learn.microsoft.com/en-us/azure/storage/common/storage-service-encryption?utm_source=chatgpt.com)

**Security posture and governance**

[Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction?utm_source=chatgpt.com)[Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview?utm_source=chatgpt.com)[Microsoft Sentinel overview](https://learn.microsoft.com/azure/sentinel/sentinel-overview?utm_source=chatgpt.com)[Zero Trust security in Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/zero-trust?utm_source=chatgpt.com)

**DevOps security**

[Secure Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/overview?utm_source=chatgpt.com)[Secure agents, projects and containers](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/infrastructure?view=azure-devops\&utm_source=chatgpt.com)[Secure repository access](https://learn.microsoft.com/en-us/azure/devops/pipelines/security/secure-access-to-repos?utm_source=chatgpt.com)

## **22. Recommended next topic in your Azure DevOps learning sequence**

After Azure Security, I recommend:

1. Azure governance – Management Groups, subscriptions, RBAC, Policy, Blueprints history and Landing Zones.
2. Azure Cost Management – budgets, alerts, reservations and cost optimisation.
3. Azure API Management – API gateways, authentication, policies and rate limiting.
4. Azure networking advanced – DNS, Private Link, VPN, ExpressRoute and hybrid connectivity.
5. End-to-end Azure production architecture – combine security, monitoring, backup, networking and CI/CD.

**My recommendation:** Practise these four concepts first: Azure RBAC, Managed Identity, Key Vault, and Workload Identity Federation. They are especially important for real-world Azure DevOps and Terraform interviews.