# **Azure Firewall – Complete Notes (Beginner to Advanced)**

## **1. What is Azure Firewall?**

**Azure Firewall** is a fully managed, cloud-based Network Security service in Microsoft Azure. It protects Azure Virtual Networks by controlling incoming, outgoing, and internal network traffic through centrally managed rules.

Think of it as a **security guard at the entrance and exit of your Azure network**.

It checks network traffic and decides whether to:

- Allow the traffic.
- Deny the traffic.
- Translate the destination IP address or port.
- Log the traffic for monitoring and investigation.

**Simple example:**

Suppose you have three Azure workloads:

- Web Server
- Application Server
- Database Server

You want:

- Web Server to access the internet only through an approved route.
- Application Server to communicate with the Database Server.
- Database Server to block direct internet access.
- All outbound traffic to be inspected centrally.

Azure Firewall helps implement these controls.

## **2. Where does Azure Firewall fit in Hub-and-Spoke architecture?**

Azure Firewall is commonly deployed in the **Hub VNet**, while application workloads are deployed in separate Spoke VNets.

[Hub-spoke network topology in Azure - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/2Zk0coapeuButqK3zrUMHyywEqn7JqZbnpKBWKqAHuY_hH_okcaxjdnwdtyU1FIc76YkBtm1etZzpyPRo5QtB0-gyfxOvc5QVc4ACn2RWpJ45s_5VH6bNzPpOUL6c6LcBMnh2vGapTzAGA_zAEs-carig0n8V2viFUlY-l1-LYQ?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke?utm_source=chatgpt.com)

```plaintext
                    Internet
                       |
                       |
                Azure Firewall
                       |
                 Hub VNet
                 /       \
                /         \
          Spoke VNet 1   Spoke VNet 2
             |               |
          Web App        Application
                             |
                          Database
```

The Hub VNet provides central network security, connectivity, and shared services. Spokes host individual workloads.

**Important:** Deploying Azure Firewall in the Hub does not automatically force Spoke traffic through it. You normally configure User Defined Routes (UDRs) and the required network rules and policies.

## **3. Important features of Azure Firewall**

| Feature                           | What it means                                                               |
| --------------------------------- | --------------------------------------------------------------------------- |
| Fully managed                     | Microsoft manages the underlying infrastructure.                            |
| Stateful inspection               | Tracks active connections and allows return traffic for permitted sessions. |
| High availability                 | Built-in availability; you don't manage firewall VMs.                       |
| Scalability                       | Scales according to traffic and SKU capabilities.                           |
| Centralised security              | One firewall can protect multiple connected VNets.                          |
| Network and application filtering | Controls traffic using IPs, ports, protocols and application destinations.  |
| Threat intelligence               | Can detect or block traffic to and from known malicious destinations.       |
| Logging                           | Sends firewall activity to Azure Monitor destinations.                      |

Azure Firewall is a **stateful firewall-as-a-service**. It supports traffic inspection for both north-south and east-west traffic.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **North-South vs East-West traffic**

**North-South traffic:** Traffic entering or leaving your Azure environment.

Example:

- Azure VM accessing the internet.
- Internet user accessing a public service hosted in Azure.
- Azure workload communicating with an on-premises data centre.

**East-West traffic:** Traffic moving between internal network segments.

Example:

- Spoke 1 communicating with Spoke 2.
- Web server communicating with application server.
- Application server communicating with database server.

Azure Firewall can inspect both types, provided routing sends the traffic through it.

## **4. Azure Firewall SKUs**

Azure Firewall has three main SKUs:

- Basic
- Standard
- Premium

