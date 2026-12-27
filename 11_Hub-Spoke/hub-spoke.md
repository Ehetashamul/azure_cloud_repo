# **Azure Hub-and-Spoke Network Architecture – Complete Notes**

Beginner to Advanced | Azure Networking | Enterprise Architecture | Azure Landing Zone | Terraform | DevOps

These notes cover Hub-and-Spoke architecture from basic networking concepts to enterprise implementation, including practical examples, Azure services, Terraform automation and interview questions.

# **Part 1: Understanding Hub-and-Spoke Architecture**

## **1. What is Hub-and-Spoke Architecture?**

Hub-and-Spoke is a network architecture in which one central Virtual Network (Hub VNet) connects with multiple independent Virtual Networks (Spoke VNets).

- **Hub:** Central network that provides shared networking and security services.
- **Spokes:** Separate networks that host applications, workloads and resources.

The Hub acts as a central connectivity point, while Spokes communicate through the Hub when their traffic requires centralised inspection or shared services.

### **Simple real-world example**

Imagine a large organisation has three departments:

- HR Department.
- Finance Department.
- IT Department.

Each department has its own systems, but all departments need access to common services such as security, internet connectivity and centralised monitoring.

Instead of independently building all shared infrastructure for every department, the organisation creates one central network (Hub) and connects the department networks (Spokes) to it.

## **2. Hub-and-Spoke Architecture Diagram**

[Topologia de rede hub-spoke no Azure - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/k2MOZK1TeRP92c1BEqtKAntoOuRI1RGy8OaaeCZNMlGqIKJYiqV-4_n7NWSf_EUGSavVtQxveqyAvhk5rTNc9-6eHoRV9ibTxIdnkhNkNJeev3lqWoC4Iq93-Ruxd0dxIUPooFSfsf4iNBEaN0vUFvtgcxDsghFShAgsTXAlsxI?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/pt-br/azure/cloud-adoption-framework/ready/azure-best-practices/hub-spoke-network-topology?utm_source=chatgpt.com)

Conceptual architecture:

```plaintext
                    ON-PREMISES DATA CENTRE
                              |
                       VPN / ExpressRoute
                              |
                     +------------------+
                     |     HUB VNET     |
                     |                  |
                     |  Azure Firewall |
                     |  VPN Gateway     |
                     |  Azure Bastion   |
                     |  DNS Services    |
                     +------------------+
                         /     |     \
                        /      |      \
                       /       |       \
                 +--------+ +--------+ +--------+
                 | PROD   | |  DEV   | |  TEST  |
                 | SPOKE  | | SPOKE  | | SPOKE  |
                 |        | |        | |        |
                 | VMs    | | VMs    | | VMs    |
                 | AKS    | | App    | | SQL    |
                 | SQL    | | Service| | Test   |
                 +--------+ +--------+ +--------+
```

This is a conceptual design. Actual network traffic paths depend on peering, routing, firewall rules and gateway configuration.

## **3. Why Do We Need Hub-and-Spoke Architecture?**

Consider an organisation with 20 application teams.

Each team needs:

- Network connectivity.
- Internet access.
- Security inspection.
- On-premises connectivity.
- DNS resolution.
- Monitoring.

If every team creates its own firewall, VPN Gateway and networking infrastructure, it results in:

1. Increased infrastructure costs.
2. Duplicate networking services.
3. Complex security management.
4. Difficult network monitoring.
5. Inconsistent configurations.

Hub-and-Spoke solves these problems by centralising shared networking services.

## **4. Main Components**

| Component        | Responsibility                         |
| ---------------- | -------------------------------------- |
| Hub VNet         | Central network                        |
| Spoke VNet       | Hosts application workloads            |
| VNet Peering     | Connects Hub and Spoke networks        |
| Azure Firewall   | Centralised traffic inspection         |
| VPN Gateway      | Encrypted connectivity                 |
| ExpressRoute     | Private connectivity to Azure          |
| Azure Bastion    | Secure VM access                       |
| NSG              | Network traffic filtering              |
| Route Table      | Controls network routing               |
| Private DNS      | Internal DNS resolution                |
| Private Endpoint | Private connectivity to Azure services |

# **Part 2: Hub VNet – Detailed Explanation**

## **5. What is Hub VNet?**

Hub VNet is the central Virtual Network in the Hub-and-Spoke architecture.

It provides shared networking services to multiple connected Spoke VNets.

### **Common Hub VNet services**

**1. Azure Firewall**

Used to inspect and control network traffic.

Example: Control outbound internet traffic from all connected Spokes.

**2. VPN Gateway**

Provides encrypted connectivity between Azure and on-premises networks using VPN tunnels.

**3. ExpressRoute Gateway**

