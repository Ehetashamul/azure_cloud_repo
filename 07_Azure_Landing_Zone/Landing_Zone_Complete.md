I'll convert your **Azure draw\.io learning diagram** into structured study notes, keeping the concepts, examples, architecture, and production interview scenarios from your diagram.

I'll organize the notes topic-wise so you can use them for:

- Azure DevOps and Cloud revision.
- Understanding Azure infrastructure.
- Production-level troubleshooting.
- Technical interview preparation.

# **Azure Cloud – Complete Learning Notes**

Source: Azuregrouplearing_2_Nov.drawio

## **1. Azure account and resource hierarchy**

Azure resources are organized into four main levels:

**Management Group**

Organizes multiple subscriptions

**Subscription**

Billing, quotas and resource management

**Resource Group**

Logical container for related resources

**Resources**

VM, VNet, Storage, Key Vault, etc.

### **Definitions**

1. **Management Group:** Highest governance level for organizing multiple subscriptions and applying common policies and RBAC permissions.
2. **Subscription:** Logical container for billing, access control, resource management and service quotas.
3. **Resource Group:** Container for related resources belonging to an application, environment or workload.
4. **Resources:** Actual Azure services such as Virtual Machines, Storage Accounts and Virtual Networks.

**Example structure:**

```plaintext
Tenant Root Group
   |
   ├── Management Group: Platform
   ├── Management Group: Security
   ├── Management Group: Identity
   ├── Management Group: Connectivity
   └── Management Group: Management
          |
          ├── Dev Subscription
          ├── UAT Subscription
          └── Production Subscription
                 |
                 └── Resource Groups
                        |
                        └── Azure Resources
```

## **2. Azure Landing Zone**

**Definition:** An Azure Landing Zone is a pre-configured cloud environment that provides a secure, scalable, governed and compliant foundation before deploying workloads or applications.

It includes networking, identity, security, governance, policies and cost optimization.

### **Main pillars**

| Pillar            | Purpose                                |
| ----------------- | -------------------------------------- |
| Hierarchy         | Management groups and subscriptions    |
| Identity and IAM  | Entra ID, RBAC and managed identities  |
| Networking        | VNet, Firewall, VPN and ExpressRoute   |
| Security          | Defender for Cloud and Sentinel        |
| Monitoring        | Log Analytics, alerts and dashboards   |
| DR and Backup     | Business continuity and recovery       |
| Cost optimization | Monitor and control cloud spending     |
| Governance        | Policies and compliance                |
| Compute/workloads | Deploy applications and infrastructure |

### **Hub-and-spoke architecture**