[Azure Firewall Basic SKU is now Available in Public Preview | Microsoft Community Hub](https://images.openai.com/static-rsc-4/sI_0r-tpeSGMG19y1__PX29hWVYD1oaDc-DdWP8hhxuIQ162KA-QfL4Mif9JnMoWORu0R4jyBxLCsEjaMN1azGAu0kpA1QxpjpEuY7L_XQoG7SYaelIqhMP6HlyBt6-kjIeYTJNhutHBVaH3twnQwMkhN6tuSbsa8VQJXsc3aL4?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/azure-firewall-basic-sku-is-now-available-in-public-preview/3677670?utm_source=chatgpt.com)

| Capability                     | Basic      | Standard       | Premium        |
| ------------------------------ | ---------- | -------------- | -------------- |
| Stateful firewall              | Yes        | Yes            | Yes            |
| Network rules                  | Yes        | Yes            | Yes            |
| Application rules              | Yes        | Yes            | Yes            |
| DNAT                           | Yes        | Yes            | Yes            |
| Threat intelligence            | Alert only | Alert and deny | Alert and deny |
| DNS proxy                      | No         | Yes            | Yes            |
| Web categories                 | No         | Yes            | Yes            |
| IDPS                           | No         | No             | Yes            |
| TLS inspection                 | No         | No             | Yes            |
| URL path filtering             | No         | No             | Yes            |
| Approximate maximum throughput | 250 Mbps   | 30 Gbps        | 100 Gbps       |

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

**When should you use each SKU?**

- **Basic:** Small environments, development and testing, and workloads with modest traffic requirements.
- **Standard:** General enterprise production environments requiring threat intelligence, DNS proxy and web categories.
- **Premium:** Sensitive workloads requiring advanced threat detection, TLS inspection and IDPS.

For an interview, remember:

- Standard provides enterprise-level network security.
- Premium adds advanced security inspection capabilities.
- Basic is designed for smaller workloads.

These are published capability limits, not guaranteed throughput for every workload. Always check the regional availability and pricing before deployment. [Compare Azure Firewall SKUs](https://learn.microsoft.com/en-us/azure/firewall/choose-firewall-sku?utm_source=chatgpt.com).

## **5. Azure Firewall architecture and deployment**

Azure Firewall is deployed inside a dedicated subnet in a Virtual Network.

The dedicated subnet must be named exactly:

AzureFirewallSubnet

Example:

```plaintext
Hub-VNet: 10.0.0.0/16
       |
       |
  AzureFirewallSubnet
       |
  Azure Firewall
       |
  Firewall Public IP
```

### **Important subnet requirements**

- The subnet name must be `AzureFirewallSubnet`.
- The subnet must be at least `/26`.
- The firewall must be deployed in the same VNet as this subnet.
- Do not deploy application VMs inside this subnet.
- Keep the firewall subnet dedicated to Azure Firewall.

For Basic deployments, additional management subnet requirements can apply. Follow the deployment-mode requirements for your selected SKU. [Azure Firewall deployment guide](https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal?utm_source=chatgpt.com).

### **Example IP planning**

| Resource            | CIDR / IP         |
| ------------------- | ----------------- |
| Hub VNet            | 10.0.0.0/16       |
| AzureFirewallSubnet | 10.0.0.0/26       |
| Firewall private IP | Example: 10.0.0.4 |
| Spoke 1 VNet        | 10.1.0.0/16       |
| Spoke 2 VNet        | 10.2.0.0/16       |

The firewall private IP is used as the next hop in UDRs when routing traffic through the firewall.

## **6. Azure Firewall rule types**

This is one of the most important interview topics.

Azure Firewall supports three main rule types:

1. DNAT Rules
2. Network Rules
3. Application Rules

[Introducing XFF header for Azure Firewall: Gain crucial insights to help stay secure | Microsoft Community Hub](https://images.openai.com/static-rsc-4/bWzaRDgmcxSgulBGdKznMOLeHYwRQX7divBUUjVHm-T_uCE8vWbJCIdIa-vS4trPFzTWX9pVrjWGgKw0kFrxoghA5WZ3kNL-DwplQ_DNSXzmDDVs6CI-LyG4Q_c3DTmn255dn3HJFbKhGXnCdUj0OgJXfFRWrc4q7-r_wwvQUHw?purpose=inline)

[techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/introducing-xff-header-for-azure-firewall-gain-crucial-insights-to-help-stay-sec/4405498?utm_source=chatgpt.com)

### **A. DNAT Rules – Destination Network Address Translation**

DNAT is used for inbound connectivity.

It translates a public destination IP address and port into a private destination IP address and port.

**Example scenario:**

You have a web server in Azure:

- Firewall public IP: `20.10.10.10`
- Web server private IP: `10.1.1.4`
- Web server port: `80`

You want external users to access your web server.

```plaintext
Internet User
     |
     | HTTP request
     v
20.10.10.10:80
     |
     v
Azure Firewall
     |
     | DNAT translation
     v
10.1.1.4:80
     |
     v
Azure Web Server
```

DNAT rule:

| Setting            | Value              |
| ------------------ | ------------------ |
| Source             | Internet           |
| Destination        | Firewall public IP |
| Destination port   | 80                 |
| Protocol           | TCP                |
| Translated address | 10.1.1.4           |
| Translated port    | 80                 |
| Action             | DNAT               |

**Remember:** DNAT = Public IP to Private IP for inbound access.

### **B. Network Rules**

Network rules control traffic based on:

- Source IP address
- Destination IP address
- Protocol
- Destination port

These rules operate mainly at Layers 3 and 4.

**Example scenario:**

Your application server needs to connect to a database server on port 1433.

| Setting          | Value       |
| ---------------- | ----------- |
| Source           | 10.1.1.0/24 |
| Destination      | 10.2.1.4    |
| Protocol         | TCP         |
| Destination port | 1433        |
| Action           | Allow       |

Traffic flow:

```plaintext
Application Server
   10.1.1.4
       |
       | TCP 1433
       v
Azure Firewall
       |
       | Network Rule: Allow
       v
Database Server
   10.2.1.4
```

**Remember:** Network Rules = IP + Port + Protocol.

### **C. Application Rules**

Application rules control outbound access using application-level destinations, such as Fully Qualified Domain Names (FQDNs).

An FQDN is a complete domain name.

Examples:

- `www.microsoft.com`
- `login.microsoftonline.com`
- `management.azure.com`

**Example scenario:**

Your Azure VM should access only Microsoft's website over HTTPS.

| Setting          | Value              |
| ---------------- | ------------------ |
| Source           | 10.1.1.0/24        |
| Protocol         | HTTPS              |
| Destination type | FQDN               |
| Destination      | www\.microsoft.com |
| Action           | Allow              |

Traffic flow:

```plaintext
Azure VM
   |
   | HTTPS request
   v
Azure Firewall
   |
   | Application Rule
   | Allow www.microsoft.com
   v
Internet
```

**Remember:** Application Rules = FQDN-based application access.

### **DNAT vs Network vs Application Rules**

| Rule type   | Main purpose                    | Example                  |
| ----------- | ------------------------------- | ------------------------ |
| DNAT        | Inbound traffic translation     | Internet to Azure VM     |
| Network     | IP, port and protocol filtering | VM to SQL Server on 1433 |
| Application | FQDN-based filtering            | VM to microsoft.com      |

### **Rule processing order**

For Firewall Policy, the broad processing order is:

**1. DNAT Rules**

Inbound destination translation

**2. Network Rules**

IP, protocol and port filtering

**3. Application Rules**

FQDN and application filtering

Rules are terminating: once a matching rule determines the action, further rule evaluation stops. Rule collection groups and collections also have their own priorities. Lower numerical priority values are evaluated first within their respective priority levels.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **7. Azure Firewall Policy**

Azure Firewall Policy is the central place where you define and manage firewall security rules and settings.

Instead of maintaining individual rules separately on every firewall, you can use a common policy.

It contains:

- DNAT rule collections
- Network rule collections
- Application rule collections
- Threat intelligence settings
- DNS settings
- TLS inspection settings (Premium)
- IDPS settings (Premium)

### **Example**

Suppose your company has three environments:

```plaintext
              Firewall Policy
                    |
          ---------------------
          |         |         |
        Dev       Test       Prod
          |         |         |
       Firewall  Firewall  Firewall
```

You can use central policy management to maintain consistent security controls.

### **Parent and child policies**

Azure Firewall Policy supports hierarchical inheritance.

```plaintext
       Parent Policy
       (Company Rules)
              |
       ----------------
       |              |
   Child Policy   Child Policy
      Dev            Prod
```

- Parent policy: Common organisational security rules.
- Child policy: Environment-specific rules.

This helps separate centrally managed security requirements from workload-specific requirements.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **8. Azure Firewall – SNAT vs DNAT**

You should understand both concepts clearly.

### **SNAT – Source Network Address Translation**

SNAT changes the source IP address of outgoing traffic.

**Example:**

Your Azure VM has a private IP address:

`10.1.1.4`

It wants to access the internet.

```plaintext
Azure VM
10.1.1.4
     |
     v
Azure Firewall
     |
     | SNAT
     v
Firewall Public IP
20.10.10.10
     |
     v
Internet
```

The destination website sees the firewall's public IP as the source address.

**Remember:** SNAT = Private source IP to public source IP for outbound connectivity.

### **DNAT – Destination Network Address Translation**

DNAT changes the destination IP address.

```plaintext
Internet User
     |
     v
Firewall Public IP
20.10.10.10
     |
     | DNAT
     v
Private VM
10.1.1.4
```

**Remember:** DNAT = Public destination IP to private destination IP for inbound connectivity.

| SNAT                                     | DNAT                                           |
| ---------------------------------------- | ---------------------------------------------- |
| Changes source IP                        | Changes destination IP                         |
| Commonly used for outbound traffic       | Commonly used for inbound traffic              |
| Private source becomes translated source | Public destination becomes private destination |

**Interview question: Does Azure Firewall automatically perform SNAT?**

Yes. Azure Firewall performs SNAT for outbound internet traffic using its public IP addresses. There are specific exceptions and considerations, especially for private destinations and network rules. Review the [Azure Firewall SNAT documentation](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range?utm_source=chatgpt.com) for the details.

## **9. UDR – Routing traffic through Azure Firewall**

This is particularly important when working with Hub-and-Spoke architecture.

Remember:

**Creating VNet Peering alone does not force traffic through Azure Firewall.**

You need to configure User Defined Routes (UDRs).

### **Scenario**

You have:

- Hub VNet: `10.0.0.0/16`
- Spoke VNet: `10.1.0.0/16`
- Firewall private IP: `10.0.0.4`

You want all internet-bound traffic from the Spoke to pass through Azure Firewall.

Create a route table with this route:

| Setting          | Value             |
| ---------------- | ----------------- |
| Address prefix   | `0.0.0.0/0`       |
| Next hop type    | Virtual appliance |
| Next hop address | `10.0.0.4`        |

Traffic flow:

```plaintext
Spoke VM
   |
   | Internet request
   v
Route Table (UDR)
   |
   | 0.0.0.0/0
   v
Azure Firewall
10.0.0.4
   |
   | Inspect traffic
   v
Internet
```

### **What does 0.0.0.0/0 mean?**

It represents all IPv4 destinations.

So when you configure:

```plaintext
Address Prefix: 0.0.0.0/0
Next Hop Type: Virtual Appliance
Next Hop IP: 10.0.0.4
```

You are effectively saying:

"Send traffic destined for any IPv4 address through this firewall, unless a more specific route takes precedence."

### **Important routing considerations**

- Associate the route table with the correct Spoke subnet.
- Ensure the firewall can reach the destination.
- Configure the necessary firewall rules.
- Check return routing to avoid asymmetric traffic.
- Consider special routes for private endpoints and on-premises connectivity.

## **10. Threat Intelligence**

Azure Firewall integrates with Microsoft's threat intelligence feeds.

It helps identify connections to known malicious IP addresses and domains.

For example:

Suppose an Azure VM attempts to connect to a known malicious website.

```plaintext
Azure VM
   |
   | Request to malicious domain
   v
Azure Firewall
   |
   | Threat Intelligence check
   v
Known malicious destination
   |
   X
   Blocked (if configured to deny)
```

Threat Intelligence modes include:

- **Off:** Threat intelligence filtering is disabled.
- **Alert:** Suspicious traffic is logged and generates alerts.
- **Alert and Deny:** Suspicious traffic is logged and blocked.

Basic supports alert-only mode, while Standard and Premium support alert and deny.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **11. IDPS – Intrusion Detection and Prevention System**

IDPS is an advanced security feature available in Azure Firewall Premium.

IDPS monitors network traffic and looks for suspicious patterns associated with attacks.

Examples include:

- Known exploit patterns.
- Malicious traffic signatures.
- Suspicious network activity.
- Known attack techniques.

Two important modes:

| Mode       | Meaning                                              |
| ---------- | ---------------------------------------------------- |
| Detection  | Identifies suspicious activity and generates alerts. |
| Prevention | Identifies and blocks suspicious activity.           |

**Simple example:**

```plaintext
Azure VM
   |
   v
Azure Firewall Premium
   |
   v
IDPS Inspection
   |
   | Suspicious traffic detected
   |
   X
Traffic blocked
```

IDPS uses signatures to detect known attack patterns. It is not a replacement for endpoint protection or application security.

## **12. TLS Inspection**

TLS encrypts communication between a client and a server.

For example:

```plaintext
Azure VM -------- HTTPS -------- Website
```

Because HTTPS traffic is encrypted, a normal network inspection cannot see its complete application content.

Azure Firewall Premium supports outbound TLS inspection.

### **How does it work?**

```plaintext
Azure VM
   |
   | Encrypted HTTPS
   v
Azure Firewall Premium
   |
   | Decrypt and inspect
   |
   | Re-encrypt
   v
Destination Website
```

The firewall establishes separate TLS connections with the client and the destination server.

**Important considerations:**

- TLS inspection requires certificate configuration and trust on client devices.
- Some applications may not work correctly with TLS inspection.
- Certificate pinning and unsupported TLS scenarios need consideration.
- Privacy and compliance requirements must be evaluated before enabling inspection.

TLS inspection is available in Premium, not Basic or Standard.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **13. DNS Proxy**

DNS stands for Domain Name System.

It translates domain names into IP addresses.

For example:

```plaintext
www.microsoft.com
       |
       v
DNS Server
       |
       v
IP Address
```

Azure Firewall Standard and Premium support DNS Proxy.

### **Why is DNS Proxy important?**

Suppose you create an Application Rule allowing:

`www.microsoft.com`

The firewall needs DNS resolution to identify the destination IP address.

With DNS Proxy enabled:

```plaintext
Azure VM
   |
   | DNS Query
   v
Azure Firewall
   |
   | Forward DNS query
   v
Configured DNS Server
   |
   v
Resolved IP Address
```

Benefits:

- Centralised DNS resolution.
- Helps maintain consistent FQDN filtering.
- Supports custom DNS server configurations.
- Helps prevent inconsistencies between workload DNS resolution and firewall FQDN resolution.

**Interview question: Is DNS Proxy available in Basic?**

No. It is available in Standard and Premium.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **14. Azure Firewall vs NSG vs WAF**

This is a very common interview question.

| Feature                      | Azure Firewall               | NSG                             | WAF                               |
| ---------------------------- | ---------------------------- | ------------------------------- | --------------------------------- |
| Full name                    | Azure Firewall               | Network Security Group          | Web Application Firewall          |
| Main purpose                 | Network traffic security     | Network access control          | Web application protection        |
| OSI layers                   | L3–L7 capabilities           | Mainly L3/L4                    | L7                                |
| FQDN filtering               | Yes, through supported rules | No                              | Not its primary purpose           |
| IP/port filtering            | Yes                          | Yes                             | Not its primary purpose           |
| SQL injection protection     | Not its primary purpose      | No                              | Yes                               |
| Centralised network security | Yes                          | Limited to associated resources | Protects web applications         |
| Common deployment            | Hub VNet                     | Subnet/NIC                      | Application Gateway or Front Door |

### **Simple example**

Imagine hosting an e-commerce application in Azure.

- **NSG:** Controls whether the web subnet can communicate with the application subnet.
- **Azure Firewall:** Controls whether your workloads can access approved external destinations and networks.
- **WAF:** Protects your web application against attacks such as SQL injection and cross-site scripting.

[Why most Azure network breaches are not caused by missing controls — but by misusing the wrong one. | by Swapnil Sonawane | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/tsAHXBgJ9RrXQK3PXUaZTe5iUUPNVYOGDyQiVzccQ3wp-KiGqGSAaBVMdELbpFH3__dWsZxzREkD0N8bc5ZBckdGxY1z0wmkIAg5lWtJOzb_b-qtUnJMubevCHUWZXmNONKt1Nw8wcF2yVMNLNnXusyDzxULEGROx6glIaEDUz8?purpose=inline)

[medium.com](https://medium.com/%40swapnilsonawane_81987/why-most-azure-network-breaches-are-not-caused-by-missing-controls-but-by-misusing-the-wrong-one-2fe395a8af99?utm_source=chatgpt.com)

**Remember:**

- NSG = Network-level access control.
- Azure Firewall = Centralised network traffic inspection and filtering.
- WAF = Web application protection.

## **15. Azure Firewall Manager**

Azure Firewall Manager is a central management service for managing Azure Firewall deployments and policies.

It helps manage:

- Multiple firewalls.
- Firewall policies.
- Central security rules.
- Hub-and-Spoke deployments.
- Secured Virtual Hubs in Azure Virtual WAN.

### **Example**

Suppose your organisation has Azure workloads in:

- North Europe
- West Europe
- Central India

You can use Azure Firewall Manager to manage firewall policies centrally across the environment.

[Azure Firewall Manager documentation](https://learn.microsoft.com/en-us/azure/firewall-manager/overview?utm_source=chatgpt.com).

## **16. Azure Firewall monitoring and troubleshooting**

Azure Firewall integrates with Azure Monitor.

You can send diagnostic logs to:

- Log Analytics Workspace
- Azure Storage Account
- Event Hubs

### **Important monitoring tools**

| Tool                    | Purpose                                   |
| ----------------------- | ----------------------------------------- |
| Azure Monitor           | Monitor firewall metrics and health       |
| Log Analytics           | Query firewall logs                       |
| Network Watcher         | Network connectivity troubleshooting      |
| Connection Troubleshoot | Identify connectivity issues              |
| Effective Routes        | Check the actual routing configuration    |
| Next Hop                | Identify where a packet will be forwarded |

### **Example troubleshooting scenario**

Your Azure VM cannot access the internet.

Follow this process:

1. Check whether the VM has a valid private IP.
2. Check whether the subnet has the correct UDR.
3. Confirm that the next hop is Azure Firewall.
4. Verify the firewall's network or application rules.
5. Check DNS resolution.
6. Check NSG rules.
7. Review firewall logs in Log Analytics.

### **Example KQL query**

You can query Azure Firewall network rule logs in Log Analytics, provided the corresponding diagnostic category is enabled and logs are collected in the resource-specific table.

```kusto
AZFWNetworkRule
| where TimeGenerated > ago(1h)
| project TimeGenerated,
          SourceIp,
          DestinationIp,
          DestinationPort,
          Protocol,
          Action
| order by TimeGenerated desc
```

For application rule logs:

```kusto
AZFWApplicationRule
| where TimeGenerated > ago(1h)
| project TimeGenerated,
          SourceIp,
          Fqdn,
          Action
| order by TimeGenerated desc
```

Note: Table and field availability depends on the diagnostic settings and logging destination configuration.

## **17. Azure Firewall using Terraform**

Now let's connect the concepts with practical DevOps implementation.

Since you're learning Azure infrastructure automation using Terraform, understanding these resources is important.

### **Terraform resources**

| Terraform resource                              | Purpose                     |
| ----------------------------------------------- | --------------------------- |
| `azurerm_public_ip`                             | Creates firewall public IP  |
| `azurerm_virtual_network`                       | Creates the Hub VNet        |
| `azurerm_subnet`                                | Creates AzureFirewallSubnet |
| `azurerm_firewall`                              | Deploys Azure Firewall      |
| `azurerm_firewall_policy`                       | Creates Firewall Policy     |
| `azurerm_firewall_policy_rule_collection_group` | Defines firewall rules      |
| `azurerm_route_table`                           | Creates UDR                 |
| `azurerm_subnet_route_table_association`        | Associates UDR with subnet  |

### **Example architecture**

```plaintext
Resource Group
     |
     v
Hub VNet
     |
     |---- AzureFirewallSubnet
     |          |
     |      Azure Firewall
     |          |
     |      Public IP
     |
     |---- Spoke VNet
                |
             VM Subnet
                |
             Linux VM
                |
             Route Table
                |
             Firewall IP
```

### **Step 1: Create a Public IP**

```hcl
resource "azurerm_public_ip" "firewall_pip" {
  name                = "pip-azure-firewall"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  allocation_method = "Static"
  sku               = "Standard"
}
```

### **Step 2: Create Azure Firewall Subnet**

```hcl
resource "azurerm_subnet" "firewall_subnet" {
  name                 = "AzureFirewallSubnet"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.hub.name
  address_prefixes     = ["10.0.0.0/26"]
}
```

### **Step 3: Create Firewall Policy**

```hcl
resource "azurerm_firewall_policy" "policy" {
  name                = "afw-policy"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location

  sku = "Standard"
}
```

### **Step 4: Deploy Azure Firewall**

```hcl
resource "azurerm_firewall" "firewall" {
  name                = "azure-firewall"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  sku_name           = "AZFW_VNet"
  sku_tier           = "Standard"
  firewall_policy_id = azurerm_firewall_policy.policy.id

  ip_configuration {
    name                 = "firewall-ipconfig"
    subnet_id            = azurerm_subnet.firewall_subnet.id
    public_ip_address_id = azurerm_public_ip.firewall_pip.id
  }
}
```

### **Step 5: Create a Route Table**

```hcl
resource "azurerm_route_table" "spoke_rt" {
  name                = "spoke-route-table"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  route {
    name                   = "default-to-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = azurerm_firewall.firewall.ip_configuration[0].private_ip_address
  }
}
```

### **Step 6: Associate Route Table with Spoke Subnet**

```hcl
resource "azurerm_subnet_route_table_association" "spoke_association" {
  subnet_id      = azurerm_subnet.spoke_subnet.id
  route_table_id = azurerm_route_table.spoke_rt.id
}
```

These are illustrative resource snippets. They assume the referenced Resource Group, Hub VNet, Spoke VNet and subnet resources already exist. Add firewall rule collections, required peering, diagnostics and any other required connectivity configuration before testing traffic.

**Terraform learning exercise:** Deploy a Standard Firewall, create an outbound application rule allowing `www.microsoft.com`, and route a Spoke VM's internet traffic through the firewall.

Official documentation: [Terraform Azure Firewall resource](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/firewall?utm_source=chatgpt.com).

## **18. Azure Firewall best practices**

1. Deploy Azure Firewall in a dedicated Hub VNet for centralised security.
2. Use Firewall Policy instead of managing individual firewall rules independently.
3. Apply UDRs to route the required Spoke traffic through the firewall.
4. Use separate rules for different workloads and environments.
5. Follow least-privilege access principles.
6. Enable diagnostic settings and monitor firewall logs.
7. Use Premium when TLS inspection and IDPS are required.
8. Plan IP address ranges carefully to avoid overlapping networks.
9. Review firewall rule priorities regularly.
10. Monitor traffic volume and cost.
11. Use Terraform to maintain repeatable and version-controlled configurations.
12. Test routing and return paths before deploying production workloads.

## **19. Important Azure Firewall interview questions**

**Q1. What is Azure Firewall?**

Azure Firewall is a fully managed, stateful network security service used to protect Azure resources by filtering inbound, outbound and internal network traffic.

**Q2. Is Azure Firewall stateful or stateless?**

Stateful. It tracks active connections and allows legitimate return traffic.

**Q3. What are the three Azure Firewall SKUs?**

Basic, Standard and Premium.

**Q4. What are the three main firewall rule types?**

DNAT, Network and Application Rules.

**Q5. What is the difference between DNAT and SNAT?**

DNAT changes the destination IP address, whereas SNAT changes the source IP address.

**Q6. What is AzureFirewallSubnet?**

It is the dedicated subnet required to deploy Azure Firewall inside a VNet. Its minimum size is `/26`.

**Q7. What is the difference between NSG and Azure Firewall?**

NSG provides network access control at the subnet or NIC level. Azure Firewall provides centrally managed, stateful traffic inspection and filtering with additional application-level capabilities.

**Q8. Can Azure Firewall inspect traffic between two Spokes?**

Yes. However, routing must direct the traffic through the firewall, and the firewall must have appropriate rules.

**Q9. What is UDR?**

User Defined Route allows administrators to control network traffic routing by defining custom routes.

**Q10. What does 0.0.0.0/0 mean?**

It represents all IPv4 destinations.

**Q11. What is IDPS?**

Intrusion Detection and Prevention System. It detects and can block suspicious network traffic. It is available in Azure Firewall Premium.

**Q12. What is TLS Inspection?**

It decrypts encrypted traffic for inspection and then re-encrypts it. Azure Firewall Premium supports this capability.

**Q13. What is DNS Proxy?**

It allows Azure Firewall to receive DNS queries from workloads and forward them to configured DNS servers. It is supported in Standard and Premium.

**Q14. What is Azure Firewall Policy?**

It is a central management mechanism for configuring firewall rules and security settings.

**Q15. Does VNet Peering automatically route all traffic through Azure Firewall?**

No. You generally need UDRs to direct the required traffic through the firewall.

**Q16. What happens if no firewall rule matches?**

The traffic is denied by default.

**Q17. Can Azure Firewall protect workloads across multiple VNets?**

Yes. It can protect multiple connected VNets through a Hub-and-Spoke architecture.

**Q18. What is the difference between Azure Firewall and WAF?**

Azure Firewall protects network connectivity, while WAF protects web applications against application-layer attacks.

## **20. Practical learning roadmap**

I recommend completing these exercises in order:

## **Azure Firewall hands-on lab**

**Your lab progress**

0/12 completed

Understand Azure Firewall architecture and SKUs

Deploy a Hub VNet and AzureFirewallSubnet

Create an Azure Firewall Public IP

Deploy Azure Firewall using Terraform

Create a Firewall Policy

Create an Application Rule for www\.microsoft.com

Create a Network Rule for SSH or RDP

Deploy a Spoke VM

Create a UDR pointing to the Firewall private IP

Associate the UDR with the Spoke subnet

Test allowed and blocked internet traffic

Enable diagnostic settings and analyse logs

## **21. Official Microsoft learning resources**

1. [Azure Firewall overview](https://learn.microsoft.com/en-us/azure/firewall/overview?utm_source=chatgpt.com)
2. [Choose the right Azure Firewall SKU](https://learn.microsoft.com/en-us/azure/firewall/choose-firewall-sku?utm_source=chatgpt.com)
3. [Azure Firewall rule processing](https://learn.microsoft.com/azure/firewall/rule-processing?wt.mc_id=zerotrustrecommendations_automation_content_cnl_csasci\&utm_source=chatgpt.com)
4. [Azure Firewall Policy overview](https://learn.microsoft.com/en-in/azure/firewall-manager/policy-overview?utm_source=chatgpt.com)
5. [Azure Firewall FAQ](https://learn.microsoft.com/en-us/azure/firewall/firewall-faq?WT.mc_id=AZ-MVP-5003548\&utm_source=chatgpt.com)

## **What you should remember for interviews**

**Azure Firewall in one minute**

- Managed, stateful firewall service.
- Usually deployed in Hub VNet.
- Dedicated subnet: `AzureFirewallSubnet` (`/26` minimum).
- Three SKUs: Basic, Standard and Premium.
- Three major rule types: DNAT, Network and Application.
- SNAT handles source translation; DNAT handles destination translation.
- UDR routes traffic through the firewall.
- Premium supports IDPS and TLS inspection.
- Firewall Policy provides centralised rule management.
