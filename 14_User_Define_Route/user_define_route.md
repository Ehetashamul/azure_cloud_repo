# **Azure User Defined Routes (UDR) – Complete Notes: Beginner to Advanced**

## **1. What is UDR in Azure?**

**UDR stands for User Defined Route.**

A User Defined Route is a custom network route that allows you to control how traffic moves inside and outside an Azure Virtual Network.

In simple words:

**UDR tells Azure where to send network traffic.**

For example, suppose you have an Azure VM that needs to access the internet. Instead of allowing it to communicate directly with the internet, you want all outbound traffic to pass through Azure Firewall.

You can configure a UDR to send that traffic to the firewall.

[Hub and Spoke Architecture on Azure | by Shruti Pal | Medium](https://images.openai.com/static-rsc-4/UJ9lKvEGZSrwtIqFgqFGEUIqSOO5i606Rq6jOwM3303fqMFUxpRFIX-X-sdslraSDdIm_q1LYIXowfKwemAYsgFzwAbawbExE_5EMQOJN1sccBTfl1ejwCvo3O5Z-5MWDt1iWTQhOJIIWkwAmRwIMSvTvjmXPXcLLejPjCeWKQE?purpose=inline)

[medium.com](https://medium.com/%40shrutipal700/hub-and-spoke-architecture-on-azure-23f86f05c299?utm_source=chatgpt.com)

```plaintext
             Azure VM
                 |
                 | Internet request
                 v
             Route Table
                 |
                 | UDR
                 v
           Azure Firewall
                 |
                 | Inspect traffic
                 v
              Internet
```

Without UDR, Azure uses its system routes and other applicable routing information.

With UDR, you can customise the routing behaviour.

## **2. Why do we need UDR?**

Consider an enterprise Azure environment with multiple Virtual Networks.

You have:

- Hub VNet
- Web Spoke VNet
- Application Spoke VNet
- Database Spoke VNet
- Azure Firewall

Your organisation wants:

1. All internet-bound traffic to pass through Azure Firewall.
2. Spoke-to-Spoke communication to be inspected.
3. On-premises traffic to pass through a central network gateway or security appliance.
4. Certain destinations to use a specific network path.

UDRs help implement these routing requirements.

### **Example architecture**

```plaintext
                      Internet
                         |
                         |
                  Azure Firewall
                     (Hub VNet)
                         |
               ---------------------
               |                   |
           Hub VNet            Gateway
               |                   |
        ----------------           |
        |              |           |
     Spoke 1         Spoke 2        |
      Web             App          |
        |              |           |
      UDR            UDR            |
        |              |           |
        ----------------------------
```

UDRs allow administrators to direct traffic through the required network paths.

## **3. What is a Route Table?**

A Route Table is an Azure resource that contains a collection of custom routes.

Each route tells Azure:

- Which destination address range to match.
- Which next hop to use.
- Which IP address to use when the next hop is a virtual appliance.

Example:

| Route name  | Address prefix   | Next hop type           | Next hop address |
| ----------- | ---------------- | ----------------------- | ---------------- |
| To-Firewall | `0.0.0.0/0`      | Virtual appliance       | `10.0.0.4`       |
| To-OnPrem   | `192.168.0.0/16` | Virtual network gateway | Not required     |
| To-Spoke2   | `10.2.0.0/16`    | Virtual appliance       | `10.0.0.4`       |

**Important:** Creating a route table alone does not change traffic routing. You must associate it with a subnet.

## **4. What are the components of a UDR?**

A custom route contains three important fields.

### **A. Route Name**

A descriptive name for your route.

Examples:

- `Route-To-Firewall`
- `Route-To-OnPrem`
- `Route-To-Spoke`

### **B. Address Prefix**

The destination IP address range that the route applies to.

Examples:

| Prefix           | Meaning                 |
| ---------------- | ----------------------- |
| `0.0.0.0/0`      | All IPv4 destinations   |
| `10.0.0.0/16`    | A private network range |
| `10.1.0.0/24`    | A subnet                |
| `192.168.0.0/16` | A private network range |
| `10.1.1.4/32`    | One IPv4 address        |

### **C. Next Hop Type**

The next hop tells Azure where to forward the matching traffic.

This is the most important UDR concept.

Azure supports these next-hop types:

| Next hop type           | Meaning                                                     |
| ----------------------- | ----------------------------------------------------------- |
| Virtual network         | Route traffic within the VNet                               |
| Virtual network gateway | Send traffic through a VPN or ExpressRoute gateway          |
| Internet                | Send traffic directly to the internet                       |
| Virtual appliance       | Send traffic to a network appliance, such as Azure Firewall |
| None                    | Drop the traffic                                            |

For `Virtual appliance`, you must specify the appliance's private IP address.

Example:

```plaintext
Address Prefix: 0.0.0.0/0
Next Hop Type: Virtual Appliance
Next Hop IP: 10.0.0.4
```

This means:

"Send all matching IPv4 traffic through the appliance at 10.0.0.4."

## **5. Types of routes in Azure**

Before going deeper into UDR, understand that Azure uses different types of routes to decide where traffic should go.

There are three main route sources:

1. System Routes
2. User Defined Routes (UDR)
3. BGP Routes

### **A. System Routes**

System routes are automatically created and managed by Azure.

You don't need to create them manually.

Examples:

| Destination                              | Next hop                | Purpose                          |
| ---------------------------------------- | ----------------------- | -------------------------------- |
| VNet address space                       | Virtual network         | Communication within the VNet    |
| Peered VNet address space                | Virtual network peering | Communication with a peered VNet |
| `0.0.0.0/0`                              | Internet                | Default internet route           |
| On-premises prefixes learned through BGP | Virtual network gateway | Hybrid connectivity              |

You cannot delete system routes, but some can be overridden by custom routes.

### **B. User Defined Routes**

These are custom routes created by administrators.

Example:

```plaintext
Destination: 0.0.0.0/0
Next Hop: Virtual Appliance
Next Hop IP: 10.0.0.4
```

This directs matching traffic through Azure Firewall at `10.0.0.4`.

### **C. BGP Routes**

BGP stands for **Border Gateway Protocol**.

It is used to exchange network routes between Azure and external networks, such as an on-premises data centre, through a VPN Gateway or ExpressRoute Gateway.

Example:

```plaintext
On-Premises Network
   192.168.0.0/16
          |
          | BGP
          v
    Azure VPN Gateway
          |
          v
       Azure VNet
```

The gateway can advertise the on-premises network prefix to Azure. Azure then learns how to route traffic to that network.

**Remember:**

- System Route = Automatically created by Azure.
- UDR = Manually created by an administrator.
- BGP Route = Learned through dynamic route exchange.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2

## **6. How Azure selects the best route**

This is one of the most important routing concepts for interviews.

Azure uses **Longest Prefix Match (LPM)** to select the best route.

In simple terms:

**The most specific matching destination prefix wins.**

### **Example**

Suppose your route table contains:

| Route   | Address prefix | Next hop          |
| ------- | -------------- | ----------------- |
| Route 1 | `10.0.0.0/16`  | Internet          |
| Route 2 | `10.0.1.0/24`  | Virtual appliance |
| Route 3 | `10.0.1.4/32`  | None              |

A VM sends traffic to `10.0.1.4`.

Which route is selected?

Route 3

Because `/32` is more specific than `/24` and `/16`.

```plaintext
10.0.0.0/16
    |
    | More specific
    v
10.0.1.0/24
    |
    | More specific
    v
10.0.1.4/32
```

### **What if two routes have the same prefix?**

When routes have the same matching prefix, Azure generally uses this preference:

| Route source       | Preference  |
| ------------------ | ----------- |
| User Defined Route | 1 – Highest |
| BGP Route          | 2           |
| System Route       | 3           |

There are important exceptions involving certain system routes, including VNet peering and service endpoint routes. Service endpoint routes cannot be overridden by UDRs for their matching service prefixes.

**Interview tip:** Do not say that UDR always wins. First explain longest prefix match; then explain route-source preference when prefixes are equal.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **7. What is Forced Tunnelling?**

Forced tunnelling means directing outbound traffic through a specific network device or gateway instead of allowing it to use the normal Azure internet route.

For example, an organisation wants all internet-bound traffic to pass through its central firewall.

You can create this UDR:

| Setting        | Value             |
| -------------- | ----------------- |
| Address prefix | `0.0.0.0/0`       |
| Next hop type  | Virtual appliance |
| Next hop IP    | `10.0.0.4`        |

Traffic flow:

[什么是 Azure 网络安全？ | Microsoft Learn](https://images.openai.com/static-rsc-4/LtbG4pXLg0YJcb7Uj4ijFtupVxQC5ohPkqxKlB2jZt6_4C-gUp_YzCMseBUn-XxAbnIxA2Zvm58m0Lbk7i4pFSKIVxh48bKwioFRQP4rSHk5meWE5Iphtg7Y4cX347Nd44m8Fj_jQUuTyag9BzkS2lJ9S27f1a014jysVjL2OXk?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/zh-cn/azure/networking/security/network-security?utm_source=chatgpt.com)

```plaintext
             Spoke VM
                 |
                 | Internet request
                 v
           Route Table
                 |
             0.0.0.0/0
                 |
                 v
          Azure Firewall
                 |
                 | Inspect and filter
                 v
              Internet
```

### **Why do companies use Forced Tunnelling?**

- Centralised internet security.
- Traffic inspection.
- Security policy enforcement.
- Centralised logging.
- Compliance requirements.
- Control over outbound internet access.

**Important:** A forced-tunnelling route can also affect inbound management connectivity and return traffic. Plan the routing path carefully, especially for SSH and RDP connections.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **8. UDR in Hub-and-Spoke Architecture**

This is where UDR becomes especially useful.

Suppose your architecture has:

- Hub VNet: `10.0.0.0/16`
- Spoke 1: `10.1.0.0/16`
- Spoke 2: `10.2.0.0/16`
- Azure Firewall private IP: `10.0.0.4`

You want traffic between Spokes to be inspected by Azure Firewall.

### **Without UDR**

```plaintext
Spoke 1
   |
   | VNet Peering
   |
   v
Spoke 2
```

The peered networks can communicate directly if their network security rules allow it.

### **With UDR**

```plaintext
             Hub VNet
                 |
           Azure Firewall
             10.0.0.4
              /     \
             /       \
        Spoke 1     Spoke 2
             \       /
              \     /
          Route through
          Azure Firewall
```

Example route on the Spoke 1 subnet:

| Setting     | Value             |
| ----------- | ----------------- |
| Destination | `10.2.0.0/16`     |
| Next hop    | Virtual appliance |
| Next hop IP | `10.0.0.4`        |

Similarly, on Spoke 2:

| Setting     | Value             |
| ----------- | ----------------- |
| Destination | `10.1.0.0/16`     |
| Next hop    | Virtual appliance |
| Next hop IP | `10.0.0.4`        |

**Important:** Both directions must be considered. Configure the appropriate routes and firewall rules, and verify that the return path is symmetric.

## **9. UDR and On-Premises Connectivity**

Suppose your organisation has an on-premises data centre connected to Azure through a VPN Gateway.

On-premises network:

`192.168.0.0/16`

Azure Hub:

`10.0.0.0/16`

Spoke:

`10.1.0.0/16`

### **Scenario**

Your Spoke VM needs to access an on-premises server.

You can configure:

| Setting        | Value                   |
| -------------- | ----------------------- |
| Address prefix | `192.168.0.0/16`        |
| Next hop type  | Virtual network gateway |

Traffic flow:

```plaintext
Azure Spoke VM
      |
      v
    UDR
      |
      v
Azure VPN Gateway
      |
      | VPN Tunnel
      v
On-Premises Network
192.168.0.0/16
```

Alternatively, when using a central Azure Firewall for inspection, the route can direct traffic to the firewall first, and the firewall can forward it toward the VPN Gateway.

**Remember:** Choose the next hop based on the required security and network architecture. Don't automatically route all on-premises traffic directly to the gateway if your design requires firewall inspection.

## **10. BGP Route Propagation**

Route propagation means allowing routes learned through BGP at the Virtual Network Gateway to be added to subnet effective route tables.

Suppose your on-premises network advertises:

```plaintext
192.168.0.0/16
192.169.0.0/16
```

Azure VPN Gateway learns these routes using BGP.

Azure can propagate those routes to the relevant subnet route tables.

### **Disable BGP route propagation**

A route table has a setting:

`disable_bgp_route_propagation`

When enabled, it prevents BGP-learned gateway routes from being propagated into the associated subnet's routing table.

Example:

```plaintext
On-Premises
     |
     | BGP routes
     v
Azure VPN Gateway
     |
     | Route propagation
     v
Subnet Route Table
```

If propagation is disabled, the gateway-learned routes are not automatically added to that subnet's effective routes.

You may need to configure appropriate static UDRs to preserve connectivity.

**Important:** Do not disable BGP route propagation on `GatewaySubnet`; doing so can break gateway operation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **11. UDR with Private Endpoints and Service Endpoints**

This is an important advanced topic.

### **A. Private Endpoint**

A Private Endpoint provides a private IP address from your VNet to access an Azure service privately.

Example: Azure Storage accessed through a Private Endpoint.

```plaintext
Azure VM
   |
   v
Private Endpoint
   |
   v
Azure Storage
```

Suppose:

- VM IP: `10.1.1.4`
- Private Endpoint IP: `10.1.2.5`

The VM accesses Storage through the private IP instead of the public endpoint.

**How does UDR help?**

You can use a UDR to direct traffic destined for the Private Endpoint through a network virtual appliance or Azure Firewall when your architecture requires centralised inspection.

Example:

| Setting        | Value             |
| -------------- | ----------------- |
| Address prefix | `10.1.2.5/32`     |
| Next hop       | Virtual appliance |
| Next hop IP    | `10.0.0.4`        |

Important considerations:

- Configure the route on the source subnet.
- Understand the Private Endpoint network policies setting.
- Verify DNS resolution returns the intended private IP.
- Check return routing and firewall rules.

### **B. Service Endpoint**

A Service Endpoint provides a direct connection from a VNet subnet to supported Azure services.

Example:

```plaintext
Azure VM
   |
   v
Service Endpoint
   |
   v
Azure Storage
```

Unlike Private Endpoint, a Service Endpoint does not give the service a private IP address in your subnet. It extends the identity of your VNet subnet to the supported Azure service.

### **Private Endpoint vs Service Endpoint**

| Private Endpoint                        | Service Endpoint                                                                       |
| --------------------------------------- | -------------------------------------------------------------------------------------- |
| Uses a private IP in your VNet          | Does not create a private IP in your VNet                                              |
| Connects to a specific service resource | Provides subnet-level access to supported services                                     |
| Private DNS is commonly required        | Usually no Private DNS configuration is required                                       |
| Can be used with private connectivity   | Service traffic uses the Azure service's public endpoint with service endpoint routing |

**Important UDR difference:** Service Endpoint routes are more specific than a default `0.0.0.0/0` route and take precedence for the matching service prefixes. UDRs cannot override those service endpoint routes.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **12. Important UDR troubleshooting scenarios**

Let's understand common real-world problems.

### **Scenario 1: VM cannot access the internet**

You created this route:

```plaintext
0.0.0.0/0
Next Hop: Virtual Appliance
Next Hop IP: 10.0.0.4
```

But the VM cannot access the internet.

Check:

1. Is the route table associated with the correct subnet?
2. Is the firewall private IP correct?
3. Does the firewall have a valid outbound route?
4. Does the firewall allow the traffic?
5. Is DNS resolving correctly?
6. Is return traffic following a valid route?
7. Is there another more-specific route taking precedence?

### **Scenario 2: Spoke VM cannot communicate with another Spoke**

Possible reasons:

- Incorrect UDR destination prefix.
- Firewall rule blocking traffic.
- Missing reverse route.
- Incorrect VNet peering configuration.
- NSG denying traffic.
- Asymmetric routing.

### **Scenario 3: On-premises network is unreachable**

Check:

- VPN or ExpressRoute connectivity.
- BGP route propagation.
- UDR destination prefix.
- Next-hop type.
- Gateway subnet configuration.
- Return route on the on-premises side.

### **Useful Azure troubleshooting tools**

| Tool                    | What it checks                        |
| ----------------------- | ------------------------------------- |
| Effective Routes        | Actual routes applied to a VM NIC     |
| Next Hop                | Next-hop decision for a destination   |
| IP Flow Verify          | Whether NSG permits or denies traffic |
| Connection Troubleshoot | Connectivity between endpoints        |
| Network Watcher         | General network diagnostics           |

**Important distinction:**

- Effective Routes tells you which routes are available and selected.
- Next Hop helps determine where a packet will go for a particular destination.
- IP Flow Verify checks NSG filtering, not the complete routing path.

Official guide: [Diagnose Azure VM routing problems](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-network/diagnose-network-routing-problem?utm_source=chatgpt.com).

## **13. UDR using Terraform**

Now let's implement UDR using Terraform.

This is particularly useful for your Azure DevOps and Infrastructure as Code learning.

### **Terraform resources**

| Resource                                 | Purpose                                  |
| ---------------------------------------- | ---------------------------------------- |
| `azurerm_route_table`                    | Creates a route table                    |
| `azurerm_route`                          | Creates a custom route                   |
| `azurerm_subnet_route_table_association` | Associates the route table with a subnet |

### **Step 1: Create a Route Table**

```hcl
resource "azurerm_route_table" "spoke_rt" {
  name                = "rt-spoke"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  disable_bgp_route_propagation = false

  tags = {
    environment = "dev"
    project     = "azure-networking"
  }
}
```

### **Step 2: Create a route to Azure Firewall**

```hcl
resource "azurerm_route" "default_to_firewall" {
  name                = "route-to-firewall"
  resource_group_name = azurerm_resource_group.rg.name
  route_table_name    = azurerm_route_table.spoke_rt.name

  address_prefix         = "0.0.0.0/0"
  next_hop_type          = "VirtualAppliance"
  next_hop_in_ip_address = "10.0.0.4"
}
```

### **Step 3: Associate Route Table with Spoke Subnet**

```hcl
resource "azurerm_subnet_route_table_association" "spoke_rt_association" {
  subnet_id      = azurerm_subnet.spoke_subnet.id
  route_table_id = azurerm_route_table.spoke_rt.id
}
```

### **Step 4: Create a route to On-Premises through VPN Gateway**

```hcl
resource "azurerm_route" "onprem_route" {
  name                = "route-to-onprem"
  resource_group_name = azurerm_resource_group.rg.name
  route_table_name    = azurerm_route_table.spoke_rt.name

  address_prefix = "192.168.0.0/16"
  next_hop_type  = "VirtualNetworkGateway"
}
```

### **Step 5: Create a route to block a destination**

```hcl
resource "azurerm_route" "block_destination" {
  name                = "block-network"
  resource_group_name = azurerm_resource_group.rg.name
  route_table_name    = azurerm_route_table.spoke_rt.name

  address_prefix = "172.20.0.0/16"
  next_hop_type  = "None"
}
```

This route drops traffic destined for the specified prefix.

Terraform examples assume the Resource Group and referenced Spoke subnet already exist. Use the firewall's actual private IP and ensure the routing design supports the intended return path. Do not add overlapping routes without checking longest-prefix matching.

### **How to deploy**

Run these commands:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

To verify the deployment:

```bash
terraform state list
```

Official documentation: [Terraform Route Table](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/route_table?utm_source=chatgpt.com) and [Terraform Route](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/route?utm_source=chatgpt.com).

## **14. Advanced routing concepts**

A few additional concepts are useful for enterprise-level Azure networking.

### **A. IP Forwarding**

When a Network Virtual Appliance (NVA) receives traffic and forwards it to another destination, IP forwarding must be enabled on its Azure network interface.

Example:

```plaintext
Source VM
   |
   v
NVA
   |
   | Forward packet
   v
Destination VM
```

If IP forwarding is disabled on the NVA NIC, forwarded packets can be dropped.

**Note:** Azure Firewall is a managed service; you don't manually configure IP forwarding on its NIC.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **B. Route Propagation vs UDR**

| Route Propagation                     | UDR                                       |
| ------------------------------------- | ----------------------------------------- |
| Learns routes dynamically through BGP | Routes are configured manually            |
| Uses gateway-advertised prefixes      | Uses administrator-defined prefixes       |
| Useful for hybrid connectivity        | Useful for controlling traffic paths      |
| Can be disabled on a route table      | Can be added or removed by administrators |

### **C. Route Table Association**

A route table can be associated with multiple subnets, but a subnet can have only one associated route table.

You can maintain separate route tables for different security or routing requirements.

Example:

```plaintext
             Hub VNet
                 |
          Azure Firewall
                 |
          ----------------
          |              |
       Spoke 1         Spoke 2
          |              |
       RT-Web          RT-App
          |              |
      Web Subnet      App Subnet
```

This gives you separate routing policies for different workload tiers.

## **15. UDR vs NSG vs Azure Firewall**

You have now studied all three. Understand their differences clearly.

| Feature               | UDR                                       | NSG                    | Azure Firewall                        |
| --------------------- | ----------------------------------------- | ---------------------- | ------------------------------------- |
| Main purpose          | Routing                                   | Traffic filtering      | Centralised security inspection       |
| Controls traffic path | Yes                                       | No                     | No, routing must direct traffic to it |
| Allows/denies traffic | No, selects a next hop or drops with None | Yes                    | Yes                                   |
| Works at              | Network routing level                     | Subnet/NIC level       | Network and application filtering     |
| Example               | Send traffic to firewall                  | Allow TCP 443          | Inspect HTTPS destination             |
| Terraform resource    | Route Table                               | Network Security Group | Firewall                              |

**Simple way to remember:**

- UDR: Where should traffic go?
- NSG: Is this traffic allowed?
- Azure Firewall: Should this traffic pass through the central security inspection?

## **16. Important UDR interview questions**

**Q1. What is UDR in Azure?**

UDR is a custom route that allows administrators to control network traffic routing within Azure Virtual Networks.

**Q2. What is a Route Table?**

A Route Table is an Azure resource containing custom routes that can be associated with subnets.

**Q3. Does creating a Route Table automatically change traffic routing?**

No. You must associate the route table with a subnet.

**Q4. What is the meaning of 0.0.0.0/0?**

It represents all IPv4 destinations.

**Q5. What is the difference between System Routes and UDR?**

System Routes are automatically created by Azure. UDRs are manually configured by administrators.

**Q6. What is the difference between UDR and BGP?**

UDR is manually configured, whereas BGP dynamically exchanges network routes between connected networks.

**Q7. What is the Longest Prefix Match?**

It is a routing mechanism where the most specific matching destination prefix is selected.

**Q8. What is Forced Tunnelling?**

It is the process of routing outbound traffic through a specific gateway or network appliance instead of using the normal internet route.

**Q9. What is the next-hop type Virtual Appliance?**

It sends matching traffic to a network appliance using its private IP address, such as Azure Firewall.

**Q10. What does Next Hop Type None mean?**

It drops traffic matching that route.

**Q11. Can UDR override System Routes?**

Some system routes can be overridden. Route selection depends on longest prefix matching and route-source precedence, with special exceptions such as service endpoint routes.

**Q12. What happens if the route table is not associated with a subnet?**

Its custom routes are not applied to that subnet.

**Q13. Can one route table be associated with multiple subnets?**

Yes. One route table can be associated with multiple subnets.

**Q14. Can one subnet have multiple route tables?**

No. A subnet can have only one associated route table.

**Q15. What is BGP route propagation?**

It allows routes learned through BGP at the Virtual Network Gateway to be propagated to subnet route tables.

**Q16. What is the difference between UDR and NSG?**

UDR controls traffic routing, while NSG allows or denies traffic based on security rules.

**Q17. How can you route all Spoke internet traffic through Azure Firewall?**

Create a UDR with `0.0.0.0/0`, set the next hop to Virtual Appliance, specify the firewall's private IP and associate the route table with the Spoke subnet.

**Q18. What happens if a UDR points to an incorrect firewall IP?**

Traffic can be dropped or fail to reach its destination.

**Q19. How do you troubleshoot incorrect routing?**

Check Effective Routes, Next Hop, route table association, destination prefixes, firewall configuration and return routing.

**Q20. What is the difference between Private Endpoint and Service Endpoint routing?**

Private Endpoint uses a private IP in your VNet. Service Endpoint provides subnet-level access to supported Azure services using service endpoint routing.

## **17. Hands-on Terraform learning roadmap**

Complete these exercises in order.

## **UDR practical lab checklist**

Your progress

**0/10**

Create a Route Table using Terraform

Create a default route 0.0.0.0/0

Configure Virtual Appliance as next hop

Associate the route table with a Spoke subnet

Verify the effective routes of an Azure VM

Create a route to an on-premises network using VirtualNetworkGateway

Create a route with next hop None

Create separate route tables for Web and Application subnets

Route Spoke-to-Spoke traffic through Azure Firewall

Troubleshoot a routing issue using Network Watcher

## **18. Official Microsoft documentation**

1. [Azure Virtual Network Traffic Routing](https://learn.microsoft.com/en-us/azure//virtual-network/virtual-networks-udr-overview?utm_source=chatgpt.com)
2. [How Azure selects routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview?WT.mc_id=MVP_381754\&utm_source=chatgpt.com)
3. [Diagnose Azure VM routing problems](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-network/diagnose-network-routing-problem?utm_source=chatgpt.com)
4. [BGP and next-hop routing](https://learn.microsoft.com/en-in/azure/virtual-network/virtual-networks-udr-overview?utm_source=chatgpt.com)
5. [Azure Service Endpoints](https://learn.microsoft.com/en-in/azure/virtual-network/virtual-network-service-endpoints-overview?utm_source=chatgpt.com)

## **19. Quick revision – UDR**

**Important points to remember**

- UDR = User Defined Route.
- Route Table contains custom routes.
- Route Table must be associated with a subnet.
- Longest Prefix Match determines the most specific route.
- For equal prefixes, UDR generally takes precedence over BGP and System Routes, subject to special route exceptions.
- `0.0.0.0/0` = All IPv4 destinations.
- Virtual Appliance = Forward to appliance private IP.
- Virtual Network Gateway = Send through VPN/ExpressRoute gateway.
- Internet = Use Azure internet next hop.
- None = Drop traffic.
- Forced Tunnelling = Direct outbound traffic through a central gateway or appliance.
- One subnet can have only one associated route table.

## **What should we study next?**

I recommend **Azure VNet Peering in depth** next.

It will complete the networking foundation:

1. Virtual Network
2. Hub-and-Spoke
3. Azure Firewall
4. NSG
5. UDR
6. VNet Peering