Connects an on-premises network to Azure through a private connectivity provider.

**4. Azure Bastion**

Allows administrators to connect to Azure Virtual Machines securely without exposing their management ports directly to the public internet.

**5. DNS Infrastructure**

Provides centralised DNS resolution for connected networks.

**6. Shared Monitoring**

Provides centralised logging, monitoring and network diagnostics.

## **6. Hub VNet Subnet Design**

A Hub VNet commonly contains dedicated subnets for its networking services.

Example:

```plaintext
Hub-VNet: 10.0.0.0/16
    |
    |--- AzureFirewallSubnet
    |       10.0.1.0/24
    |
    |--- GatewaySubnet
    |       10.0.2.0/24
    |
    |--- AzureBastionSubnet
    |       10.0.3.0/26
    |
    |--- SharedServicesSubnet
            10.0.4.0/24
```

Illustrative IP addressing only. Subnet sizes must meet the current requirements of the relevant Azure service.

### **Important subnet names**

| Subnet               | Purpose                                      |
| -------------------- | -------------------------------------------- |
| AzureFirewallSubnet  | Required subnet for Azure Firewall           |
| GatewaySubnet        | Required subnet for VPN/ExpressRoute gateway |
| AzureBastionSubnet   | Required subnet for Azure Bastion            |
| SharedServicesSubnet | Hosts supported shared infrastructure        |

**Interview point:** Azure reserves certain subnet names for specific managed services. For example, AzureFirewallSubnet, GatewaySubnet and AzureBastionSubnet must use their required names.

# **Part 3: Spoke VNet – Detailed Explanation**

## **7. What is Spoke VNet?**

A Spoke VNet is an independent Virtual Network connected to the Hub VNet.

It hosts application-specific workloads.

An organisation can create different Spokes based on:

- Environment.
- Application.
- Business department.
- Project.
- Security requirements.

### **Example**

```plaintext
                    HUB VNET
                  10.0.0.0/16
                       |
          +------------+------------+
          |            |            |
          |            |            |
      PROD SPOKE   DEV SPOKE    TEST SPOKE
      10.1.0.0/16  10.2.0.0/16  10.3.0.0/16
          |            |            |
       Web App        VM           SQL
       Database       AKS          Test VM
       AKS             |
```

### **Benefits of Spoke VNets**

1. Workload isolation.
2. Independent network management.
3. Better security segmentation.
4. Separate development and production environments.
5. Easier scalability.
6. Centralised shared services through the Hub.

## **8. Why should Spokes be separated?**

Suppose an organisation has Production and Development workloads.

If both run in the same network without proper segmentation, an accidental configuration change in Development could affect Production.

By creating separate Spoke VNets, the organisation can apply independent:

- NSGs.
- Route tables.
- Network policies.
- Access controls.
- Firewall rules.

**Remember:** VNet separation improves isolation, but it does not automatically guarantee security. Peering, routing, NSGs and firewall policies must also be configured correctly.

# **Part 4: VNet Peering – Connecting Hub and Spokes**

## **9. What is VNet Peering?**

VNet Peering is a networking feature that connects two Azure Virtual Networks through Microsoft's backbone network.

It allows resources in peered VNets to communicate using private IP addresses.

### **Example**

We have:

```plaintext
Hub VNet:       10.0.0.0/16
Production:     10.1.0.0/16
Development:    10.2.0.0/16
Testing:        10.3.0.0/16
```

We create the following peerings:

```plaintext
                 HUB VNET
                    |
          +---------+---------+
          |         |         |
          |         |         |
        PROD       DEV       TEST
        SPOKE     SPOKE      SPOKE
```

Now the Hub and each Spoke have network connectivity through their respective peering relationships.

## **10. Important characteristics of VNet Peering**

**1. Private connectivity**

Communication uses private IP addresses.

**2. Low latency**

Traffic travels over Microsoft's backbone network.

**3. No VPN Gateway required for ordinary VNet peering**

Peering does not require an internet-based VPN tunnel.

**4. Non-transitive by default**

This is extremely important.

Suppose:

- Hub is peered with Production.
- Hub is peered with Development.
- Production and Development are not directly peered.

Production cannot automatically communicate with Development just because both connect to Hub.

This is called non-transitive peering.

