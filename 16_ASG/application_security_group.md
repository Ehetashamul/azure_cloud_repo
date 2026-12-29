# **Azure Application Security Group (ASG) – Complete DevOps Notes (Basic to Advanced)**

These notes are structured for your Azure Cloud and DevOps preparation, covering fundamentals, architecture, practical implementation, Terraform, production scenarios, troubleshooting, and interview questions.

The objective is not just to memorize ASG, but to understand **how ASG is used in real-world Azure infrastructure projects.**

## **1. Introduction to Application Security Groups (ASG)**

### **1.1 What is ASG?**

An **Application Security Group (ASG)** is a logical grouping mechanism in Azure Virtual Network that allows you to group Virtual Machine Network Interfaces (NICs) based on their application roles.

ASGs are primarily used with Network Security Groups (NSGs) to simplify network security rule management.

For example, in a three-tier application, you might have:

- Web servers
- Application servers
- Database servers

Instead of creating NSG rules using individual VM IP addresses, you can reference ASGs.

### **1.2 Why do we need ASG?**

Consider a production environment with 50 virtual machines:

| Application tier | Number of VMs |
| ---------------- | ------------- |
| Web              | 15            |
| Application      | 20            |
| Database         | 15            |
| Total            | 50            |

Without ASG:

- You may need to maintain individual IP addresses in NSG rules.
- IP changes require rule maintenance.
- Adding new VMs increases operational complexity.
- Security policies become difficult to manage.

With ASG:

- Group VMs according to their application roles.
- Create reusable NSG rules.
- Reduce IP-based rule maintenance.
- Simplify infrastructure automation.

**Important:** ASG does not enforce security by itself. NSG enforces traffic filtering using ASG references.

## **2. ASG Architecture – Three-Tier Application**

[Architecture Challenges I Solved During Deployment | by Mohana Krishna Dharani Kumar | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/2E-0LlZ31ZSUadZGHRilmcidXGsn9tj8RItnWQbTkt6xddXmmKVPa9u7IjDeK7cPS78i5mzbiGsoclBvPMEc6BUOrShWWxdSSCWBb0VJk0J260l3ZW6zsJmvrwTgjrc_gG02npk6WTpLaQYzL9v0NCZmSqZxr57eYIdXnOC2nuY?purpose=inline)

