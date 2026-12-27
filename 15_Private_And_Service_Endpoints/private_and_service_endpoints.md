# **Azure Private Endpoint and Service Endpoint – Complete Notes (Basic to Advanced)**

These notes cover both concepts from fundamentals to enterprise architecture, including traffic flow, DNS, security, Hub-and-Spoke integration, Terraform implementation, troubleshooting, and interview questions.

**Primary source:** Microsoft Learn documentation only. I’ll use Microsoft’s official documentation as the reference for the technical explanations and examples.

## **1. Why do we need Private Endpoints and Service Endpoints?**

In Azure, services such as Storage Accounts, Azure SQL Database, and Key Vault are commonly accessed over network connections.

By default, many Azure PaaS services have public endpoints. This means clients can potentially access them through a public IP address, subject to authentication and firewall rules.

Consider this architecture:

**Traditional public endpoint access**

**Azure VM**

Inside your VNet

Public network path

**Public endpoint**

Azure Storage / SQL / Key Vault

This creates some challenges:

- Traffic may use a public endpoint.
- Network isolation requirements can be harder to meet.
- Organisations may want to restrict access to selected virtual networks.
- They may want to prevent direct public network access to PaaS resources.

Azure provides two networking features to address these requirements:

| Feature          | Main purpose                                                                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Private Endpoint | Gives a PaaS service a private IP address in your VNet using Azure Private Link.                                                       |
| Service Endpoint | Extends a VNet's identity to an Azure service over its service endpoint route, while the service continues to use its public endpoint. |

**Important:** A Private Endpoint and a Service Endpoint are not the same technology. The biggest difference is how the service is reached.

## **2. Azure Private Endpoint**

### **2.1 What is a Private Endpoint?**

A **Private Endpoint** is a network interface (NIC) with a private IP address from a subnet in your Virtual Network. It connects your VNet privately to a specific Azure service or supported customer-owned service through Azure Private Link.

For example:

- Storage Account: Blob, File, Queue, Table.
- Azure SQL Database.
- Azure Key Vault.
- Azure Cosmos DB.
- Other services that support Private Link.

Suppose your Storage Account is named `stgprod001`.

You create a Private Endpoint in your VNet. Azure assigns it a private IP address, for example `10.10.2.5`.

Your application can then access the Storage Account using its normal service hostname, while DNS resolves that hostname to the private IP.

Microsoft reference: [What is a private endpoint?](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview?utm_source=chatgpt.com)

### **2.2 Private Endpoint architecture**