[GitHub - BaldbullTech/002-HubSpokeTopology: Sample code to build hub-spoke network in Azure · GitHub](https://images.openai.com/static-rsc-4/ogh4lgGYBet00O-YuOzQfeitG_zm-idgxvBf9dXvmfle495DLOQ5xi0W_KfuE6xMu5_6ELUvwuWxz3R7NzCkSw3UC8hkjVkIURE2BAOCts5EWxoF5QHiW_GjqtCSrdk_1p4ESwGWcp4z_MztbNavP83v91t6miEILAWxA58RRtU?purpose=inline)

[github.com](https://github.com/BaldbullTech/002-HubSpokeTopology?utm_source=chatgpt.com)

- **Hub VNet:** Centralized shared services and connectivity.
- **Spoke VNet 1:** Application, Web and Database subnets.
- **Spoke VNet 2:** Another application or workload environment.
- **VNet Peering:** Connects hub and spoke networks.
- **Azure Firewall:** Central traffic inspection.
- **Bastion:** Secure VM access without exposing VM public IPs.
- **VPN Gateway:** Site-to-site connectivity.
- **ExpressRoute:** Private connectivity between on-premises infrastructure and Azure.

## **3. Microsoft Entra ID and Identity Management**

Microsoft Entra ID handles identity and authentication.

### **Important components**

| Component         | Meaning                                         |
| ----------------- | ----------------------------------------------- |
| Users             | Individual identities                           |
| Groups            | Collection of users                             |
| Service Principal | Application identity in a tenant                |
| App Registration  | Application identity/configuration registration |
| Managed Identity  | Azure-managed identity for resources            |
| MFA               | Multi-factor authentication                     |
| PIM               | Privileged Identity Management                  |

### **Authentication vs Authorization**

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to access?

Example:

```plaintext
User
  |
  v
Microsoft Entra ID
  |
  | Authentication
  v
Identity Verified
  |
  | Access Token
  v
Azure RBAC
  |
  | Role Assignment Check
  v
Azure Resource
```

### **4. RBAC – Role-Based Access Control**

RBAC determines who can access which Azure resource and what actions they can perform.

Remember the three main components:

- **Who:** User, Group or Service Principal.
- **What:** Role.
- **Where:** Scope.

### **Azure RBAC scopes**

1. Management Group
2. Subscription
3. Resource Group
4. Resource

### **Types of roles**

| Role        | Permission                                                |
| ----------- | --------------------------------------------------------- |
| Owner       | Full access, including assigning roles                    |
| Contributor | Create and manage resources, but cannot assign RBAC roles |
| Reader      | View resources only                                       |
| Custom Role | Permissions defined according to requirements             |

### **Practical scenarios**

**Scenario 1:** A new developer needs permission to create VMs in Dev RG.

- Role: Contributor
- Scope: Dev Resource Group

**Scenario 2:** A user needs read-only access to billing-related resources.

- Role: Reader
- Scope: Appropriate billing or management scope, depending on the billing permissions required.

**Scenario 3:** Ten new employees join the company.

- Create an Entra ID security group.
- Add the ten users.
- Assign the Reader role to the group.
- Assign the role at the required scope.

This makes onboarding and offboarding easier.

### **RBAC vs Conditional RBAC**

| Normal RBAC          | Conditional RBAC                                                             |
| -------------------- | ---------------------------------------------------------------------------- |
| Assigns a role       | Assigns a role with conditions                                               |
| Broad permissions    | More granular permissions                                                    |
| Easier configuration | Advanced configuration                                                       |
| Example: Contributor | Example: Contributor with conditions restricting eligible storage operations |

### **Managed Identity**

Managed Identity allows Azure resources to authenticate to other Azure services without storing usernames, passwords or client secrets.

Two types:

**System-assigned Managed Identity**

- Created automatically by Azure.
- Attached to one Azure resource.
- Deleted when the associated resource is deleted.
- Has an independent identity lifecycle tied to that resource.

**User-assigned Managed Identity**

- Created as a separate Azure resource.
- Can be attached to multiple resources.
- Remains available when an associated resource is deleted.
- Useful when several services need the same identity.

Example:

```plaintext
User Assigned Managed Identity
          |
     -------------
     |     |     |
    VM   AKS  App Service
```

### **Service Principal**

Used to allow external applications and automation tools to authenticate with Azure.

Examples:

- GitHub Actions
- Azure DevOps
- Terraform

Important identifiers:

- Client ID
- Tenant ID
- Client Secret (when using secret-based authentication)

### **PIM – Privileged Identity Management**

PIM provides temporary, controlled access to privileged roles.

Example:

- User needs Owner access for a specific task.
- User requests activation.
- Approval/MFA may be required.
- Access is automatically removed after the activation period expires.

### **Identity security best practices**

1. Follow least privilege.
2. Assign roles to groups wherever possible.
3. Use PIM for privileged roles.
4. Enable MFA.
5. Avoid permanent Owner access.
6. Review access regularly.
7. Use managed identities instead of stored credentials where possible.

## **5. Azure Networking**

[Azure Private Link in Hub-and-Spoke | Network Topology](https://images.openai.com/static-rsc-4/RCUDhXPLEg8bl6m24UqxCOk2RgaAPsFFgwNUE2kEjz0k3ajQ3rKQxJN5L98h3XpiyGQvZ4qWaQAxQs1-CpreGgPZnXSylx4bKGxUKgzKWB3I2ezngUcGB3OZLwOifEbnsADaX20YZBBjCHCN_JC2CDpOhP7bYm8-A0IuYQTCzL8?purpose=inline)

[alifconsulting.com](https://www.alifconsulting.com/post/azure-private-link-hub-spoke-network?utm_source=chatgpt.com)

### **Virtual Network (VNet)**

A VNet is a logically isolated network in Azure where Azure resources communicate securely.

Example:

```plaintext
VNet: 10.0.0.0/16
     |
     ├── Web Subnet: 10.0.1.0/24
     ├── App Subnet: 10.0.2.0/24
     └── DB Subnet:  10.0.3.0/24
```

Important points from your diagram:

- A VNet is associated with a particular Azure region.
- It can contain multiple address spaces.
- Additional address spaces can be added later, subject to address overlap and configuration constraints.
- VNets can be connected through peering.
- Address ranges should not overlap when connectivity between networks is required.

### **Subnet**

A subnet divides a VNet into smaller network segments.

Example:

- Web subnet: Web servers.
- App subnet: Application servers.
- DB subnet: Database servers.

**Azure reserved IP addresses:** Azure reserves five IP addresses in each subnet. For a `/24` subnet containing 256 total addresses, 251 are available for allocation.

### **Five fixed Azure subnet names**

Your diagram identifies these special subnet names:

| Subnet                        | Purpose                                           |
| ----------------------------- | ------------------------------------------------- |
| AzureBastionSubnet            | Azure Bastion                                     |
| AzureFirewallSubnet           | Azure Firewall                                    |
| AzureFirewallManagementSubnet | Firewall management / forced tunnelling scenarios |
| RouteServerSubnet             | Azure Route Server                                |
| GatewaySubnet                 | Virtual Network Gateway                           |

These are reserved names required for their respective services.

### **VNet Peering**

Connects two VNets using the Azure backbone network.

Types:

- Regional VNet Peering: VNets in the same region.
- Global VNet Peering: VNets in different regions.

Important: Peering does not automatically provide transitive routing between all connected networks.

### **ExpressRoute vs VPN Gateway**

| ExpressRoute                                                             | VPN Gateway                                 |
| ------------------------------------------------------------------------ | ------------------------------------------- |
| Private connectivity                                                     | Encrypted VPN connectivity                  |
| Uses an ExpressRoute circuit                                             | Uses VPN tunnels                            |
| Suitable for enterprise connectivity                                     | Suitable for site-to-site connectivity      |
| Does not traverse the public internet as a normal public VPN tunnel does | Internet-based VPN uses the public internet |

### **NSG – Network Security Group**

NSG filters inbound and outbound network traffic using security rules.

It operates at Layer 3 and Layer 4.

NSG can be associated with:

- Subnet
- Network Interface (NIC)

### **NSG rule properties**

| Property    | Example    |
| ----------- | ---------- |
| Priority    | 100        |
| Source      | Internet   |
| Destination | Web subnet |
| Port        | 443        |
| Protocol    | TCP        |
| Action      | Allow      |

**Priority rule:** Lower priority number is evaluated first.

For example:

| Rule   | Priority | Port | Action |
| ------ | -------- | ---- | ------ |
| Rule 1 | 100      | 80   | Allow  |
| Rule 2 | 150      | 80   | Deny   |

The first matching rule takes precedence. Therefore, the traffic is allowed.

Important interview points:

- NSG can be attached to subnet and NIC.
- If the same traffic is evaluated by both subnet and NIC NSGs, it must be allowed by both.
- NSG has default security rules.
- Default rules cannot be deleted, but higher-priority custom rules can override them.
- Inbound and outbound traffic are evaluated separately.

### **Application Security Group (ASG)**

ASG allows you to group VMs based on application roles instead of repeatedly specifying IP addresses in NSG rules.

Example:

```plaintext
Web-ASG
   |
   ├── Web VM1
   └── Web VM2

DB-ASG
   |
   └── Database VM

NSG Rule:
Web-ASG → DB-ASG → TCP 1433 → Allow
```

### **UDR – User Defined Route**

UDR allows you to control how network traffic is routed.

Azure has default system routes. Custom routes can override applicable system routes.

Example:

```plaintext
VM
 |
Subnet
 |
Route Table
 |
Next Hop: Azure Firewall
 |
Internet
```

**Important:** Route tables are associated with subnets, not directly with VMs or NICs.

### **Private Endpoint vs Service Endpoint**

| Private Endpoint                                | Service Endpoint                                       |
| ----------------------------------------------- | ------------------------------------------------------ |
| Uses a private IP in your VNet                  | Uses the service's public endpoint                     |
| Private Link connectivity                       | Extends VNet identity to the service                   |
| Traffic uses Azure backbone                     | Traffic reaches the service over Azure network routing |
| Supports private access from connected networks | Does not provide private IP access to the service      |
| Useful for private access to PaaS               | Useful for restricting PaaS access to selected VNets   |

Examples of services:

- Azure Storage
- Azure Key Vault
- Azure SQL Database

### **VNet Integration**

Used by Azure App Service to access resources inside a VNet.

Example:

```plaintext
App Service
    |
VNet Integration
    |
VNet
    |
Private Database
```

Remember:

- VNet Integration is for outbound connectivity from App Service into the VNet.
- Private Endpoint provides private inbound connectivity to an App Service.

## **6. Azure Firewall**

[Introducing XFF header for Azure Firewall: Gain crucial insights to help stay secure | Microsoft Community Hub](https://images.openai.com/static-rsc-4/bWzaRDgmcxSgulBGdKznMOLeHYwRQX7divBUUjVHm-T_uCE8vWbJCIdIa-vS4trPFzTWX9pVrjWGgKw0kFrxoghA5WZ3kNL-DwplQ_DNSXzmDDVs6CI-LyG4Q_c3DTmn255dn3HJFbKhGXnCdUj0OgJXfFRWrc4q7-r_wwvQUHw?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/introducing-xff-header-for-azure-firewall-gain-crucial-insights-to-help-stay-sec/4405498?utm_source=chatgpt.com)

Azure Firewall is a managed, centralized network security service used to control and inspect network traffic.

### **Main features**

- Centralized traffic filtering.
- Network and application rules.
- DNAT and SNAT.
- Threat Intelligence.
- Hub-and-spoke integration.
- Logging and monitoring.

### **Three types of Firewall rules**

| Rule             | Purpose                         | Example                 |
| ---------------- | ------------------------------- | ----------------------- |
| Network Rule     | IP, port and protocol filtering | Allow TCP 1433          |
| Application Rule | FQDN/HTTP/HTTPS filtering       | Allow google.com        |
| DNAT Rule        | Inbound traffic translation     | Public IP to private VM |

### **Stateful vs Stateless Firewall**

| Stateful                                                  | Stateless                                  |
| --------------------------------------------------------- | ------------------------------------------ |
| Tracks connection state                                   | Does not track connection state            |
| Understands established sessions                          | Evaluates packets independently            |
| Automatically handles return traffic for allowed sessions | Requires rules for both directions         |
| Azure Firewall is stateful                                | Basic packet-filtering ACLs are an example |

### **DNAT vs SNAT**

**DNAT – Destination Network Address Translation**

Used when external users need to access an internal resource.

```plaintext
Internet
   |
Public IP
   |
Azure Firewall (DNAT)
   |
Private IP
   |
Internal VM
```

Example: A user accesses a public IP, and Firewall forwards traffic to a private VM.

**SNAT – Source Network Address Translation**

Used when internal resources access the internet.

```plaintext
VM (Private IP)
     |
Azure Firewall
     |
SNAT
     |
Internet
```

The source address is translated to an outbound address.

### **Why use NAT Gateway when Azure Firewall supports SNAT?**

- NAT Gateway provides dedicated, scalable outbound internet connectivity.
- Provides predictable static outbound IP addresses.
- Offers high outbound SNAT port scalability.
- Azure Firewall provides centralized inspection and security policies.

They solve different problems and can be used together.

### **Forced Tunnelling**

Forced tunnelling routes internet-bound traffic through a designated network path, such as an on-premises security appliance or firewall.

### **Troubleshooting scenarios**

**Scenario 1: Firewall is deployed, but traffic bypasses it.**

Check:

1. Route table configuration.
2. UDR association with the correct subnet.
3. Next-hop type.
4. NSG rules.
5. Firewall rules.

**Scenario 2: VM cannot access the internet.**

Check:

1. NIC-level NSG.
2. Subnet-level NSG.
3. UDR.
4. Firewall network/application rules.
5. DNS resolution.
6. Firewall logs.

**Scenario 3: Firewall logs are empty.**

Check:

- Diagnostic settings.
- Log Analytics workspace configuration.
- Whether traffic is reaching the firewall.
- Correct workspace and logging categories.

**Scenario 4: No VM should have a public IP, but all VMs need internet access.**

Use NAT Gateway or Azure Firewall for outbound connectivity, depending on whether centralized traffic inspection is required.

## **7. Azure Load Balancer**

[🚀 Automated Azure Load Balancer Deployment using Terraform Recently implemented a modular and dynamic Azure Load Balancer setup using Terraform, integrating advanced IaC concepts like dynamic… | Ashwani Kumar Shahi](https://images.openai.com/static-rsc-4/Soie994XYsUQmpWVNRnJ_FiWu5DAxpE90vjMSXoJeeY6WW_zKTCNpMjhIWQLj6yc-UM_2ANr3T0GIhaVhy_PiyKg5ZZiI7ei-9g_QLQH_B8us_NfPZ4_IUTIZg9aInn9QdTBWP1dwwxXv2UmEfkM36y4pXP5-lFBNOMtQt4UBS0?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/ashwani-kumar-shahi-198281361_automated-azure-load-balancer-deployment-activity-7394772201545187328-3ORz?utm_source=chatgpt.com)

Azure Load Balancer distributes network traffic across multiple healthy backend resources.

### **Important characteristics**

- Layer 4 service.
- Works with TCP and UDP.
- Uses frontend IP configuration.
- Uses backend pools.
- Uses health probes.
- Distributes traffic based on configured load-balancing rules.

### **Types**

| Public Load Balancer        | Internal Load Balancer               |
| --------------------------- | ------------------------------------ |
| Has public frontend IP      | Has private frontend IP              |
| Internet-facing             | Internal network traffic             |
| External application access | Internal application/database access |

### **Important components**

1. Frontend IP.
2. Backend pool.
3. Health probe.
4. Load-balancing rule.
5. Inbound NAT rule.

### **Health Probe**

Health probes check whether backend VMs are healthy.

Example:

```plaintext
                 Load Balancer
                       |
                Health Probe
                 /         \
              VM1           VM2
             Healthy       Unhealthy
                |              |
             Receives       Removed from
             Traffic        Distribution
```

### **Inbound NAT Rule**

Used to connect to a specific VM behind a Load Balancer.

Example: SSH or RDP access to a particular backend VM.

### **Load Balancer vs Application Gateway**

| Azure Load Balancer       | Application Gateway      |
| ------------------------- | ------------------------ |
| Layer 4                   | Layer 7                  |
| TCP/UDP                   | HTTP/HTTPS               |
| IP and port-based traffic | URL/host-based routing   |
| Health probes             | HTTP-based health probes |
| No WAF                    | Supports WAF             |

### **Availability Set, Availability Zone and VMSS**

**Availability Set**

- Distributes VMs across fault domains and update domains.
- Helps protect against hardware and maintenance failures.

**Availability Zone**

- Physically separate datacenter locations within a supported Azure region.
- Provides higher availability across datacenter failures.

**Virtual Machine Scale Set (VMSS)**

- Manages a group of identical or similarly configured VMs.
- Supports automatic scaling.

### **Scaling concepts**

| Concept    | Meaning                    |
| ---------- | -------------------------- |
| Scale Out  | Add more VM instances      |
| Scale In   | Remove VM instances        |
| Scale Up   | Increase VM size/resources |
| Scale Down | Decrease VM size/resources |

Example:

```plaintext
VM1 → CPU 90%
VM2 → CPU 85%
VM3 → CPU 80%

Autoscaling triggered
       |
       v
New VM instance added
       |
       v
Traffic distributed
```

Scale-out adds instances, while scale-up increases the capacity of an existing VM.

## **8. Azure Application Gateway**

[Azure Application Gateway | How to Create and Use Application Gateway?](https://images.openai.com/static-rsc-4/gwRdczqkJLXGP8WpBcDsRhPby_NFMgTHrugZKmP6hwM2Al0d4n2CQVsY7lHMY6K3g0XaQAMIrCL0JcU8BcxUsDXxGdOK2aoTCZeQlXlSY3vckPJ0-WCkXfhJqApGeFMFMigCLqSSER18e2OLBXZkOhImy1Bo04qyDRHl9pXnFx8?purpose=inline)

[educba.com](https://www.educba.com/azure-application-gateway/?utm_source=chatgpt.com)

Azure Application Gateway is a regional Layer 7 load-balancing service.

It works with HTTP and HTTPS traffic.

### **Main features**

- Host-based routing.
- URL-based routing.
- SSL termination.
- Web Application Firewall (WAF).
- Health probes.
- Cookie-based session affinity.
- Rewrite rules.
- Multiple backend pools.

### **Application Gateway components**

| Component     | Purpose                                    |
| ------------- | ------------------------------------------ |
| Frontend IP   | Public or private entry point              |
| Listener      | Listens for HTTP/HTTPS requests            |
| Routing Rule  | Connects listener to backend               |
| Backend Pool  | Contains backend resources                 |
| HTTP Settings | Defines backend protocol, port and timeout |
| Health Probe  | Checks backend health                      |
| WAF           | Protects web applications                  |
| Rewrite Rule  | Modifies request or response headers/URLs  |

### **How does a request reach the application?**

```plaintext
User Browser
     |
     v
DNS Resolution
     |
     v
Application Gateway Public IP
     |
     v
Listener (HTTPS 443)
     |
     v
Routing Rule
     |
     v
Backend Pool
     |
     v
Web VM1 / Web VM2
     |
     v
Application Response
```

### **SSL Termination**

SSL termination means HTTPS traffic is decrypted at the Application Gateway.

The gateway can then forward traffic to backend servers using HTTP or HTTPS, depending on backend HTTP settings.

### **WAF – Web Application Firewall**

Protects applications from common web attacks.

Examples:

- SQL Injection.
- Cross-Site Scripting (XSS).
- Malicious HTTP requests.

### **WAF Modes**

| Mode       | Meaning                                |
| ---------- | -------------------------------------- |
| Detection  | Identifies and logs suspicious traffic |
| Prevention | Blocks detected malicious traffic      |

### **Troubleshooting: Backend unhealthy**

Your diagram includes an important scenario:

**Application works in the browser, but Application Gateway reports the backend as unhealthy.**

Possible reasons:

1. Health probe path is incorrect.
2. Backend application is returning 404.
3. Wrong backend port.
4. HTTP/HTTPS mismatch.
5. Host header mismatch.
6. NSG blocking gateway traffic.
7. Backend certificate validation issue.

Example:

```plaintext
Application Gateway Health Probe
          |
          v
http://10.0.0.5:8080/
          |
          v
Application expects /student
          |
          v
404 Not Found
          |
          v
Backend Unhealthy
```

Solution: Configure the correct health probe path, such as `/student/health`, and ensure it returns the expected successful status code.

### **URL Rewrite**

Example:

An application URL changes from:

```plaintext
/login
```

to:

```plaintext
/auth/login
```

Instead of asking every client to update the URL, configure an Application Gateway rewrite rule to redirect or rewrite the request appropriately.

### **Load Balancer vs Application Gateway Session Affinity**

- Load Balancer can use source IP-based session persistence.
- Application Gateway supports cookie-based session affinity.

## **9. Azure Front Door**

[Difference between Azure Application Gateway, Front Door, Azure Load Balancer & Azure Traffic Manager?](https://images.openai.com/static-rsc-4/_tCa1FNk-qf9JXyyTQrfKMGF9-MqR7k7pRxLRN5e6RnnFirAGBie9wAmiqUcOgk5zABKAuGAiWRwUD0no0pwqxVvYJKOLBPbQK_ibw2DiZfSb_F97Krcmu1WLN_8Q8cpFXlnLHSabrtJzTJx6JHoR8eTfzJIRyjCDpQhN4oOwHA?purpose=inline)

[vnextcoder.xyz](https://www.vnextcoder.xyz/article/difference_between_azure_application_gateway_front_door_azure_load_balancer_and_azure_traffic_manager?utm_source=chatgpt.com)

Azure Front Door is a global Layer 7 application delivery service.

### **Features**

- Global load balancing.
- Content Delivery Network (CDN) capabilities.
- WAF.
- HTTP/HTTPS routing.
- SSL termination.
- Global failover.
- Latency-based routing.

### **Example**

```plaintext
             Global Users
                  |
                  v
            Azure Front Door
                  |
          -------------------
          |                 |
      Region 1           Region 2
      Web App             Web App
          |                 |
       Healthy           Healthy
```

If one region becomes unhealthy, Front Door can route users to another healthy region.

### **Comparison**

| Service             | Layer | Main purpose                    |
| ------------------- | ----- | ------------------------------- |
| Azure Load Balancer | L4    | Network traffic distribution    |
| Application Gateway | L7    | Regional web traffic management |
| Azure Front Door    | L7    | Global web traffic management   |

## **10. Azure Key Vault**

[Day 7: Azure Identity Security — Key Vault, Managed Identity, and Secret Access | by Vinoth Subbiah | Medium](https://images.openai.com/static-rsc-4/RT2kCIfz6Robtq2bURrIH87TltabS1ViZxuEaok5GPTdT2vOIpo39ZmPnoAm4MEa7Ddpnfi0kwyT2bq1aJ2yLMreP30Mze-tj31kgO2hfocJm7Mmm9hCK0vFFUqS2MkKeuZqcwX86VcKeWRQ5tOM8tC0knKXafT6zEyp9bgOmRw?purpose=inline)

[medium.com](https://medium.com/%40vinoji2005/day-7-azure-identity-security-key-vault-managed-identity-and-secret-access-bf22b0baebbd?utm_source=chatgpt.com)

Azure Key Vault is a PaaS service used to securely store and manage sensitive information.

### **What can we store?**

- Passwords.
- API keys.
- Database connection strings.
- Encryption keys.
- SSL/TLS certificates.

### **Access methods**

1. Microsoft Entra ID.
2. Azure RBAC.
3. Key Vault Access Policies.
4. Private Endpoint for private network access.

### **RBAC vs Access Policies**

| Azure RBAC                               | Access Policies                      |
| ---------------------------------------- | ------------------------------------ |
| Uses Azure role assignments              | Uses Key Vault-specific permissions  |
| Centralized access management            | Vault-level access policy management |
| Supports Azure role hierarchy            | Separate permission model            |
| Recommended for modern access management | Legacy access management model       |

### **Soft Delete**

When a Key Vault or secret is deleted, it can be recovered during the retention period.

Your diagram notes:

- Soft Delete protects against accidental deletion.
- Default retention is 90 days.
- Configurable retention is 7–90 days.
- Recovery is possible before permanent deletion.

### **Purge Protection**

Prevents permanently deleting a soft-deleted vault or object during the retention period.

### **Practical architecture**

```plaintext
Azure VM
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
Database Password / API Key
```

No password needs to be hardcoded inside the application.

### **Private Endpoint integration**

To secure Key Vault:

1. Create a VNet.
2. Create a subnet.
3. Deploy a VM.
4. Enable Managed Identity.
5. Create a Private Endpoint for Key Vault.
6. Configure Private DNS.
7. Disable public network access.
8. Grant the Managed Identity the required Key Vault permissions.
9. Test access from the VM.

## **11. Azure Storage Account**

[Azure Storage Accounts: Concepts, Setup & Best Practices](https://images.openai.com/static-rsc-4/vUiqKsnK2Ora4aOPCfsIzXi6RTI6JjngUl0PUrG8CrGBtSAGCPiGz57zG2q8a-vAcBqb_otOkZt2z3vrcllAwvFVCPIez7Yo3rwvSMm5I3kh5erCxmYB7d_P1xgKTpVTMVMX2sEPtIYVLRgTrVmxXgaOqfl3_OwQl_3TUP52GSM?purpose=inline)

[peoplesblog.co.in](https://peoplesblog.co.in/articles/understanding-azure-storage-accounts-key-concepts-and-best-practices.html?utm_source=chatgpt.com)

Azure Storage Account is a PaaS service for storing different types of data.

### **Storage services**

| Service       | Purpose                     |
| ------------- | --------------------------- |
| Blob Storage  | Unstructured data and files |
| Azure Files   | Managed file shares         |
| Queue Storage | Message storage             |
| Table Storage | NoSQL structured data       |

### **Blob Access Tiers**

| Tier    | Purpose                                   |
| ------- | ----------------------------------------- |
| Hot     | Frequently accessed data                  |
| Cool    | Infrequently accessed data                |
| Cold    | Rarely accessed data                      |
| Archive | Long-term retention and infrequent access |

### **Storage redundancy**

| Type    | Meaning                                |
| ------- | -------------------------------------- |
| LRS     | Locally redundant storage              |
| ZRS     | Zone-redundant storage                 |
| GRS     | Geo-redundant storage                  |
| GZRS    | Geo-zone-redundant storage             |
| RA-GRS  | Read-access geo-redundant storage      |
| RA-GZRS | Read-access geo-zone-redundant storage |

**Important distinction:**

- Backup protects data against deletion, corruption and other recovery scenarios.
- Replication provides copies of data for availability and/or regional resilience.
- Replication is not a replacement for backup.

### **Storage access methods**

- Microsoft Entra ID.
- SAS Token.
- Storage Account Access Keys.

Prefer Microsoft Entra ID and least-privilege RBAC where supported.

### **Private Endpoint for Storage**

```plaintext
VM
 |
Private IP
 |
Private Endpoint
 |
Azure Backbone Network
 |
Storage Account
```

This allows private access without exposing the storage service through its public endpoint.

### **Service Endpoint vs Private Endpoint**

Remember: A Private Endpoint creates a private IP address in your VNet. A Service Endpoint does not.

### **Lifecycle Management**

Used to automatically manage data based on age and access patterns.

Examples:

- Move older data from Hot to Cool.
- Move data to Archive.
- Delete expired data.

## **12. Azure DNS**

DNS translates domain names into IP addresses.

Example:

```plaintext
www.facebook.com
       |
       v
   DNS Server
       |
       v
  IP Address
       |
       v
   Application
```

### **Types of DNS**

**Public DNS Zone**

- Used for internet-accessible domain name resolution.
- Maps domain names to publicly resolvable records.

**Private DNS Zone**

- Used for internal name resolution within linked VNets.
- Commonly used with Private Endpoints.

### **DNS records**

| Record | Purpose                                   |
| ------ | ----------------------------------------- |
| A      | Maps hostname to IPv4                     |
| AAAA   | Maps hostname to IPv6                     |
| CNAME  | Maps one hostname to another              |
| MX     | Mail server records                       |
| TXT    | Text-based verification and configuration |
| NS     | Name server records                       |

### **Example**

Public DNS:

```plaintext
www.example.com → Public IP
```

Private DNS:

```plaintext
database.internal → 10.0.3.4
```

### **Important commands**

```powershell
nslookup google.com
```

```powershell
nslookup -type=ns example.com
```

These help troubleshoot DNS resolution and name server records.

## **13. Azure Monitoring**

[Implementing Baseline Alerts with Azure Monitor for Mission-Critical Applications | Microsoft Community Hub](https://images.openai.com/static-rsc-4/Um4WzHgM-wy7cistuiKzNifyVn7yk_qLiD1oE2zYzUN0io738-qv6hGgkNRiCuSkfv4VgQWIuZBiRH-vbXJs9ixES0PyxcUjfuYRfkFcd5QZb3KP8ksc4ulwKaOuGb9aPmG0_1iLjUbBQGxltwwug6PYBJ3aUVNm0rifpjSDvJ8?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/implementing-baseline-alerts-with-azure-monitor-for-mission-critical-application/4398382?utm_source=chatgpt.com)

Azure Monitor helps monitor the health, performance and availability of Azure resources.

### **Important components**

| Component                    | Purpose                                      |
| ---------------------------- | -------------------------------------------- |
| Azure Monitor                | Central monitoring service                   |
| Log Analytics Workspace      | Stores and queries log data                  |
| Azure Alerts                 | Generates alerts based on conditions         |
| Action Groups                | Defines notification or response actions     |
| Dashboards                   | Visual representation of monitoring data     |
| Microsoft Sentinel           | SIEM and security analytics                  |
| Microsoft Defender for Cloud | Cloud security posture and threat protection |

### **Log Analytics**

Used to collect and query logs using Kusto Query Language (KQL).

Example:

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| sort by TimeGenerated desc
```

### **Monitoring flow**

```plaintext
Azure Resources
      |
      v
Azure Monitor
      |
      v
Log Analytics Workspace
      |
      v
Alerts
      |
      v
Action Groups
      |
      v
Email / Notifications
```

## **14. Azure Virtual Machines and High Availability**

### **VM Availability concepts**

| Concept                   | Purpose                                                   |
| ------------------------- | --------------------------------------------------------- |
| Availability Set          | Fault and update domain separation                        |
| Availability Zone         | Protection against datacenter failures                    |
| VMSS                      | Manage multiple VM instances                              |
| Proximity Placement Group | Keep resources physically close to reduce network latency |

### **Proximity Placement Group**

A Proximity Placement Group (PPG) helps keep Azure resources physically close together within a region.

Useful when:

- Low network latency is required.
- Multiple application tiers communicate frequently.
- Performance is critical.

It can be used alongside Availability Sets and Availability Zones where supported.

### **VM backup and retention**

Your diagram includes a production scenario involving a 21-day retention policy.

Example:

```plaintext
Backup Policy
     |
     ├── 21 Days
     ├── 30 Days
     └── 60 Days
```

Retention determines how long recovery points are maintained.

**Important:** Deleting a VM does not necessarily mean its application data should be deleted. Production backup and retention policies must be considered independently.

## **15. Terraform and Azure Infrastructure Automation**

Your diagram also connects Azure infrastructure with Azure DevOps and Terraform.

### **Terraform lifecycle**

```plaintext
Terraform Code
      |
      v
terraform init
      |
      v
terraform validate
      |
      v
terraform plan
      |
      v
terraform apply
      |
      v
Azure Resources
```

### **Important Terraform commands**

| Command                | Purpose                                     |
| ---------------------- | ------------------------------------------- |
| `terraform init`       | Initializes working directory and providers |
| `terraform validate`   | Validates configuration                     |
| `terraform plan`       | Shows proposed changes                      |
| `terraform apply`      | Applies infrastructure changes              |
| `terraform destroy`    | Destroys managed infrastructure             |
| `terraform fmt`        | Formats Terraform code                      |
| `terraform state list` | Lists resources in state                    |

### **Terraform lifecycle meta-arguments**

Your diagram includes the following:

**1. create_before_destroy**

Creates a replacement resource before destroying the existing resource, where the provider and resource support it.

```hcl
lifecycle {
  create_before_destroy = true
}
```

**2. prevent_destroy**

Prevents Terraform from planning destruction of a protected resource while this lifecycle rule remains in the configuration.

```hcl
lifecycle {
  prevent_destroy = true
}
```

Useful for critical resources such as databases.

**3. ignore_changes**

Ignores changes to selected resource attributes during planning.

```hcl
lifecycle {
  ignore_changes = [
    tags
  ]
}
```

### **Terraform target**

Your diagram also includes `terraform -target`.

It allows targeted operations on a particular resource and its dependencies.

Example:

```bash
terraform plan -target=azurerm_virtual_network.vnet
```

Use it cautiously for exceptional recovery or troubleshooting scenarios, not as a replacement for normal full plans.

### **Azure DevOps integration**

```plaintext
Azure DevOps
     |
     ├── Azure Repos
     |
     └── Azure Pipelines
             |
             v
       Azure Authentication
             |
             v
       Terraform Setup
             |
             v
       Terraform Init
             |
             v
       Terraform Plan
             |
             v
       Approval
             |
             v
       Terraform Apply
             |
             v
       Azure Resources
```

### **Authentication methods**

- Service Principal.
- Managed Identity.
- Workload Identity Federation (OIDC).

For automated pipelines, prefer secretless authentication such as Workload Identity Federation or Managed Identity where supported.

# **16. Important production interview scenarios**

These are particularly useful because your diagram contains practical troubleshooting discussions, not just definitions.

| Scenario                                  | What to investigate                        |
| ----------------------------------------- | ------------------------------------------ |
| VM cannot access internet                 | NSG, UDR, Firewall, DNS                    |
| Firewall deployed but traffic bypasses it | Route table and next hop                   |
| Application Gateway backend unhealthy     | Health probe, port, path, HTTP status      |
| Website works but backend shows 404       | Probe URL and application routing          |
| Private Endpoint not resolving            | Private DNS zone and VNet link             |
| Storage account inaccessible              | RBAC, firewall, DNS and Private Endpoint   |
| Key Vault access denied                   | Managed Identity and permissions           |
| NSG traffic unexpectedly denied           | Rule priority and both NSG associations    |
| Load Balancer sends traffic to fewer VMs  | Health probes and backend health           |
| Firewall logs are empty                   | Diagnostic settings and workspace          |
| VM needs internet without public IP       | NAT Gateway or Azure Firewall              |
| Application requires global failover      | Azure Front Door                           |
| Critical database accidentally deleted    | Soft Delete, backups and recovery policies |

# **17. Quick revision sheet**

Use this table for last-minute interview revision.

| Azure service/concept | Remember                                   |
| --------------------- | ------------------------------------------ |
| Entra ID              | Identity and authentication                |
| RBAC                  | Authorization                              |
| PIM                   | Temporary privileged access                |
| Managed Identity      | Passwordless Azure resource authentication |
| Management Group      | Organizes subscriptions                    |
| Landing Zone          | Secure cloud foundation                    |
| VNet                  | Isolated virtual network                   |
| Subnet                | Network segmentation                       |
| NSG                   | Layer 3/4 traffic filtering                |
| ASG                   | Groups VMs by application role             |
| UDR                   | Custom routing                             |
| VNet Peering          | Connects VNets                             |
| ExpressRoute          | Private on-premises connectivity           |
| VPN Gateway           | Encrypted VPN connectivity                 |
| Azure Firewall        | Centralized network security               |
| NAT Gateway           | Outbound internet connectivity             |
| Private Endpoint      | Private IP connectivity to PaaS            |
| Service Endpoint      | VNet-based service access restriction      |
| Load Balancer         | Layer 4                                    |
| Application Gateway   | Regional Layer 7                           |
| Front Door            | Global Layer 7                             |
| WAF                   | Web application protection                 |
| Key Vault             | Secrets, keys and certificates             |
| Storage Account       | Data storage                               |
| Azure DNS             | Name resolution                            |
| Azure Monitor         | Monitoring                                 |
| Log Analytics         | Log collection and queries                 |
| VMSS                  | VM scaling                                 |
| Availability Set      | Fault/update domains                       |
| Availability Zone     | Datacenter-level resilience                |
| Terraform             | Infrastructure as Code                     |

# **18. Recommended learning sequence**

Based on the subjects covered in your diagram, I recommend revising them in this order:

**Your revision tracker**

0/12 completed

Azure hierarchy and Landing Zones

Entra ID, RBAC and Managed Identity

VNet, Subnet and IP addressing

NSG, ASG and UDR

VNet Peering, VPN and ExpressRoute

Azure Firewall, DNAT, SNAT and NAT Gateway

Load Balancer and VMSS

Application Gateway and WAF

Private Endpoint and Private DNS

Key Vault and Storage Account

Azure Monitor and Log Analytics

Terraform and Azure DevOps integration

Reset progress

**My recommendation:** Don't just memorize the definitions. For each Azure service, understand three things:

1. What problem does it solve?
2. How does traffic or data flow through it?
3. How would you troubleshoot it in production?

This will help you move from basic Azure knowledge to production-level Azure Cloud and DevOps interview preparation.

You can use these notes as your main revision document.