[medium.com](https://medium.com/%40tinkukrishna1990/architecture-challenges-i-solved-during-deployment-4c81bd25cd17?utm_source=chatgpt.com)

Consider the following architecture:

| Tier        | ASG     | Servers            |
| ----------- | ------- | ------------------ |
| Web         | ASG-Web | Web-VM01, Web-VM02 |
| Application | ASG-App | App-VM01, App-VM02 |
| Database    | ASG-DB  | DB-VM01, DB-VM02   |

### **Application communication flow**

1. Users access the Web tier through the application's entry point.
2. Web servers communicate with application servers.
3. Application servers communicate with database servers.
4. Database servers do not need direct access from Web servers.

### **Example communication matrix**

| Source  | Destination | Port | Action                |
| ------- | ----------- | ---- | --------------------- |
| ASG-Web | ASG-App     | 8080 | Allow                 |
| ASG-App | ASG-DB      | 1433 | Allow                 |
| ASG-Web | ASG-DB      | 1433 | Not allowed by design |
| ASG-DB  | ASG-Web     | Any  | Not allowed by design |

The final two policies must be implemented with appropriate NSG rules and evaluated alongside other effective security rules.

## **3. Core ASG Components and Terminology**

| Component       | Description                                      |
| --------------- | ------------------------------------------------ |
| ASG             | Logical grouping of VM network interfaces        |
| NIC             | Network Interface Card attached to a VM          |
| NSG             | Controls inbound and outbound network traffic    |
| Source ASG      | Application group initiating traffic             |
| Destination ASG | Application group receiving traffic              |
| Security rule   | Defines traffic filtering conditions             |
| Priority        | Determines rule evaluation order                 |
| VNet            | Azure virtual network containing the ASG members |

### **Important relationship**

**Application Security Group**

Groups VM network interfaces

**Network Security Group**

References ASG in security rules

**Network Traffic Filtering**

Allows or denies matching traffic

## **4. How ASG Works with NSG**

An NSG rule can reference an ASG as its source or destination.

Example: Allow Web servers to communicate with Application servers on TCP port 8080.

| NSG property     | Configuration    |
| ---------------- | ---------------- |
| Name             | Allow-Web-To-App |
| Priority         | 100              |
| Direction        | Inbound          |
| Source           | ASG-Web          |
| Source port      | \*               |
| Destination      | ASG-App          |
| Destination port | 8080             |
| Protocol         | TCP              |
| Action           | Allow            |

**Understanding inbound and outbound:**

- Inbound: Traffic entering the resource/subnet protected by the NSG.
- Outbound: Traffic leaving the resource/subnet protected by the NSG.

If the application NSG is associated with the application subnet, the Web-to-App rule is an inbound rule on that NSG.

Remember that NSGs are stateful. Return traffic for an allowed connection is automatically permitted; you do not need to create a separate reverse rule just for response traffic.

## **5. ASG Rules – Advanced Understanding**

### **5.1 NSG rule priority**

Azure NSG rules use priority numbers between 100 and 4096.

- Lower number = Higher priority.
- Higher number = Lower priority.
- Rules are evaluated in priority order.
- Once a matching rule is found, further rules aren't evaluated for that traffic.

Example:

| Priority | Rule                             | Action |
| -------- | -------------------------------- | ------ |
| 100      | Allow ASG-Web to ASG-App on 8080 | Allow  |
| 200      | Deny ASG-Web to ASG-DB on 1433   | Deny   |
| 300      | Allow ASG-App to ASG-DB on 1433  | Allow  |

### **5.2 Default NSG rules**

Azure automatically creates default security rules.

| Priority | Rule                          | Direction | Action |
| -------- | ----------------------------- | --------- | ------ |
| 65000    | AllowVNetInBound              | Inbound   | Allow  |
| 65001    | AllowAzureLoadBalancerInBound | Inbound   | Allow  |
| 65500    | DenyAllInbound                | Inbound   | Deny   |
| 65000    | AllowVnetOutBound             | Outbound  | Allow  |
| 65001    | AllowInternetOutBound         | Outbound  | Allow  |
| 65500    | DenyAllOutBound               | Outbound  | Deny   |

You cannot delete these default rules, but custom rules with higher priority can override their behavior for matching traffic.

**Interview point:** If no custom rule matches, Azure evaluates the default NSG rules.

Source: [Microsoft – NSG overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview?utm_source=chatgpt.com).

### **5.3 Stateful behaviour**

NSGs are stateful.

Example:

- Web VM initiates a connection to App VM on TCP 8080.
- NSG allows the connection.
- App VM sends a response.
- Return traffic is automatically allowed for that established connection.

You do not need to create another rule just to permit the response traffic.

However, a separately initiated connection is evaluated independently.

## **6. ASG Constraints and Limitations**

This is an important section for production-level understanding.

| Constraint               | Explanation                                                         |
| ------------------------ | ------------------------------------------------------------------- |
| VNet restriction         | All NICs in one ASG must belong to the same VNet                    |
| Region restriction       | NIC and ASG must be in the same Azure region                        |
| NIC membership           | ASG membership is assigned to NICs                                  |
| NSG integration          | ASG is referenced through NSG rules                                 |
| Cross-VNet communication | You cannot use one ASG to group NICs across different VNets         |
| Source/destination       | Both ASGs used in one NSG rule must contain NICs from the same VNet |
| ASG enforcement          | ASG itself does not allow or deny traffic                           |

**Important production scenario:**

Suppose you have:

- VNet-Production in Central India
- VNet-Development in South India

You cannot put NICs from both VNets into the same ASG.

Instead, create separate ASGs in the respective VNets and manage cross-VNet security using suitable network security controls, such as Azure Firewall and NSGs.

Microsoft documentation: [ASG constraints and configuration](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups?source=recommendations\&utm_source=chatgpt.com).

## **7. ASG vs NSG vs Azure Firewall vs UDR**

You should clearly understand the responsibilities of these four Azure networking components.

| Feature        | Primary responsibility                                |
| -------------- | ----------------------------------------------------- |
| ASG            | Groups VM NICs by application role                    |
| NSG            | Filters inbound/outbound network traffic              |
| Azure Firewall | Centralized network and application traffic filtering |
| UDR            | Controls network traffic routing                      |

### **Real-world example**

Consider a production application:

1. Internet users access the application through Azure Front Door.
2. Application Gateway forwards requests to backend services.
3. NSG controls permitted network traffic.
4. ASG identifies Web, App and DB workloads for NSG rules.
5. UDR directs selected traffic through Azure Firewall.
6. Azure Firewall applies centralized security policies.

[How do I apply Zero Trust principles to spoke virtual networks in Azure? | Microsoft Learn](https://images.openai.com/static-rsc-4/fbydfoT_bBzE2EvDfBoiotWLz_IZAdqOm5e7chbVdszll0rGUjIOkNAjwsyZzB2A_mCntKcKxcGwJFAJP9ojHQKI3jX7tqnjrfcP7kjA19_jHhddLN62UAbRhdSNP1FaKjWXVKob_h2-TtINdASEnfHDJLj6ORwHgjnOKcI4TJk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/security/zero-trust/azure-infrastructure-iaas?utm_source=chatgpt.com)

**Remember:**

- ASG answers: Which application group does this VM belong to?
- NSG answers: Is this network traffic allowed?
- Firewall answers: Should this traffic be inspected and filtered centrally?
- UDR answers: Where should this traffic go?

## **8. Creating ASG using Azure Portal**

### **Step 1: Create an ASG**

1. Login to Azure Portal.
2. Search for Application Security Groups.
3. Click Create.
4. Select subscription.
5. Select resource group.
6. Enter name: `asg-web`.
7. Select region.
8. Click Review + Create.

Repeat for:

- `asg-app`
- `asg-db`

### **Step 2: Add NICs to ASG**

1. Open the required Virtual Machine.
2. Navigate to Networking.
3. Open Application Security Groups configuration.
4. Select the appropriate ASG.
5. Save the configuration.

Example:

| VM       | ASG     |
| -------- | ------- |
| Web-VM01 | asg-web |
| Web-VM02 | asg-web |
| App-VM01 | asg-app |
| App-VM02 | asg-app |
| DB-VM01  | asg-db  |

### **Step 3: Create NSG rules**

Open the NSG associated with the application subnet.

Create:

`Allow-Web-To-App`

Configure source ASG as `asg-web`, destination ASG as `asg-app`, protocol TCP and destination port 8080.

Create another rule on the database subnet:

`Allow-App-To-DB`

Configure source ASG as `asg-app`, destination ASG as `asg-db`, protocol TCP and destination port 1433.

### **Step 4: Validate connectivity**

Test whether:

- Web VM can access App VM on port 8080.
- App VM can access DB VM on port 1433.
- Web VM cannot directly access DB VM on port 1433.

Do not assume that creating an allow rule automatically blocks every other path. Check the complete effective NSG rules and routing configuration.

## **9. Azure CLI – ASG Implementation**

ASG can also be managed through Azure CLI.

### **9.1 Create an ASG**

```bash
az network asg create \
  --resource-group rg-production \
  --name asg-web \
  --location centralindia
```

### **9.2 Create another ASG**

```bash
az network asg create \
  --resource-group rg-production \
  --name asg-app \
  --location centralindia
```

### **9.3 Add a NIC to an ASG**

```bash
az network nic update \
  --resource-group rg-production \
  --name nic-web-01 \
  --add ipConfigurations[0].applicationSecurityGroups \
  id="/subscriptions/<subscription-id>/resourceGroups/rg-production/providers/Microsoft.Network/applicationSecurityGroups/asg-web"
```

### **9.4 Verify ASG**

```bash
az network asg show \
  --resource-group rg-production \
  --name asg-web
```

### **9.5 List ASGs**

```bash
az network asg list \
  --resource-group rg-production \
  --output table
```

These commands are useful when automating infrastructure through Azure CLI scripts or Azure DevOps pipelines.

## **10. ASG Using Terraform – DevOps Practical Implementation**

Terraform is particularly useful when creating repeatable networking infrastructure.

### **10.1 Create Web ASG**

```hcl
resource "azurerm_application_security_group" "web" {
  name                = "asg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  tags = {
    Environment = "Production"
    Tier        = "Web"
  }
}
```

### **10.2 Create Application ASG**

```hcl
resource "azurerm_application_security_group" "app" {
  name                = "asg-app"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  tags = {
    Environment = "Production"
    Tier        = "Application"
  }
}
```

### **10.3 Associate NIC with ASG**

```hcl
resource "azurerm_network_interface_application_security_group_association" "web" {
  network_interface_id = azurerm_network_interface.web.id

  application_security_group_id = (
    azurerm_application_security_group.web.id
  )
}
```

This associates the Web VM's network interface with the Web ASG.

### **10.4 Create an NSG rule using ASG**

```hcl
resource "azurerm_network_security_rule" "web_to_app" {
  name                        = "Allow-Web-To-App"
  priority                    = 100
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"

  source_port_range           = "*"
  destination_port_range      = "8080"

  source_application_security_group_ids = [
    azurerm_application_security_group.web.id
  ]

  destination_application_security_group_ids = [
    azurerm_application_security_group.app.id
  ]

  resource_group_name         = azurerm_resource_group.rg.name
  network_security_group_name = azurerm_network_security_group.app.name
}
```

### **10.5 Terraform execution workflow**

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

### **10.6 Important Terraform considerations**

- Use resource references instead of hardcoding ASG IDs.
- Keep ASG definitions separate from NSG rules.
- Use reusable Terraform modules for Web, App and DB tiers.
- Use remote state with appropriate state locking.
- Review the Terraform plan before applying changes.
- Avoid mixing inline NSG rules and standalone `azurerm_network_security_rule` resources for the same NSG.

Official reference: [Terraform ASG resource](https://registry.terraform.io/providers/hashicorp/Azurerm/latest/docs/resources/application_security_group?utm_source=chatgpt.com) and [Terraform NSG rule resource](https://registry.terraform.io/providers/hashicorp/Azurerm/latest/docs/resources/network_security_rule?utm_source=chatgpt.com).

## **11. Production-Level Scenarios**

### **Scenario 1: New VM added to production**

**Question:** Your team deploys a new Web VM. How do you ensure it follows existing network security policies?

**Answer:**

1. Deploy the VM using Terraform.
2. Create or configure its NIC.
3. Associate the NIC with `asg-web`.
4. Existing NSG rules referencing `asg-web` automatically apply to matching traffic.
5. Validate connectivity.

No additional IP-based NSG rules are required.

### **Scenario 2: Application cannot connect to Database**

**Possible causes:**

- Database NIC is not associated with `asg-db`.
- Application NIC is not associated with `asg-app`.
- Incorrect destination port.
- NSG rule has incorrect source or destination ASG.
- NSG is associated with the wrong subnet or NIC.
- A higher-priority deny rule blocks traffic.
- Routing or firewall configuration prevents connectivity.

**Troubleshooting approach:**

1. Check ASG membership.
2. Check NSG rules and priorities.
3. Check effective security rules.
4. Check effective routes.
5. Test connectivity using PowerShell or Linux networking tools.

For example:

Windows:

```powershell
Test-NetConnection <DB-Private-IP> -Port 1433
```

Linux:

```bash
nc -zv <DB-Private-IP> 1433
```

You can also use Azure Network Watcher IP flow verify to identify whether a particular traffic flow is allowed or denied.

Official guide: [Troubleshoot NSG misconfigurations](https://learn.microsoft.com/troubleshoot/azure/virtual-network/virtual-network-troubleshoot-nsg-blocking-traffic?utm_source=chatgpt.com).

### **Scenario 3: Can ASG work across VNet peering?**

**Answer:**

No. VNet peering provides connectivity between virtual networks, but it does not allow a single ASG to contain NICs from different VNets.

For cross-VNet communication, design appropriate NSG and firewall policies within the respective VNets.

### **Scenario 4: Can we assign multiple ASGs to one NIC?**

Yes.

For example, a VM NIC can belong to:

- `asg-web`
- `asg-monitoring`

This allows different NSG rules to reference the same NIC through different logical groupings, subject to Azure resource limits.

### **Scenario 5: What happens if you remove a VM NIC from an ASG?**

NSG rules referencing that ASG no longer match that NIC through that membership.

Other applicable NSG rules still determine whether traffic is allowed or denied.

## **12. ASG Troubleshooting – Common Errors**

| Problem                                           | Possible solution                                                           |
| ------------------------------------------------- | --------------------------------------------------------------------------- |
| ASG rule not working                              | Verify NIC membership                                                       |
| ASG cannot be assigned                            | Check VNet and region                                                       |
| Web cannot connect to App                         | Verify source/destination ASG and port                                      |
| Traffic unexpectedly blocked                      | Check effective NSG rules                                                   |
| Terraform deployment fails                        | Verify resource references and dependencies                                 |
| Cross-VNet ASG assignment fails                   | Create separate ASGs in each VNet                                           |
| Existing connection still works after rule change | Remember NSG changes affect new connections, not necessarily existing flows |

**Useful Azure troubleshooting commands:**

```bash
# List ASGs
az network asg list -o table

# Show ASG details
az network asg show \
  --resource-group rg-production \
  --name asg-web

# Show NIC configuration
az network nic show \
  --resource-group rg-production \
  --name nic-web-01

# Show NSG rules
az network nsg rule list \
  --resource-group rg-production \
  --nsg-name nsg-app \
  -o table
```

## **13. ASG Security Best Practices**

For production DevOps environments:

1. Create separate ASGs for Web, Application and Database workloads.
2. Follow the principle of least privilege.
3. Allow only required ports between application tiers.
4. Avoid broad `Any` source and destination rules.
5. Do not expose SSH (22) or RDP (3389) directly to the internet.
6. Use Azure Bastion or approved private administration paths.
7. Maintain consistent naming conventions.
8. Manage ASG and NSG configurations through Terraform.
9. Review NSG rules periodically.
10. Use Azure Firewall when centralized inspection and filtering are required.

### **Recommended naming convention**

| Resource     | Example      |
| ------------ | ------------ |
| Web ASG      | asg-prod-web |
| App ASG      | asg-prod-app |
| Database ASG | asg-prod-db  |
| Web NSG      | nsg-prod-web |
| App NSG      | nsg-prod-app |
| Database NSG | nsg-prod-db  |

## **14. Advanced Interview Questions**

These questions are useful for Azure DevOps Engineer, Cloud Engineer and Senior DevOps Engineer interviews.

**Q1. What is the difference between ASG and NSG?**

ASG logically groups VM NICs, whereas NSG applies inbound and outbound network security rules. ASG is used as a source or destination in NSG rules.

**Q2. Does ASG have its own security rules?**

No. ASG does not independently filter network traffic. NSG performs the actual traffic filtering.

**Q3. Can ASG be associated directly with a subnet?**

No. ASG membership is configured on network interfaces.

**Q4. Can we use ASG without NSG?**

You can create and populate an ASG without an NSG, but it will not enforce traffic filtering.

**Q5. Can we use ASG with Azure Firewall?**

Yes. They serve different purposes. ASG is referenced in NSG rules, while Azure Firewall provides centralized network traffic filtering.

**Q6. What is the difference between an IP-based NSG rule and an ASG-based NSG rule?**

An IP-based rule references IP addresses or CIDR ranges. An ASG-based rule references logical groups of NICs, reducing the need to maintain individual IP addresses.

**Q7. Can two ASGs from different VNets be used in one NSG rule?**

No. The NICs in both source and destination ASGs must belong to the same VNet.

**Q8. Does ASG automatically block traffic between Web and Database tiers?**

No. You must design appropriate NSG rules. ASG itself does not block traffic.

**Q9. What happens if an NSG has both subnet-level and NIC-level associations?**

Both NSGs are evaluated for the applicable traffic. Traffic must be permitted by both applicable security layers.

**Q10. Can we create ASG using Terraform?**

Yes. Use `azurerm_application_security_group` and associate the NIC using `azurerm_network_interface_application_security_group_association`.

**Q11. What is the benefit of using ASG in dynamic infrastructure?**

When a VM is added to an ASG, existing NSG rules referencing that group can cover the new VM without maintaining separate IP-based rules.

**Q12. Is ASG a Layer 4 firewall?**

No. ASG is a logical grouping feature. NSG filters traffic using Layer 3/4 network attributes, such as IP addresses, protocols and ports.

## **15. Quick Revision – Things to Remember**

## **ASG Cheat Sheet**

| Question                        | Answer                          |
| ------------------------------- | ------------------------------- |
| Full form                       | Application Security Group      |
| Main purpose                    | Logical NIC grouping            |
| Works with                      | NSG                             |
| Associated with                 | Network Interface               |
| Does ASG filter traffic?        | No                              |
| Can one NIC join multiple ASGs? | Yes                             |
| Can ASG span VNets?             | No                              |
| Can ASG use ports?              | Through NSG rules               |
| Can Terraform manage ASG?       | Yes                             |
| Primary use case                | Three-tier application security |

**Remember this statement for interviews:**

"Application Security Groups simplify network security management by allowing us to define NSG rules based on application roles instead of individual VM IP addresses."

## **16. Official Documentation – Microsoft and Terraform**

Use these as your primary references for learning and keeping your notes technically accurate.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

**Microsoft Learn**

- [Application Security Groups](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups?source=recommendations\&utm_source=chatgpt.com)
- [Network Security Groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview?utm_source=chatgpt.com)
- [Network Interface configuration](https://learn.microsoft.com/azure/virtual-network/virtual-network-network-interface?utm_source=chatgpt.com)
- [NSG troubleshooting](https://learn.microsoft.com/troubleshoot/azure/virtual-network/virtual-network-troubleshoot-nsg-blocking-traffic?utm_source=chatgpt.com)

  [image](https://www.google.com/s2/favicons?domain=https://registry.terraform.io\&sz=32)

  **HashiCorp Terraform**
- [Application Security Group resource](https://registry.terraform.io/providers/hashicorp/Azurerm/latest/docs/resources/application_security_group?utm_source=chatgpt.com)
- [Network Security Rule resource](https://registry.terraform.io/providers/hashicorp/Azurerm/latest/docs/resources/network_security_rule?utm_source=chatgpt.com)