[Connect to a storage account from a VM via private endpoint - Code Samples | Microsoft Learn](https://images.openai.com/static-rsc-4/iumwN6CtNtep7_xZrfvigrCktz_2zfpEvyD31PQ1VuFWkxiiBfnw7GGnGDg50pI--D3XkZBBbvvCUK6P0R_0tmmetixhnSF1USgtS9DEPjhgeIHQkncJ7sMNiNuC7l7qTQXVCGYD3HKscwBi5NDXJc3NHsOaTmQLImz69mgna68?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/samples/azure/azure-quickstart-templates/blob-storage-private-endpoint/?utm_source=chatgpt.com)

Conceptual traffic flow:

```plaintext
                 Azure Virtual Network
              10.10.0.0/16
        +--------------------------------+
        |                                |
        |   Application VM               |
        |   10.10.1.4                    |
        |         |                      |
        |         | DNS lookup           |
        |         v                      |
        |   Private DNS Zone             |
        |   privatelink.blob.core...     |
        |         |                      |
        |         v                      |
        |   Private Endpoint NIC         |
        |   10.10.2.5                    |
        +---------|----------------------+
                  |
                  | Azure Private Link
                  | Microsoft backbone
                  v
          +----------------------+
          | Azure Storage Account|
          | stgprod001           |
          | Blob service         |
          +----------------------+
```

**Important:** The Private Endpoint is not the Storage Account itself. It is the private network interface that provides connectivity to the Storage Account's selected service subresource.

### **2.3 Important Private Endpoint components**

| Component              | Purpose                                                                  |
| ---------------------- | ------------------------------------------------------------------------ |
| VNet                   | Network where the consumer workload runs.                                |
| Subnet                 | Subnet where the Private Endpoint is deployed.                           |
| Private Endpoint       | Provides private connectivity to the target resource.                    |
| Private IP             | IP allocated to the endpoint NIC from the subnet.                        |
| Private Link           | Azure platform technology that carries traffic privately to the service. |
| Target resource        | Storage, SQL, Key Vault, or another supported service.                   |
| Subresource / Group ID | Identifies the specific service component being connected to.            |
| Private DNS Zone       | Resolves the service hostname to the endpoint's private IP.              |

### **2.4 What is a subresource or Group ID?**

A single Azure service can expose multiple subresources. A Private Endpoint connects to a particular supported subresource, not automatically to every component of the service.

For example, Azure Storage supports different endpoint types:

| Storage service        | Group ID |
| ---------------------- | -------- |
| Blob                   | `blob`   |
| File                   | `file`   |
| Queue                  | `queue`  |
| Table                  | `table`  |
| Data Lake Storage Gen2 | `dfs`    |

If your application uses both Blob and File services, you may need separate Private Endpoints for those subresources.

This is an important point in real-world architecture: creating a Blob Private Endpoint does not automatically provide private connectivity to the File service.

### **2.5 How does a Private Endpoint work?**

Let's understand the sequence.

1. An administrator creates a Private Endpoint for a Storage Account.
2. Azure creates a network interface in the selected subnet.
3. Azure assigns a private IP address to that NIC.
4. A Private Endpoint connection is established with the target resource.
5. The resource owner may need to approve the connection, depending on permissions and configuration.
6. DNS is configured so the normal Storage Account hostname resolves to the private endpoint IP.
7. The application connects to the Storage Account using its usual hostname.
8. Traffic reaches the service through Azure Private Link over the Microsoft backbone.

For example:

```plaintext
Storage hostname:
stgprod001.blob.core.windows.net

DNS resolution:
stgprod001.blob.core.windows.net
             |
             v
stgprod001.privatelink.blob.core.windows.net
             |
             v
          10.10.2.5
```

The application generally does not need to change its connection string or hostname.

Microsoft reference: [Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns?utm_source=chatgpt.com).

### **2.6 Private Endpoint connection approval**

A Private Endpoint connection can have different statuses:

- **Pending:** Connection is waiting for approval.
- **Approved:** The resource owner has approved the connection.
- **Rejected:** The resource owner has rejected it.
- **Disconnected:** The connection is no longer active.

If the person creating the endpoint has the necessary permissions on the target resource, the connection may be approved automatically. Otherwise, the resource owner can review and approve it.

This is particularly important when connecting across subscriptions or tenants.

### **2.7 Does Private Endpoint disable public access?**

No. This is one of the most important interview points.

Creating a Private Endpoint does **not automatically disable the public endpoint** of the target resource.

For example, after creating a Storage Account Private Endpoint, the Storage Account may still be accessible through its public endpoint if public network access and firewall rules permit it.

For stronger isolation, configure the target resource to disable public network access or restrict it according to your security design.

**Remember:**

- Private Endpoint provides private connectivity.
- Public network access settings control whether public access is permitted.
- Authentication and authorization still control what the application can do.

Microsoft reference: [Private Endpoint network security](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview?utm_source=chatgpt.com).

## **3. Private DNS for Private Endpoints**

DNS is one of the most important parts of Private Endpoint implementation.

### **3.1 Why do we need Private DNS?**

Suppose your application connects to:

```plaintext
stgprod001.blob.core.windows.net
```

Without the correct DNS configuration, the hostname may resolve to a public IP address.

But your goal is to reach the Storage Account through the Private Endpoint.

Therefore, the DNS response must resolve the service hostname to the Private Endpoint's private IP.

Example:

| DNS name                                       | Expected result |
| ---------------------------------------------- | --------------- |
| `stgprod001.blob.core.windows.net`             | `10.10.2.5`     |
| `stgprod001.privatelink.blob.core.windows.net` | `10.10.2.5`     |

### **3.2 Common Private DNS zones**

| Azure service       | Private DNS zone                     |
| ------------------- | ------------------------------------ |
| Storage Blob        | `privatelink.blob.core.windows.net`  |
| Storage File        | `privatelink.file.core.windows.net`  |
| Storage Queue       | `privatelink.queue.core.windows.net` |
| Storage Table       | `privatelink.table.core.windows.net` |
| Azure SQL           | `privatelink.database.windows.net`   |
| Key Vault           | `privatelink.vaultcore.azure.net`    |
| Cosmos DB (SQL API) | `privatelink.documents.azure.com`    |

These are common examples. Always check the zone required for the specific service and subresource in Microsoft's documentation.

### **3.3 Private DNS Zone integration**

A typical configuration looks like this:

```plaintext
                 Azure VNet
              10.10.0.0/16
                     |
             +-------+-------+
             |               |
          VM App         Private Endpoint
          10.10.1.4         10.10.2.5
             |               |
             +-------+-------+
                     |
                     v
              Private DNS Zone
      privatelink.blob.core.windows.net
                     |
                     v
              A record:
              stgprod001 -> 10.10.2.5
```

You generally configure:

1. A Private DNS Zone.
2. A DNS A record for the Private Endpoint.
3. A Virtual Network Link between the Private DNS Zone and the VNet.
4. A Private DNS Zone Group on the Private Endpoint to manage the DNS record automatically.

### **3.4 What if you have multiple VNets?**

Suppose your organisation has:

- Hub VNet.
- Development Spoke.
- Production Spoke.
- Shared Services Spoke.

If applications in different VNets need to resolve the Private Endpoint hostname, the DNS architecture must provide resolution to those networks.

Common approaches include:

- Linking the Private DNS Zone to multiple VNets.
- Using Azure Private DNS Resolver.
- Using central DNS servers with conditional forwarding.

A VNet link does not itself create network connectivity. Peering, VPN, ExpressRoute, and routing must also be correctly configured where needed.

### **3.5 On-premises access**

Private Endpoints can also be accessed from on-premises networks through connectivity such as:

- Site-to-Site VPN.
- ExpressRoute private peering.
- Connected and correctly routed VNets.

However, DNS must also be configured for on-premises clients. A common design uses Azure Private DNS Resolver or DNS forwarders to resolve the Private Endpoint hostname to its private IP.

Microsoft references:

- [Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns?utm_source=chatgpt.com)
- [Azure Private Link overview](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview/?utm_source=chatgpt.com).

## **4. Azure Service Endpoint**

### **4.1 What is a Service Endpoint?**

A **Service Endpoint** is a Virtual Network feature that allows resources in a selected subnet to access supported Azure PaaS services over an optimised route through the Azure backbone.

It extends the identity of your VNet to the Azure service so that the service can allow or deny access based on the originating subnet.

Unlike a Private Endpoint:

- It does not create a private IP address in your subnet for the PaaS resource.
- The Azure service continues to use its public endpoint.
- You configure the service endpoint on the subnet.
- You configure a VNet rule on the target service to allow that subnet.

Microsoft reference: [Azure virtual network service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview?wt.mc_id=AZ-MVP-5005255\&utm_source=chatgpt.com).

### **4.2 Service Endpoint architecture**

[Azure networking services overview | Microsoft Learn](https://images.openai.com/static-rsc-4/yxmK-76PcTH3r3xZtNskLzMZXlYo-0ohZc93byCJUSHTMVy8ok2PokO_Wl4P4jRPZd7QQ2hNCKFqs-0iVTqnEmJixfWexnCDP_qAuF0MmrEzNf6AWKnu_ZVQb_SRz6PNhTl2hkgYzbdCtYlhxlDYmnoHkBFnUxbu8iWmzNUx2Xo?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/networking/networking-overview?utm_source=chatgpt.com)

Conceptual flow:

```plaintext
             Azure Virtual Network
                  10.20.0.0/16
          +-------------------------+
          |                         |
          |     Application VM       |
          |        10.20.1.4         |
          |             |           |
          |             v           |
          |      Service Endpoint    |
          |      Microsoft.Storage   |
          +-------------|-----------+
                        |
                        | Optimised route
                        | Azure backbone
                        v
                +------------------+
                | Azure Storage    |
                | Public endpoint  |
                |                  |
                | VNet firewall    |
                | allows subnet    |
                +------------------+
```

The key difference is that the Storage Account still has a public endpoint. The Service Endpoint allows the Storage Account to recognise and authorise traffic from the configured VNet subnet.

### **4.3 How does a Service Endpoint work?**

Let's use an example.

You have:

- VNet: `vnet-prod`
- Subnet: `snet-app`
- VM: `10.20.1.4`
- Storage Account: `stgprod001`

The process is:

1. Enable the `Microsoft.Storage` service endpoint on `snet-app`.
2. Open the Storage Account's networking configuration.
3. Add a virtual network rule for `vnet-prod/snet-app`.
4. Configure the Storage Account firewall to deny access by default, if that is your security requirement.
5. The VM accesses the Storage Account through its normal hostname.
6. Azure routes the service traffic over its backbone.
7. The Storage Account recognises the permitted VNet subnet and allows the network connection, subject to other applicable controls.

**Important:** Enabling the Service Endpoint alone does not automatically secure the Storage Account. You must configure the target service's network rules too.

### **4.4 Which services support Service Endpoints?**

Examples include:

| Azure service            | Service endpoint name         |
| ------------------------ | ----------------------------- |
| Azure Storage            | `Microsoft.Storage`           |
| Azure SQL Database       | `Microsoft.Sql`               |
| Azure Key Vault          | `Microsoft.KeyVault`          |
| Azure Cosmos DB          | `Microsoft.AzureCosmosDB`     |
| Azure Container Registry | `Microsoft.ContainerRegistry` |
| Azure Service Bus        | `Microsoft.ServiceBus`        |
| Azure Event Hubs         | `Microsoft.EventHub`          |

Availability varies by service and region. Check Microsoft's current supported-services documentation before implementing.

### **4.5 What happens to the source IP?**

This is an important technical detail.

Without a Service Endpoint, Azure service firewall rules commonly see the public source IP used by the VM's outbound path.

With a Service Endpoint, traffic from the configured subnet is identified using the VNet/subnet identity, and the service sees the VM's private IPv4 address for this service traffic rather than relying on the public source IP.

This means you should review existing IP-based firewall rules when enabling a Service Endpoint, because those rules may no longer match.

### **4.6 Service Endpoint configuration**

You configure Service Endpoints in two places:

**At the VNet subnet level:**

```plaintext
VNet: vnet-prod
  |
  +-- Subnet: snet-app
          |
          +-- Service Endpoint: Microsoft.Storage
```

**At the target service level:**

```plaintext
Storage Account: stgprod001
  |
  +-- Networking
         |
         +-- Virtual network rules
                 |
                 +-- vnet-prod / snet-app
```

Both configurations are important for the intended access restriction.

### **4.7 Service Endpoint Policies**

A Service Endpoint Policy lets you restrict which Azure Storage accounts can be accessed through Service Endpoints from an associated subnet.

For example, suppose a subnet has a Storage Service Endpoint enabled. Without additional restrictions, the network rule model can permit access to multiple Storage Accounts that have allowed that subnet.

A Service Endpoint Policy can help restrict that access to approved Storage Accounts.

**Remember:** Service Endpoint Policies are a more specific control for Storage traffic. They are not a replacement for Private Endpoints or Storage Account authentication and authorisation.

Microsoft reference: [Service Endpoint Policies and limitations](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview?wt.mc_id=AZ-MVP-5005255\&utm_source=chatgpt.com).

## **5. Private Endpoint vs Service Endpoint**

This is the most important comparison for interviews and architecture decisions.

| Feature                   | Private Endpoint                               | Service Endpoint                                     |
| ------------------------- | ---------------------------------------------- | ---------------------------------------------------- |
| Technology                | Azure Private Link                             | VNet Service Endpoint                                |
| IP address                | Private IP in your VNet                        | No private IP for the PaaS service in your VNet      |
| Service endpoint          | Private IP is used to reach the service        | Service retains public endpoint                      |
| Configuration             | Private Endpoint in a subnet                   | Enabled on the subnet                                |
| DNS                       | Private DNS commonly required                  | Normally uses public service DNS                     |
| Network path              | Microsoft backbone through Private Link        | Optimised Azure backbone route                       |
| Target scope              | Specific resource and subresource              | VNet/subnet identity for a supported service         |
| On-premises access        | Supported through private connectivity and DNS | Not directly supported from on-premises              |
| Public access             | Can be disabled separately                     | Service public endpoint remains                      |
| Cross-region access       | Supported where service supports it            | Depends on service endpoint type and service support |
| Data exfiltration control | Stronger resource-level isolation              | Less granular; service-level network rules           |
| Cost                      | Private Endpoint charges may apply             | No additional Service Endpoint charge                |

Microsoft references:

- [Azure Private Link FAQ](https://learn.microsoft.com/en-us/azure/private-link/private-link-faq?utm_source=chatgpt.com)
- [Private access to Azure PaaS services](https://learn.microsoft.com/en-us/azure/networking/design-guide/private-platform-as-a-service?utm_source=chatgpt.com)

### **5.1 Which one should you use?**

**Use Private Endpoint when:**

- You need a private IP address for the PaaS service.
- You want to disable public network access.
- You need private access from on-premises through VPN or ExpressRoute.
- You need resource-level network isolation.
- Your security architecture requires tighter data-exfiltration controls.

**Use Service Endpoint when:**

- You need a simpler VNet-to-PaaS access restriction.
- You are comfortable with the service's public endpoint remaining in use.
- You want to restrict access using subnet identity.
- You do not need private endpoint connectivity from on-premises.

Microsoft recommends Private Link and Private Endpoints for secure private access to Azure-hosted services.

## **6. Private Endpoint and Service Endpoint with Hub-and-Spoke**

Let's connect these concepts to the Hub-and-Spoke architecture you have already studied.

### **6.1 Private Endpoint in Hub-and-Spoke**

[ハブ アンド スポーク ネットワークでのAzure Private Link - Azure Architecture Center | Microsoft Learn](https://images.openai.com/static-rsc-4/-Xgw1NzG_0phbIVlw4swgE2oGnszCfmhKKSjP155iqRTRMIN9UUigKD2Bnk86FvKOYCq50kFkPoBk5YH1mo1OHC_4yQcgvcFV1D_NS9NISlBL_Rab_SnRXmAyXq4xSpI0qHdCAn3cmZl3-CNe3arpMBFEDVTyqh-mHuUpMf-hTc?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ja-jp/azure/architecture/guide/networking/private-link-hub-spoke-network?utm_source=chatgpt.com)

Example:

```plaintext
                  Hub VNet
               10.0.0.0/16
                     |
              Azure Firewall
                     |
              VNet Peering
                     |
        +------------+-------------+
        |                          |
   Dev Spoke                  Prod Spoke
  10.1.0.0/16                10.2.0.0/16
        |                          |
     App VM                     App VM
        |                          |
        +------------+-------------+
                     |
               Private Endpoint
                  10.2.2.5
                     |
                Azure Storage
```

The endpoint can be deployed in a dedicated subnet in a Spoke or in another appropriately designed VNet.

Key requirements:

- VNet peering and routing must allow the clients to reach the Private Endpoint IP.
- DNS must resolve the Storage hostname to that private IP.
- NSGs, UDRs and firewall policies must permit the intended traffic.
- Public network access on the target service should be configured according to the security requirement.

### **6.2 Service Endpoint in Hub-and-Spoke**

You can enable a Service Endpoint independently on the application subnet in each Spoke.

```plaintext
           Hub VNet
               |
        VNet Peering
          /       \
         /         \
   Dev Spoke     Prod Spoke
      |              |
  App Subnet      App Subnet
      |              |
  Microsoft.Storage Microsoft.Storage
      |              |
      +-------+------+
              |
        Azure Storage
       VNet firewall rules
```

Each allowed subnet must be configured in the Storage Account's virtual network rules.

### **6.3 Private Endpoint and Azure Firewall**

A common interview question is:

**Does traffic to a Private Endpoint bypass Azure Firewall?**

Not necessarily. It depends on your routing and security architecture.

- If the Private Endpoint is directly reachable through the VNet routing table, traffic can travel directly to it.
- If a UDR directs the traffic to Azure Firewall or another network virtual appliance, the traffic can be inspected there, subject to supported routing and Private Endpoint network policies.
- You must consider return routing and avoid asymmetric paths.

Private Endpoint network policies can be enabled for NSG and UDR enforcement on the relevant subnet. Review the current feature requirements before applying them.

**Important distinction:** A Service Endpoint creates a service-specific route. That route can affect forced-tunnelling designs because matching service traffic can use the Azure backbone instead of following a general default route such as `0.0.0.0/0`.

## **7. Security considerations and best practices**

1. Prefer Private Endpoints for sensitive PaaS workloads that require private network access.
2. Disable public network access on the target resource when private-only access is required and supported.
3. Use Private DNS Zones and validate DNS resolution from every client network.
4. Use separate Private Endpoints for the required service subresources.
5. Approve only trusted Private Endpoint connection requests.
6. Apply NSGs and UDRs where required and supported.
7. Use Azure RBAC and service-level authentication; a Private Endpoint does not replace identity-based security.
8. Review private endpoint DNS when using custom DNS servers.
9. Avoid creating unnecessary duplicate Private Endpoints for the same resource in networks sharing a common DNS configuration.
10. Use Service Endpoint Policies where appropriate to restrict Storage access.
11. Monitor Private Endpoint connectivity and service access.
12. Test both private connectivity and public access restrictions.

## **8. Terraform implementation**

Since you are learning Azure infrastructure automation, understand how both features are implemented using Terraform.

### **8.1 Terraform – Private Endpoint for Azure Storage Blob**

The following example assumes you already have a Storage Account and a VNet.

**Step 1: Create a subnet for the Private Endpoint**

```hcl
resource "azurerm_subnet" "private_endpoint" {
  name                 = "snet-private-endpoint"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.10.2.0/24"]
}
```

**Step 2: Create a Private DNS Zone**

```hcl
resource "azurerm_private_dns_zone" "blob" {
  name                = "privatelink.blob.core.windows.net"
  resource_group_name = azurerm_resource_group.main.name
}
```

**Step 3: Link the DNS Zone to the VNet**

```hcl
resource "azurerm_private_dns_zone_virtual_network_link" "blob" {
  name                  = "blob-dns-link"
  resource_group_name   = azurerm_resource_group.main.name
  private_dns_zone_name = azurerm_private_dns_zone.blob.name
  virtual_network_id    = azurerm_virtual_network.main.id
}
```

**Step 4: Create the Private Endpoint**

```hcl
resource "azurerm_private_endpoint" "storage_blob" {
  name                = "pe-storage-blob"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  subnet_id           = azurerm_subnet.private_endpoint.id

  private_service_connection {
    name                           = "storage-blob-connection"
    private_connection_resource_id = azurerm_storage_account.main.id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "blob-dns-zone-group"
    private_dns_zone_ids = [
      azurerm_private_dns_zone.blob.id
    ]
  }
}
```

**Step 5: Disable public access on the Storage Account**

For a private-only Storage Account design, configure the Storage Account with:

```hcl
public_network_access_enabled = false
```

Add this argument to the existing `azurerm_storage_account` resource.

The private DNS zone group associates the DNS zone with the endpoint so Azure can manage the required DNS records.

### **8.2 Terraform – Service Endpoint for Azure Storage**

For a Service Endpoint, you do not create a Private Endpoint NIC or Private DNS Zone.

**Step 1: Enable the Service Endpoint on the subnet**

```hcl
resource "azurerm_subnet" "app" {
  name                 = "snet-app"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.20.1.0/24"]

  service_endpoints = [
    "Microsoft.Storage"
  ]
}
```

**Step 2: Configure the Storage Account network rules**

```hcl
resource "azurerm_storage_account_network_rules" "storage" {
  storage_account_id = azurerm_storage_account.main.id

  default_action = "Deny"
  bypass         = ["AzureServices"]

  virtual_network_subnet_ids = [
    azurerm_subnet.app.id
  ]
}
```

This restricts network access to the configured subnet and any explicitly permitted bypass categories. Storage authentication and authorisation are still required.

**Terraform comparison**

| Terraform resource/property             | Private Endpoint                     | Service Endpoint                                    |
| --------------------------------------- | ------------------------------------ | --------------------------------------------------- |
| `azurerm_private_endpoint`              | Required                             | Not required                                        |
| `azurerm_private_dns_zone`              | Commonly required                    | Not required                                        |
| `private_service_connection`            | Required                             | Not required                                        |
| `service_endpoints`                     | Not required                         | Required on subnet                                  |
| `azurerm_storage_account_network_rules` | Optional, depending on access design | Used to allow subnet                                |
| `public_network_access_enabled`         | Can be disabled                      | Usually remains enabled for service endpoint access |

These are illustrative snippets, not a complete deployable module. Check your AzureRM provider version and existing resource configuration before applying them. In particular, avoid defining two competing subnet resources for the same subnet.

## **9. Troubleshooting**

### **9.1 Private Endpoint troubleshooting**

| Problem                              | Possible reason                          | What to check                             |
| ------------------------------------ | ---------------------------------------- | ----------------------------------------- |
| Application cannot connect           | Incorrect DNS                            | Run `nslookup`                            |
| Public IP returned                   | Private DNS not configured or not linked | Check Private DNS Zone and VNet link      |
| Connection timeout                   | NSG or UDR issue                         | Check effective rules and routes          |
| Connection pending                   | Approval not completed                   | Check Private Endpoint connection status  |
| Storage Blob works but File does not | Only Blob subresource configured         | Create/configure File endpoint            |
| On-premises cannot connect           | Routing or DNS issue                     | Check VPN/ExpressRoute and DNS forwarding |
| Public access still works            | Public access not disabled               | Check target resource networking settings |

Useful commands:

```powershell
nslookup stgprod001.blob.core.windows.net
```

```powershell
Test-NetConnection stgprod001.blob.core.windows.net -Port 443
```

Expected DNS result in a correctly configured private environment:

```plaintext
Name:    stgprod001.blob.core.windows.net
Address: 10.10.2.5
```

### **9.2 Service Endpoint troubleshooting**

| Problem                                | Possible reason                 | What to check                    |
| -------------------------------------- | ------------------------------- | -------------------------------- |
| VM cannot access Storage               | Service Endpoint not enabled    | Check subnet configuration       |
| Access denied                          | VNet rule missing               | Check Storage Account networking |
| Access denied after enabling endpoint  | Old public IP firewall rule     | Review Storage firewall rules    |
| Works from one subnet only             | Other subnet not authorised     | Add the other subnet's VNet rule |
| Forced tunnelling behaves unexpectedly | Service-specific route selected | Inspect Effective Routes         |
| Access to unintended Storage Accounts  | Subnet identity rule is broad   | Consider Service Endpoint Policy |

Useful commands:

```powershell
nslookup stgprod001.blob.core.windows.net
```

```powershell
Test-NetConnection stgprod001.blob.core.windows.net -Port 443
```

**Remember:** A successful DNS lookup does not prove that network access or Storage authorisation will succeed.

## **10. Interview questions and answers**

**Q1. What is an Azure Private Endpoint?**

A Private Endpoint is a network interface with a private IP address from a VNet subnet that connects privately to a supported Azure service using Azure Private Link.

**Q2. What is Azure Private Link?**

Azure Private Link is the underlying technology that provides private connectivity to Azure PaaS services, customer-owned services and supported partner services.

**Q3. What is the difference between Private Link and Private Endpoint?**

Private Link is the platform technology. A Private Endpoint is the network interface deployed in the consumer's VNet to use that technology.

**Q4. Does creating a Private Endpoint disable public access?**

No. Public network access must be disabled or restricted separately on the target service.

**Q5. Why is Private DNS required?**

It ensures the service hostname resolves to the Private Endpoint's private IP address rather than the public endpoint address.

**Q6. Can we access a Private Endpoint from on-premises?**

Yes, through private network connectivity such as VPN or ExpressRoute private peering, with appropriate routing and DNS configuration.

**Q7. Can one Private Endpoint connect to multiple Storage subresources?**

A Private Endpoint connection targets a particular subresource. Separate endpoints may be required for Blob, File, Queue and other subresources.

**Q8. What is a Service Endpoint?**

It enables optimised connectivity from a VNet subnet to supported Azure services over the Azure backbone and allows the service to recognise the originating subnet.

**Q9. Does Service Endpoint provide a private IP to Storage?**

No. The Storage Account continues to use its public endpoint.

**Q10. Where do we enable a Service Endpoint?**

On the VNet subnet, and then configure the target service's virtual network firewall rules to allow that subnet.

**Q11. What is the major difference between Private Endpoint and Service Endpoint?**

Private Endpoint provides a private IP address for the target service in your VNet. Service Endpoint provides subnet-based identity and an optimised route to the service's public endpoint.

**Q12. Can we use Service Endpoints from on-premises?**

No. Service Endpoints are designed for traffic originating from Azure VNets, not direct on-premises traffic.

**Q13. What happens if DNS is not configured correctly for a Private Endpoint?**

The application may resolve the public service address instead of the private IP and fail to reach the service when public access is restricted.

**Q14. Does a Private Endpoint bypass NSG and UDR controls?**

Not inherently. Private Endpoint network policies can be configured to apply NSG and UDR controls, subject to the relevant platform requirements.

**Q15. Which option is better for a production enterprise environment?**

Private Endpoint is generally preferred where private-only access, resource-level isolation and data-exfiltration protection are required. The final design depends on the workload and security requirements.

**Q16. What is a Private Endpoint connection approval?**

It is the process by which the owner of the target resource approves or rejects a consumer's Private Endpoint connection request.

**Q17. What is a Private DNS Zone Group?**

It associates a Private Endpoint with one or more Private DNS Zones and helps manage the required DNS records.

**Q18. What is a Service Endpoint Policy?**

It is a policy that restricts which Azure Storage resources can be accessed through Service Endpoints from an associated subnet.

**Q19. Can Private Endpoints work across regions?**

Yes. The consumer VNet and Private Endpoint can connect to a supported Private Link resource in another region, subject to service availability and platform constraints.

**Q20. Does Private Endpoint replace authentication?**

No. It provides network-level connectivity. Authentication and authorisation are still required, such as Microsoft Entra ID, managed identities, RBAC or service-specific credentials.

## **11. Practical hands-on lab**

I recommend doing these labs in order so you understand the difference through actual implementation.

**Lab 1 – Private Endpoint for Storage**

Recommended first

1. Create a Resource Group and VNet.
2. Create an application subnet and a Private Endpoint subnet.
3. Create a Storage Account.
4. Create a Blob Private Endpoint.
5. Create and link the Private DNS Zone.
6. Test DNS resolution from an Azure VM.
7. Disable public network access and test again.

**Lab 2 – Service Endpoint for Storage**

1. Create another VNet and application subnet.
2. Enable `Microsoft.Storage` on the subnet.
3. Add the subnet to the Storage Account's virtual network rules.
4. Set the default network action to Deny.
5. Test Storage access from the allowed subnet.
6. Test access from a different, unauthorised subnet.

**Lab 3 – Enterprise architecture**

1. Build Hub-and-Spoke VNets.
2. Connect the Spokes using VNet Peering.
3. Deploy a Storage Private Endpoint in a Spoke.
4. Configure central DNS resolution.
5. Test access from both Spokes and an on-premises simulation.
6. Apply NSG and UDR controls and validate connectivity.

## **12. Quick revision**

**Private Endpoint**

- Private IP address in your VNet.
- Uses Azure Private Link.
- Connects to a specific resource and subresource.
- Private DNS is commonly required.
- Supports private connectivity from on-premises through VPN/ExpressRoute.
- Public access must be restricted separately.

**Service Endpoint**

- Configured on a VNet subnet.
- Does not create a private IP for the PaaS service.
- Service continues to use its public endpoint.
- Uses VNet/subnet identity for network authorisation.
- Target service firewall must allow the subnet.
- Not directly usable from on-premises.

## **13. Official Microsoft documentation**

All technical references used for these notes are from Microsoft Learn.

1. [What is a Private Endpoint?](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview?utm_source=chatgpt.com)
2. [What is Azure Private Link?](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview/?utm_source=chatgpt.com)
3. [Private Endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns?utm_source=chatgpt.com)
4. [Azure Virtual Network Service Endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview?wt.mc_id=AZ-MVP-5005255\&utm_source=chatgpt.com)
5. [Azure Private Link FAQ](https://learn.microsoft.com/en-us/azure/private-link/private-link-faq?utm_source=chatgpt.com)
6. [Private access to Azure PaaS services](https://learn.microsoft.com/en-us/azure/networking/design-guide/private-platform-as-a-service?utm_source=chatgpt.com)
7. [Azure Private Link Service](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview?utm_source=chatgpt.com)

**My recommendation for your Azure DevOps/ Terraform preparation:** Master Private Endpoint and DNS first. In real enterprise projects, DNS resolution, private connectivity, public access restrictions and routing are often the areas that require the most troubleshooting.

Next, we can study **Azure Private DNS Resolver and DNS architecture** in depth, because it completes the Private Endpoint topic and is particularly important in Hub-and-Spoke and hybrid Azure environments.