[Azure virtual datacenter HUB-Spoke Model: A network perspective - Argon Systems](https://images.openai.com/static-rsc-4/B1bF-utGi8TyBVJdxoBvxnM3v2I-6a0loikpEx610iqMB5PfuqbHbvLigxGzKlbPkvE1vHf4aInoyisp18meR0T7TiTUrU5HWVhp2PJfTogBsAB1lNUrUZzQMTUUHtu2VOFxEtszD1sD4db1D5aj8kP7WxM7cshlRZTWbz25X6g?purpose=inline)

[argonsys.com](https://argonsys.com/microsoft-cloud/library/microsoft-azure-virtual-datacenter-hub-spoke-model-a-network-perspective-cloud-azure-security/?utm_source=chatgpt.com)

## **11. Allow Gateway Transit and Use Remote Gateways**

These two peering settings are important in enterprise networking.

### **Allow Gateway Transit**

Configured on the Hub side.

It allows a peered VNet to use the Hub's VPN or ExpressRoute Gateway for connectivity to external networks.

### **Use Remote Gateways**

Configured on the Spoke side.

It allows the Spoke to use the Hub's gateway.

### **Example**

An organisation has an on-premises data centre connected to Azure through a VPN Gateway in the Hub.

Production Spoke needs access to the on-premises database.

Instead of deploying a separate VPN Gateway in Production, it can use the Hub Gateway through gateway transit.

**Gateway transit configuration**

**Hub VNet**

VPN Gateway

Allow gateway transit

**Production Spoke**

Use remote gateways

**Important rules:**

- The Hub must have a supported gateway.
- The Hub peering must allow gateway transit.
- The Spoke peering must use the remote gateway.
- A Spoke using a remote gateway cannot have its own gateway in that configuration.
- Gateway transit is not a replacement for proper routing and firewall configuration.

# **Part 5: Traffic Flow in Hub-and-Spoke**

## **12. How does traffic flow?**

Understanding traffic flow is more important than memorising the architecture diagram.

Let's understand four scenarios.

### **Scenario 1: Spoke to Internet**

Production Spoke wants to access the internet.

A common enterprise design routes outbound traffic through Azure Firewall in the Hub.

[Hub and Spoke Architecture on Azure | by Shruti Pal | Medium](https://images.openai.com/static-rsc-4/UJ9lKvEGZSrwtIqFgqFGEUIqSOO5i606Rq6jOwM3303fqMFUxpRFIX-X-sdslraSDdIm_q1LYIXowfKwemAYsgFzwAbawbExE_5EMQOJN1sccBTfl1ejwCvo3O5Z-5MWDt1iWTQhOJIIWkwAmRwIMSvTvjmXPXcLLejPjCeWKQE?purpose=inline)

[medium.com](https://medium.com/%40shrutipal700/hub-and-spoke-architecture-on-azure-23f86f05c299?utm_source=chatgpt.com)

Traffic flow:

```plaintext
Production VM
      |
      |
Spoke Route Table
      |
      |
Azure Firewall (Hub)
      |
      |
Internet
```

Steps:

1. VM sends outbound traffic.
2. Route Table identifies the next hop.
3. Traffic is forwarded to Azure Firewall.
4. Firewall evaluates the configured rules.
5. Allowed traffic proceeds to the internet.

This design is called **centralised egress**.

### **Scenario 2: Spoke to On-Premises**

Production Spoke needs to access an on-premises database.

```plaintext
Production VM
      |
      |
Hub Azure Firewall
      |
      |
VPN Gateway / ExpressRoute
      |
      |
On-Premises Database
```

Steps:

1. VM sends traffic to the on-premises destination.
2. Spoke routing sends traffic through the Hub.
3. Firewall evaluates the traffic.
4. Hub Gateway forwards the traffic towards the on-premises network.
5. On-premises network receives the traffic.

The return route must also be configured correctly.

### **Scenario 3: Spoke to Spoke**

Production Spoke wants to communicate with Development Spoke.

A common design is to route traffic through the Hub Firewall.

```plaintext
Production Spoke
       |
       |
   Hub Firewall
       |
       |
Development Spoke
```

Steps:

1. Production sends traffic towards Development.
2. UDR forwards it to Hub Firewall.
3. Firewall inspects the traffic.
4. Firewall forwards permitted traffic to Development.
5. Development receives the request.

This requires appropriate peering, routing and firewall configuration.

### **Scenario 4: Spoke to Shared Services**

Production Spoke needs to access a shared DNS or monitoring service hosted in the Hub.

```plaintext
Production Spoke
       |
       |
     Hub VNet
       |
       |
 Shared Services
```

This can use Hub-Spoke peering and appropriate NSG and routing configuration.

## **13. What is Forced Tunnelling?**

Forced tunnelling means directing traffic through a designated network path instead of allowing it to use a direct route.

In a Hub-and-Spoke architecture, organisations commonly route Spoke outbound traffic through the central Hub Firewall.

Example:

```plaintext
Address Prefix: 0.0.0.0/0
Next Hop Type: Virtual Appliance
Next Hop Address: 10.0.1.4
```

Here:

- `0.0.0.0/0` represents the default IPv4 route.
- Virtual Appliance represents the next-hop type.
- `10.0.1.4` represents the Azure Firewall private IP.

**Important distinction:** Routing all internet-bound traffic through Azure Firewall is often called centralised egress or forced tunnelling in general architectural discussions. Azure VPN Gateway's specific Forced Tunneling feature is a separate configuration for directing internet-bound traffic through an on-premises network.

# **Part 6: Azure Firewall, NSG and Route Tables**

## **14. Azure Firewall in Hub-and-Spoke**

Azure Firewall is a managed, stateful network security service.

It provides centralised traffic inspection and control.

### **Main capabilities**

- Network rules.
- Application rules.
- NAT rules.
- Threat intelligence.
- Centralised traffic filtering.
- Logging and monitoring.

### **Example**

Suppose the Development Spoke needs to access only:

- Microsoft package repositories.
- Approved application APIs.
- Internal corporate services.

Azure Firewall can enforce appropriate outbound traffic rules.

### **Azure Firewall vs NSG**

| Azure Firewall                         | NSG                                                                 |
| -------------------------------------- | ------------------------------------------------------------------- |
| Managed firewall service               | Network security rules                                              |
| Centralised traffic inspection         | Subnet or NIC-level filtering                                       |
| Network, application and NAT rules     | IP, protocol and port rules                                         |
| Supports centralised logging           | Supports NSG flow logging through supported monitoring integrations |
| Used for central security architecture | Used for network segmentation                                       |

## **15. What is a User Defined Route (UDR)?**

A User Defined Route is a custom route created to control network traffic.

Azure automatically creates system routes. UDRs allow administrators to override certain routing behaviour.

### **Common Next Hop Types**

| Next Hop                | Meaning                                          |
| ----------------------- | ------------------------------------------------ |
| Virtual Network         | Traffic stays within the VNet                    |
| Virtual Appliance       | Sends traffic to a network appliance             |
| Virtual Network Gateway | Sends traffic through a VPN/ExpressRoute gateway |
| Internet                | Sends traffic to the internet                    |
| None                    | Drops traffic                                    |

### **Example**

You want all outbound traffic from Production Spoke to pass through Hub Firewall.

Route Table:

| Parameter      | Value             |
| -------------- | ----------------- |
| Address Prefix | 0.0.0.0/0         |
| Next Hop Type  | Virtual Appliance |
| Next Hop IP    | 10.0.1.4          |

The route table is associated with the appropriate Production subnet.

### **Important routing concepts**

Azure selects routes using:

1. Longest prefix match.
2. When prefixes are equal, route-source preference rules determine the selection.

Don't assume that adding a UDR automatically overrides every possible route. Azure routing behaviour also depends on the destination, route type, peering and gateway configuration.

# **Part 7: IP Address Planning and CIDR**

## **16. Why is IP Address Planning Important?**

Every VNet requires an IP address range.

Poor planning can result in overlapping IP address ranges, which create connectivity and routing problems.

### **Example IP address allocation**

| Network           | Address Space |
| ----------------- | ------------- |
| Hub VNet          | 10.0.0.0/16   |
| Production Spoke  | 10.1.0.0/16   |
| Development Spoke | 10.2.0.0/16   |
| Testing Spoke     | 10.3.0.0/16   |
| On-Premises       | 172.16.0.0/16 |

These address ranges do not overlap.

### **What is CIDR?**

CIDR stands for Classless Inter-Domain Routing.

It is a method of representing IP address ranges using a prefix length.

Examples:

| CIDR | Total IPv4 addresses |
| ---- | -------------------- |
| /16  | 65,536               |
| /20  | 4,096                |
| /24  | 256                  |
| /25  | 128                  |
| /26  | 64                   |
| /27  | 32                   |

Remember: Azure reserves five IP addresses in each IPv4 subnet, so the usable address count is lower.

### **Example subnet allocation**

```plaintext
Production VNet: 10.1.0.0/16

    Web Subnet:       10.1.1.0/24
    Application:      10.1.2.0/24
    Database:         10.1.3.0/24
    AKS Nodes:        10.1.4.0/22
```

**Best practice:** Plan address spaces across Hub, Spokes, on-premises networks and other connected environments before creating VNets.

# **Part 8: DNS and Private Connectivity**

## **17. DNS in Hub-and-Spoke**

DNS stands for Domain Name System.

It translates domain names into IP addresses.

Example:

```plaintext
app.company.com
       |
       |
 DNS Resolution
       |
       |
10.1.1.10
```

In enterprise Hub-and-Spoke architecture, DNS is often centralised.

The Hub may host:

- DNS forwarding infrastructure.
- Azure Private DNS Resolver.
- DNS forwarding rules.
- Shared DNS services.

Spokes can use the shared DNS infrastructure.

### **Azure Private DNS**

Azure Private DNS provides name resolution within virtual networks without requiring a custom DNS solution.

Example:

```plaintext
storageaccount.privatelink.blob.core.windows.net
```

This name can resolve to a private IP address when the appropriate Private DNS Zone and VNet links are configured.

### **Private DNS Zone**

A Private DNS Zone is used for private name resolution.

Common examples:

| Azure Service      | Private DNS Zone                  |
| ------------------ | --------------------------------- |
| Azure Storage Blob | privatelink.blob.core.windows.net |
| Azure SQL          | privatelink.database.windows.net  |
| Azure Key Vault    | privatelink.vaultcore.azure.net   |

### **DNS Resolution Flow**

```plaintext
Application in Production Spoke
              |
              |
        DNS Query
              |
              |
     Shared DNS Resolver
              |
              |
      Azure Private DNS
              |
              |
       Private IP Address
              |
              |
       Private Endpoint
```

**Important:** Private DNS zone linking, DNS forwarding and VNet connectivity must all be configured correctly. Having a Private Endpoint alone does not guarantee that the application resolves its private IP.

## **18. What is Azure Private Link?**

Azure Private Link enables private connectivity to supported Azure services and services hosted by other customers through Private Link.

It uses a Private Endpoint with a private IP address in your VNet.

### **Without Private Endpoint**

```plaintext
Application
    |
    |
Public Service Endpoint
    |
    |
Azure Storage
```

### **With Private Endpoint**

```plaintext
Application
    |
    |
Private VNet
    |
    |
Private Endpoint
    |
    |
Azure Storage
```

### **Benefits**

- Reduces exposure to public network access.
- Provides private connectivity.
- Helps implement network isolation.
- Supports secure enterprise architecture.

**Remember:** A Private Endpoint does not automatically disable the public endpoint. Configure the service's public network access settings separately if public access must be restricted.

# **Part 9: Advanced Hub-and-Spoke Architecture**

## **19. Centralised vs Distributed Network Architecture**

There are two common approaches to managing networking.

### **A. Centralised Architecture**

All shared networking and security services are maintained in the Hub.

Example:

- Central Firewall.
- Central VPN Gateway.
- Central DNS.
- Centralised internet egress.

[Was ist Azure-Netzwerksicherheit? | Microsoft Learn](https://images.openai.com/static-rsc-4/LtbG4pXLg0YJcb7Uj4ijFtupVxQC5ohPkqxKlB2jZt6_4C-gUp_YzCMseBUn-XxAbnIxA2Zvm58m0Lbk7i4pFSKIVxh48bKwioFRQP4rSHk5meWE5Iphtg7Y4cX347Nd44m8Fj_jQUuTyag9BzkS2lJ9S27f1a014jysVjL2OXk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/de-de/azure/networking/security/network-security?utm_source=chatgpt.com)

Advantages:

1. Centralised security.
2. Easier governance.
3. Reduced duplication.
4. Centralised monitoring.

Disadvantages:

1. Hub can become a bottleneck.
2. Increased dependency on shared services.
3. Requires careful capacity planning.
4. Can increase network latency for certain traffic paths.

### **B. Distributed Architecture**

Some networking services are deployed independently in Spokes.

Example:

- Application-specific firewalls.
- Independent network controls.
- Separate outbound connectivity.
- Workload-specific security appliances.

[서버 설계 지도 - Cloud Server Architecture - | Map The Cloud](https://images.openai.com/static-rsc-4/am2EDlnw5cR0rl6hzTao0fn-FRZTfjFOROf8LdMrpOU5vdUvJ4iqRYaKutZXine93VMhPWFJc3Wheu8VZXG3XT_mRThOprJIN7s5WFFpR8zaVTZEY53HJFtaZv7eK_1FMaXIG2T1FpeD-gXexr7Sy1Vq76qoNts52YCMu8swduw?purpose=inline)

[cloud.syncrofusion.com](https://cloud.syncrofusion.com/?mod=document\&page_id=1018\&uid=429\&utm_source=chatgpt.com)

Advantages:

1. Greater workload independence.
2. Independent scaling.
3. Reduced dependency on a central Hub.
4. Better control for specialised applications.

Disadvantages:

1. More infrastructure to manage.
2. Increased operational complexity.
3. Potentially higher cost.
4. More governance requirements.

### **Comparison**

| Centralised                 | Distributed                      |
| --------------------------- | -------------------------------- |
| Shared infrastructure       | Workload-specific infrastructure |
| Central security management | Independent security management  |
| Easier standardisation      | Greater flexibility              |
| Potential Hub bottleneck    | More operational overhead        |

In enterprise environments, a hybrid approach is also common.

## **20. Multiple Hub Architecture**

Large enterprises may have multiple Hubs.

Reasons:

- Different geographical regions.
- Network isolation.
- High availability.
- Different business requirements.
- Independent connectivity requirements.

Example:

```plaintext
                 GLOBAL NETWORK
                       |
             +---------+---------+
             |                   |
          HUB INDIA           HUB EUROPE
             |                   |
        +----+----+         +----+----+
        |         |         |         |
       PROD      DEV       PROD      DEV
       SPOKE    SPOKE      SPOKE    SPOKE
```

This allows each region to maintain its own networking services.

### **Why use multiple Hubs?**

1. Regional isolation.
2. Local traffic management.
3. Independent security policies.
4. Better alignment with regional compliance.
5. Regional disaster recovery designs.

**Advanced point:** Multiple Hubs do not automatically provide disaster recovery. You must design routing, connectivity, failover and stateful security behaviour separately.

## **21. Hub-and-Spoke vs Virtual WAN**

Azure Virtual WAN is a Microsoft-managed networking service that simplifies large-scale connectivity.

It provides a centralised networking model using Virtual WAN Hubs.

### **Comparison**

| Hub-and-Spoke                            | Azure Virtual WAN                                    |
| ---------------------------------------- | ---------------------------------------------------- |
| Traditional VNet-based architecture      | Managed wide-area networking service                 |
| Customer manages more routing components | Microsoft manages significant routing infrastructure |
| VNet Peering is commonly used            | Virtual Hub connectivity is used                     |
| More architectural control               | Simplified global connectivity                       |
| Suitable for many enterprise scenarios   | Suitable for large-scale global networking           |

### **When to use which?**

**Hub-and-Spoke:** When the organisation needs control over its own Hub VNets, firewalls, gateways and routing.

**Virtual WAN:** When the organisation needs simplified global connectivity across multiple regions, branches, VPNs and ExpressRoute connections.

# **Part 10: Terraform Implementation**

## **22. How to Create Hub-and-Spoke Using Terraform?**

As an Azure DevOps engineer, you should understand how to automate this architecture.

We will divide the implementation into modules.

### **Suggested project structure**

```plaintext
azure-hub-spoke/
│
├── providers.tf
├── versions.tf
├── variables.tf
├── main.tf
├── outputs.tf
│
├── modules/
│   ├── resource-group/
│   ├── hub-vnet/
│   ├── spoke-vnet/
│   ├── vnet-peering/
│   ├── network-security-group/
│   ├── route-table/
│   └── firewall/
│
└── environments/
    ├── dev/
    ├── test/
    └── prod/
```

## **23. Step 1 – Create Resource Groups**

Create separate resource groups for Hub and Spoke resources.

Example:

```hcl
resource "azurerm_resource_group" "hub" {
  name     = "rg-hub-network"
  location = "Central India"
}

resource "azurerm_resource_group" "prod" {
  name     = "rg-prod-network"
  location = "Central India"
}
```

Why separate resource groups?

- Better resource organisation.
- Independent access management.
- Easier lifecycle management.
- Clear ownership.

## **24. Step 2 – Create Hub VNet**

```hcl
resource "azurerm_virtual_network" "hub" {
  name                = "vnet-hub"
  location            = azurerm_resource_group.hub.location
  resource_group_name = azurerm_resource_group.hub.name

  address_space = ["10.0.0.0/16"]
}
```

This creates the central Hub VNet.

## **25. Step 3 – Create Production Spoke**

```hcl
resource "azurerm_virtual_network" "prod" {
  name                = "vnet-prod"
  location            = azurerm_resource_group.prod.location
  resource_group_name = azurerm_resource_group.prod.name

  address_space = ["10.1.0.0/16"]
}
```

This creates the Production Spoke.

## **26. Step 4 – Create VNet Peering**

Hub to Production:

```hcl
resource "azurerm_virtual_network_peering" "hub_to_prod" {
  name                      = "hub-to-prod"
  resource_group_name       = azurerm_resource_group.hub.name
  virtual_network_name      = azurerm_virtual_network.hub.name
  remote_virtual_network_id = azurerm_virtual_network.prod.id
}
```

Production to Hub:

```hcl
resource "azurerm_virtual_network_peering" "prod_to_hub" {
  name                      = "prod-to-hub"
  resource_group_name       = azurerm_resource_group.prod.name
  virtual_network_name      = azurerm_virtual_network.prod.name
  remote_virtual_network_id = azurerm_virtual_network.hub.id
}
```

**Important:** VNet peering is bidirectional from a connectivity perspective, but Azure requires two separate peering resources, one on each VNet.

## **27. Step 5 – Configure Spoke Route Table**

```hcl
resource "azurerm_route_table" "prod" {
  name                = "rt-prod"
  location            = azurerm_resource_group.prod.location
  resource_group_name = azurerm_resource_group.prod.name

  route {
    name                   = "default-to-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = "10.0.1.4"
  }
}
```

This example sends default-route traffic towards the Hub Firewall, assuming the firewall is deployed with that private IP and the required connectivity is configured.

## **28. Step 6 – Associate Route Table with Subnet**

```hcl
resource "azurerm_subnet_route_table_association" "prod" {
  subnet_id      = azurerm_subnet.prod.id
  route_table_id = azurerm_route_table.prod.id
}
```

This associates the route table with the Production subnet.

**Note:** The code snippets illustrate individual components, not a complete production-ready deployment. A real implementation also needs subnet resources, firewall deployment, NSGs, network rules, peering settings, DNS, permissions and validation.

## **29. Terraform Deployment Workflow**

```plaintext
Terraform Configuration
          |
          |
       Git Push
          |
          |
    Azure DevOps
          |
          |
      Terraform Init
          |
          |
     Terraform Validate
          |
          |
      Security Scan
          |
          |
      Terraform Plan
          |
          |
       Approval
          |
          |
      Terraform Apply
          |
          |
  Azure Hub-and-Spoke
      Deployment
```

### **What should you validate after deployment?**

1. Hub and Spoke VNets are created.
2. VNet peerings show Connected.
3. Subnets have correct address ranges.
4. NSGs are associated correctly.
5. Route tables are associated with the correct subnets.
6. Firewall rules allow required traffic.
7. DNS resolution works.
8. Network connectivity is tested.
9. Effective routes are checked.

# **Part 11: Troubleshooting Hub-and-Spoke**

## **30. Common Issues and Solutions**

| Problem                       | Possible reason         | What to check                |
| ----------------------------- | ----------------------- | ---------------------------- |
| Spoke cannot reach Hub        | Peering issue           | Peering status               |
| Spoke cannot reach internet   | Incorrect UDR           | Route table                  |
| Traffic blocked               | NSG or Firewall rule    | Security rules               |
| On-premises inaccessible      | Gateway or route issue  | Gateway and routing          |
| DNS resolution fails          | DNS configuration issue | DNS resolver and Private DNS |
| Spoke-to-Spoke fails          | No transit path         | Routing and firewall         |
| Private Endpoint inaccessible | DNS or network issue    | Private DNS and NSG          |

## **31. Important Azure Troubleshooting Tools**

### **1. Network Watcher**

Azure Network Watcher provides network diagnostics and monitoring tools.

### **2. IP Flow Verify**

Checks whether traffic is allowed or denied by an NSG for a specific IP and port combination.

### **3. Next Hop**

Identifies the next hop for traffic from a VM's network interface.

It helps diagnose incorrect routing.

### **4. Effective Routes**

Shows the routes applied to a VM's network interface.

Useful for identifying:

- System routes.
- User-defined routes.
- BGP routes.
- Unexpected routing behaviour.

### **5. Connection Troubleshoot**

Tests connectivity between a source and destination and helps identify connectivity issues.

### **6. NSG Flow Logs**

Historically used for network traffic analysis. However, NSG Flow Logs were retired on September 30, 2027 according to Microsoft's published retirement schedule. For new designs, use Virtual Network Flow Logs.

# **Part 12: Best Practices**

## **32. Enterprise Hub-and-Spoke Best Practices**

**IP address management**

- Avoid overlapping CIDR ranges.
- Reserve address space for future Spokes.
- Consider on-premises connectivity before designing address ranges.

**Networking**

- Use centralised firewall services where appropriate.
- Implement route tables carefully.
- Avoid unnecessary VNet peerings.
- Use Private Endpoints for supported private service connectivity.
- Implement proper DNS architecture.

**Security**

- Apply NSGs to appropriate subnets.
- Follow least privilege.
- Avoid exposing VM management ports publicly.
- Use Azure Firewall for central traffic inspection.
- Monitor network activity.

**Governance**

- Use Azure Policy.
- Apply consistent naming conventions.
- Implement resource tagging.
- Separate Production and Non-Production environments.

**Availability**

- Consider Firewall and Gateway availability requirements.
- Plan for regional outages.
- Test failover and recovery.
- Avoid a single point of failure in critical shared services.

**Automation**

- Use Terraform modules.
- Store state remotely.
- Use Workload Identity Federation.
- Implement Pull Request reviews.
- Separate Plan and Apply stages.
- Protect Production deployments with approvals.

# **Part 13: Interview Questions and Answers**

## **33. Basic Questions**

**Q1. What is Hub-and-Spoke architecture?**

Hub-and-Spoke is an Azure networking architecture where a central Hub VNet connects multiple Spoke VNets. The Hub provides shared networking services, while Spokes host individual application workloads.

**Q2. Why do we use Hub-and-Spoke?**

To centralise networking, improve security, reduce duplication, simplify management and provide workload isolation.

**Q3. What is the difference between Hub and Spoke?**

Hub provides shared networking services such as Firewall, VPN Gateway and DNS. Spokes host application resources such as VMs, AKS and databases.

**Q4. What is VNet Peering?**

VNet Peering connects two Azure Virtual Networks using Microsoft's backbone network, allowing private IP communication.

**Q5. Is VNet Peering transitive?**

No. VNet Peering is non-transitive by default. If two Spokes need to communicate, we need additional peering or a routing solution through the Hub.

## **34. Intermediate Questions**

**Q6. What is Gateway Transit?**

It allows a Spoke VNet to use the VPN or ExpressRoute Gateway deployed in the Hub VNet.

**Q7. What is the difference between Allow Gateway Transit and Use Remote Gateways?**

Allow Gateway Transit is configured on the Hub peering, while Use Remote Gateways is configured on the Spoke peering.

**Q8. Why do we use Azure Firewall in Hub-and-Spoke?**

To centrally inspect and control traffic between Spokes, on-premises networks and the internet.

**Q9. What is UDR?**

A User Defined Route is a custom route used to control network traffic and direct it through a specified next hop.

**Q10. How do you send Spoke internet traffic through Hub Firewall?**

Create a route table with `0.0.0.0/0` pointing to the Firewall's private IP using the Virtual Appliance next-hop type, then associate it with the appropriate Spoke subnet.

## **35. Advanced Questions**

**Q11. How does Spoke-to-Spoke communication work?**

We can use direct VNet Peering or route traffic through the Hub Firewall using appropriate peering, UDR and firewall configurations.

**Q12. How do you connect on-premises infrastructure to Hub-and-Spoke?**

Deploy VPN Gateway or ExpressRoute Gateway in the Hub and configure gateway transit, routing and firewall rules as required.

**Q13. How do you troubleshoot connectivity between two Spokes?**

Check:

- VNet peering status.
- Effective routes.
- NSG rules.
- Azure Firewall rules.
- UDR configuration.
- Network Watcher diagnostics.

**Q14. How would you implement Hub-and-Spoke using Terraform?**

Create separate Terraform modules for Hub VNet, Spoke VNets, subnets, peering, firewall, NSGs and route tables. Deploy them through Azure DevOps pipelines.

**Q15. What is the difference between Hub-and-Spoke and Azure Virtual WAN?**

Hub-and-Spoke is a VNet-based networking architecture with more customer-managed networking components. Azure Virtual WAN is a managed networking service that simplifies large-scale connectivity.

# **Part 14: Practical Learning Exercises**

These exercises will help you move from theoretical understanding to actual implementation.

**Hub-and-Spoke practical checklist**

Exercise progress

**0/10**

**1. Understand IP addressing**

Create a Hub VNet and three non-overlapping Spoke address spaces.

**2. Create the Hub**

Deploy Hub VNet with separate subnets for shared services.

**3. Create Spokes**

Deploy Production, Development and Testing VNets.

**4. Configure peering**

Create bidirectional Hub-to-Spoke peering.

**5. Configure NSGs**

Allow required application traffic and restrict unnecessary access.

**6. Configure routing**

Create a UDR and understand the Firewall next-hop configuration.

**7. Deploy Azure Firewall**

Deploy Firewall and configure appropriate rules.

**8. Test connectivity**

Validate communication and troubleshoot using Network Watcher.

**9. Automate with Terraform**

Build reusable modules for the network architecture.

**10. Create CI/CD pipeline**

Automate Terraform Plan, approval and Apply using Azure DevOps.

## **Final revision: Remember these five things**

1. **Hub** = Central networking services.
2. **Spoke** = Application workloads.
3. **VNet Peering** = Connects Hub and Spokes.
4. **Azure Firewall + UDR** = Centralised traffic inspection and routing.
5. **Terraform + Azure DevOps** = Automates the complete infrastructure deployment.

**Official Microsoft documentation:**

- [Hub-Spoke network topology](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke?utm_source=chatgpt.com)
- [Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview?utm_source=chatgpt.com)
- [Azure Firewall](https://learn.microsoft.com/en-us/azure/firewall/overview?utm_source=chatgpt.com)
- [Azure User Defined Routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview?utm_source=chatgpt.com)

