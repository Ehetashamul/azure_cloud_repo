# **Azure Network Security Group (NSG) – Complete Notes: Beginner to Advanced**

## **1. What is an Azure NSG?**

**NSG stands for Network Security Group.**

An Azure Network Security Group is a network security feature that controls inbound and outbound network traffic to Azure resources.

It works like a security guard for your Azure Virtual Network.

You define rules to decide:

- Which source can communicate with your resource.
- Which destination can receive traffic.
- Which ports are allowed or blocked.
- Which protocols are permitted.
- Whether traffic should be allowed or denied.

**Simple example:**

Suppose you have an Azure Virtual Machine (VM).

You want:

- Allow SSH from your office IP.
- Allow HTTP traffic on port 80.
- Allow HTTPS traffic on port 443.
- Block SSH access from all other internet addresses.

You can configure these controls using NSG rules.

## **2. Where does NSG fit in Azure architecture?**

NSGs are commonly associated with:

1. Subnets
2. Network Interfaces (NICs)

[Chapter 11: Monitoring Networks in Azure | Designing and Implementing Microsoft Azure Networking Solutions](https://images.openai.com/static-rsc-4/YW4MsN-hbFQ8dTy0usF2TcPDxZ7Mlr4grSAr-xPcalTUBlQomFpIAFxFMMQfOkRh1i64Rp9MFhqQHUBVk6yvHgwe1rxLcc_OIRTFElsEFu8oZm8clTxmNYDt-Y9epUSJVYxYgZ1C7NTbCAOffDTYotIHP8lMctfA_amUBQqQ4A4?purpose=inline)

[subscription.packtpub.com](https://subscription.packtpub.com/book/cloud-and-networking/9781803242033/14/ch14lvl1sec15/understanding-nsg-flow-logs?utm_source=chatgpt.com)

Example architecture:

```plaintext
              Azure Virtual Network
                10.0.0.0/16
                      |
              -----------------
              |               |
           Web Subnet       DB Subnet
           10.0.1.0/24      10.0.2.0/24
              |               |
           NSG-Web           NSG-DB
              |               |
           Web VM           DB VM
```

- NSG-Web controls traffic entering and leaving the Web subnet.
- NSG-DB controls traffic entering and leaving the Database subnet.

**Important:** You can associate an NSG with a subnet, a NIC, or both.

If both are applied, traffic must satisfy the applicable rules at both levels.

## **3. What does an NSG rule contain?**

Every NSG rule has important properties.

| Property         | Meaning                          |
| ---------------- | -------------------------------- |
| Name             | Name of the rule                 |
| Priority         | Determines rule evaluation order |
| Source           | Where traffic originates         |
| Source port      | Port used by the source          |
| Destination      | Where traffic is going           |
| Destination port | Port on the destination          |
| Protocol         | TCP, UDP, ICMP or Any            |
| Action           | Allow or Deny                    |
| Direction        | Inbound or Outbound              |

### **Example: Allow SSH**

Suppose you want to allow SSH access to an Azure Linux VM.

| Property         | Value                 |
| ---------------- | --------------------- |
| Name             | Allow-SSH             |
| Priority         | 100                   |
| Source           | Your office public IP |
| Source port      | `*`                   |
| Destination      | Any                   |
| Destination port | 22                    |
| Protocol         | TCP                   |
| Action           | Allow                 |
| Direction        | Inbound               |

This rule allows SSH connections from the specified source IP.

**Why source port is&#x20;**`*`**?**

Because the client normally uses a dynamically assigned source port. The destination SSH service listens on port 22.

## **4. Inbound and Outbound Rules**

This is one of the most important NSG concepts.

### **A. Inbound Rules**

Inbound rules control traffic coming into a resource or subnet.

Example:

An administrator wants to connect to a Linux VM using SSH.

```plaintext
Administrator Laptop
       |
       | SSH - TCP 22
       v
Azure NSG
       |
       | Allow
       v
Azure Linux VM
```

The inbound rule permits the connection.

Common inbound ports:

| Port | Protocol | Purpose    |
| ---- | -------- | ---------- |
| 22   | TCP      | SSH        |
| 3389 | TCP      | RDP        |
| 80   | TCP      | HTTP       |
| 443  | TCP      | HTTPS      |
| 1433 | TCP      | SQL Server |

### **B. Outbound Rules**

Outbound rules control traffic leaving a resource or subnet.

Example:

Your Azure VM needs to access a website.

```plaintext
Azure Linux VM
      |
      | HTTPS - TCP 443
      v
Azure NSG
      |
      | Allow
      v
Internet
```

An outbound rule determines whether the traffic is allowed to leave.

Common outbound scenarios:

- VM accessing the internet.
- Application accessing an external API.
- Application connecting to a database in another network.
- VM downloading software updates.

**Remember:**

- Inbound = Traffic coming in.
- Outbound = Traffic going out.

## **5. NSG Rule Priority**

Priority determines the order in which Azure evaluates NSG rules.

The priority range is:

100–4096

- Lower number = Higher priority.
- Higher number = Lower priority.
- Azure evaluates rules in ascending priority order.
- Once a matching rule is found, evaluation stops.

### **Example**

Suppose you configure these rules:

| Rule       | Priority | Port | Action |
| ---------- | -------- | ---- | ------ |
| Allow-SSH  | 100      | 22   | Allow  |
| Deny-SSH   | 200      | 22   | Deny   |
| Allow-HTTP | 300      | 80   | Allow  |

What happens when someone tries to connect using SSH?

**Answer:** SSH is allowed because priority 100 is evaluated before priority 200.

```plaintext
Incoming SSH request
        |
        v
Priority 100: Allow SSH
        |
        v
      ALLOW
        |
     Stop evaluation
```

The Deny-SSH rule at priority 200 is never reached for that traffic.

### **Important interview question**

What happens if two rules have the same priority?

Azure requires unique priorities within an NSG for custom security rules. You cannot create two custom rules with the same priority.

## **6. Default NSG Rules**

Every NSG automatically contains default security rules.

You don't create these rules manually.

Azure provides default rules for inbound and outbound traffic.

### **Default inbound rules**

| Rule                          | Priority | Action |
| ----------------------------- | -------- | ------ |
| AllowVNetInBound              | 65000    | Allow  |
| AllowAzureLoadBalancerInBound | 65001    | Allow  |
| DenyAllInBound                | 65500    | Deny   |

### **Default outbound rules**

| Rule                  | Priority | Action |
| --------------------- | -------- | ------ |
| AllowVNetOutBound     | 65000    | Allow  |
| AllowInternetOutBound | 65001    | Allow  |
| DenyAllOutBound       | 65500    | Deny   |

**Important concepts:**

- Custom rules have priority values from 100 to 4096.
- Default rules have priority values from 65000 onward.
- Custom rules are evaluated before default rules.
- Default rules cannot be deleted, but custom rules can override their behaviour by matching earlier.

For example, if you want to block outbound internet traffic, create a custom Deny rule with priority 200. It will be evaluated before the default `AllowInternetOutBound` rule.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

## **7. NSG Rule Evaluation – How it works**

Let's understand the complete flow.

Suppose:

- VM IP: `10.1.1.4`
- Destination: `10.2.1.4`
- Destination port: `1433`
- Protocol: TCP

Your NSG has:

| Priority | Rule      | Action |
| -------- | --------- | ------ |
| 100      | Allow-SQL | Allow  |
| 200      | Deny-SQL  | Deny   |

Traffic flow:

```plaintext
Application VM
  10.1.1.4
      |
      | TCP 1433
      v
   NSG Rules
      |
      v
Priority 100
Allow-SQL
      |
      v
    ALLOW
```

The first matching rule decides the result.

### **Inbound and outbound evaluation**

For a new connection:

- The destination side's inbound rules evaluate incoming traffic.
- The source side's outbound rules evaluate outgoing traffic.
- If both a subnet NSG and NIC NSG apply, both must permit the traffic.

**Important:** NSGs are stateful. When an outbound connection is allowed, its response traffic is automatically permitted by connection tracking. You generally don't need a separate inbound rule just for the response.

## **8. NSG Association – Subnet vs NIC**

You can attach an NSG at two levels.

[Network security groups and application security groups | Microsoft Learn](https://images.openai.com/static-rsc-4/0UgSy9wt9iejYru9u1mJFi6cbNCnxg8z2QpO5gmSvrDcxgHB4qnIk_t-gwutKtvIS6G_6i-wyutIE1yWWbp5YvoprEkGKXX7mdtMBNRI2jfqsNTaWNWpijiQ4lpDbuCq6nSEmAd2ROnqImLh4ZJF40krSX5ZnMqKhxiwjSvORZ0?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/networking/design-guide/network-application-security-groups?utm_source=chatgpt.com)

### **A. Subnet-level NSG**

An NSG associated with a subnet protects the resources within that subnet.

Example:

```plaintext
Virtual Network
      |
      v
Web Subnet
      |
      v
NSG-Web
      |
  -----------
  |         |
 Web VM 1  Web VM 2
```

Both VMs are subject to the subnet NSG.

### **B. NIC-level NSG**

An NSG associated with a network interface protects traffic to and from that particular NIC.

Example:

```plaintext
Virtual Network
      |
      v
Application Subnet
      |
  -------------
  |           |
 VM 1        VM 2
  |           |
NIC NSG     No NIC NSG
```

Only VM 1 has the additional NIC-level NSG.

### **Subnet NSG vs NIC NSG**

| Subnet NSG                             | NIC NSG                                |
| -------------------------------------- | -------------------------------------- |
| Applies to resources in the subnet     | Applies to the associated NIC          |
| Useful for common subnet security      | Useful for VM-specific security        |
| Easier to manage shared rules          | More granular control                  |
| One NSG can protect multiple resources | Can be associated with individual NICs |

**Best practice:** Use subnet-level NSGs for common security boundaries and NIC-level NSGs when you genuinely need additional per-resource controls.

## **9. Application Security Groups (ASG)**

ASG stands for Application Security Group.

It allows you to group Azure VM network interfaces logically and use those groups as source or destination references in NSG rules.

Instead of writing individual VM IP addresses in every NSG rule, you can use ASGs.

### **Example without ASG**

Suppose you have three web servers:

- `10.1.1.4`
- `10.1.1.5`
- `10.1.1.6`

You want all of them to communicate with the application servers on port 8080.

You would otherwise need to manage the individual IP addresses in your security rules.

### **Example with ASG**

```plaintext
             NSG Rule
          Allow TCP 8080
                 |
                 v
          ASG-WebServers
            /    |    \
           /     |     \
        Web1    Web2   Web3
```

You can create:

- `ASG-WebServers`
- `ASG-AppServers`

Then define a rule:

| Property         | Value          |
| ---------------- | -------------- |
| Source           | ASG-WebServers |
| Destination      | ASG-AppServers |
| Protocol         | TCP            |
| Destination port | 8080           |
| Action           | Allow          |

The rule allows traffic from the WebServers group to the AppServers group on port 8080.

**Remember:** ASG is a logical grouping mechanism. It does not replace NSG; it makes NSG rules easier to manage.

Important limitation: ASGs are used within the supported VNet context and are not a universal replacement for IP addresses, service tags or cross-network routing.

## **10. Service Tags in NSG**

A **Service Tag** is a predefined group of IP address prefixes representing an Azure service or network category.

Instead of manually entering IP addresses, you can use service tags in NSG rules.

### **Why are Service Tags useful?**

Suppose your VM needs to communicate with Azure Storage.

Azure Storage uses multiple IP address ranges, which can change over time.

Without service tags, you may need to maintain those IP addresses manually.

With a service tag, you can simply configure:

```plaintext
Destination: Storage
Protocol: TCP
Port: 443
Action: Allow
```

Azure maintains the IP prefixes associated with the service tag.

### **Important Service Tags**

| Service Tag           | Purpose                                                                 |
| --------------------- | ----------------------------------------------------------------------- |
| VirtualNetwork        | Represents the virtual network and certain connected network prefixes   |
| Internet              | Represents IP address space outside the VNet that is publicly reachable |
| AzureLoadBalancer     | Represents Azure's infrastructure load balancer                         |
| Storage               | Represents Azure Storage service IP prefixes                            |
| Sql                   | Represents Azure SQL service IP prefixes                                |
| AzureCloud            | Represents Azure public cloud IP address ranges                         |
| AzureMonitor          | Represents Azure Monitor service IP prefixes                            |
| VirtualNetworkGateway | Represents virtual network gateway infrastructure                       |

### **Example**

Allow a VM to access Azure Storage over HTTPS.

| Property         | Value          |
| ---------------- | -------------- |
| Direction        | Outbound       |
| Source           | VirtualNetwork |
| Destination      | Storage        |
| Protocol         | TCP            |
| Destination port | 443            |
| Action           | Allow          |

```plaintext
Azure VM
   |
   | HTTPS - TCP 443
   v
NSG
   |
   | Destination: Storage
   | Action: Allow
   v
Azure Storage
```

**Interview question: What is the difference between a Service Tag and an ASG?**

- Service Tag represents IP address ranges for Azure services or network categories.
- ASG represents a logical group of application VM network interfaces.

Official reference: [NSG rules and supported source/destination values](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview?utm_source=chatgpt.com).

## **11. Important NSG Concepts – Any, CIDR and Port Ranges**

When configuring NSG rules, you will frequently see these values.

### **A. Any (**`*`**)**

`*` means any value for that field.

For example:

```plaintext
Source: *
Destination: *
Protocol: *
Port: *
```

This represents unrestricted matching for those fields. The action still determines whether traffic is allowed or denied.

### **B. CIDR notation**

CIDR stands for Classless Inter-Domain Routing.

Examples:

| CIDR          | Meaning                                    |
| ------------- | ------------------------------------------ |
| `10.0.0.0/16` | Addresses in a large private network range |
| `10.0.1.0/24` | A smaller subnet                           |
| `10.0.1.4/32` | One specific IPv4 address                  |
| `0.0.0.0/0`   | All IPv4 addresses                         |

### **C. Port ranges**

You can configure a single port or a range.

Examples:

```plaintext
22       SSH
80       HTTP
443      HTTPS
1000-2000
*
```

You can also configure multiple destination port ranges in a custom rule.

## **12. How NSG works with Azure Firewall**

This is particularly important because you have already studied Azure Firewall and Hub-and-Spoke architecture.

**NSG and Azure Firewall are complementary security controls.**

[Secure Azure Networks | Microsoft Press Store](https://images.openai.com/static-rsc-4/bdfdaUYuiVHpZ2e7baBPAxhZe9qC45Tb2RrENYGpRnGF9WsNKieucT96PEvXkKxifuqLeT1JSMW3z0wIIFjB2cdQBnLKa4O5Z42f245Jx067U2zaVdhi4OuJMDdpWXuXo8Vc6ada9rDBSB0-nTtTSZ3xR0cO-Oe4dKcTlpc6w50?purpose=inline)

[microsoftpressstore.com](https://www.microsoftpressstore.com/articles/article.aspx?p=3203550\&utm_source=chatgpt.com)

### **Example architecture**

```plaintext
                    Internet
                       |
                       |
                Azure Firewall
                 (Hub VNet)
                       |
                  VNet Peering
                       |
                 Spoke VNet
                       |
                   Web Subnet
                       |
                    NSG-Web
                       |
                    Web VM
                       |
                    App Subnet
                       |
                    NSG-App
                       |
                    App VM
```

### **Responsibility of each service**

| Security service | Responsibility                                       |
| ---------------- | ---------------------------------------------------- |
| Azure Firewall   | Centralised network traffic inspection and filtering |
| NSG-Web          | Controls network access to and from the Web subnet   |
| NSG-App          | Controls network access to and from the App subnet   |

### **Practical scenario**

Suppose:

- Web VM: `10.1.1.4`
- App VM: `10.1.2.4`
- Application port: `8080`

You want the Web VM to access the App VM on port 8080.

You configure:

**NSG-App inbound rule**

| Setting     | Value      |
| ----------- | ---------- |
| Source      | `10.1.1.4` |
| Destination | `10.1.2.4` |
| Protocol    | TCP        |
| Port        | 8080       |
| Action      | Allow      |

If the route between the two VMs sends traffic through Azure Firewall, the firewall must also allow that connection.

**Remember:** A traffic flow must satisfy every applicable security control along its path. Allowing traffic in an NSG does not override a firewall deny rule, and allowing it in Azure Firewall does not override an NSG deny rule.

## **13. NSG and Azure Load Balancer**

NSGs are also commonly used with Azure Load Balancer.

For example, you deploy two web VMs behind an Azure Load Balancer.

```plaintext
             Internet
                |
                v
        Azure Load Balancer
                |
         ----------------
         |              |
         v              v
       Web VM 1       Web VM 2
         |              |
         ----------------
                |
             NSG-Web
```

You may need to allow:

- HTTP traffic on port 80.
- HTTPS traffic on port 443.
- Health probe traffic from `AzureLoadBalancer`.

**Important:** The default NSG rule `AllowAzureLoadBalancerInBound` allows traffic from the AzureLoadBalancer service tag. If you create a custom Deny rule with a higher priority, you can block the health probes.

For a working load-balanced application, ensure the NSG permits the configured health probe port and the application traffic.

## **14. Troubleshooting NSG Issues**

Imagine you deployed a Linux VM in Azure, but you cannot connect to it using SSH.

How do you troubleshoot?

Follow this sequence:

## **NSG troubleshooting flow**

**1. Check VM status**

Is the VM running?

**2. Check NSG inbound rules**

Is TCP port 22 allowed?

**3. Check subnet and NIC NSGs**

Are there conflicting rules?

**4. Check routing and firewall**

Is the traffic reaching the VM?

**5. Check the VM itself**

Is SSH running? Is the OS firewall allowing it?

### **Important troubleshooting tools**

| Tool                     | Purpose                                                       |
| ------------------------ | ------------------------------------------------------------- |
| Effective Security Rules | Shows the combined NSG rules applicable to a NIC              |
| IP Flow Verify           | Checks whether a particular traffic flow is allowed or denied |
| Network Watcher          | Provides network troubleshooting tools                        |
| Connection Troubleshoot  | Helps diagnose connectivity between endpoints                 |
| Effective Routes         | Shows the routes applied to a NIC                             |

Useful links:

- [IP Flow Verify](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-ip-flow-verify-overview?utm_source=chatgpt.com)
- [Diagnose NSG traffic filtering](https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-traffic-filter-problem?utm_source=chatgpt.com)
- [Azure Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview?utm_source=chatgpt.com)

**Interview scenario:** Your NSG has an inbound Allow rule for SSH, but you still cannot connect.

Possible reasons:

1. Another NSG applied to the subnet or NIC denies the connection.
2. The source IP does not match the rule.
3. The VM has no valid route or public connectivity path.
4. Azure Firewall or another network device blocks the traffic.
5. The Linux SSH service is stopped.
6. The operating system firewall blocks the connection.

## **15. NSG using Terraform**

Now let's implement NSG using Terraform.

This is important for your Azure DevOps and Infrastructure as Code preparation.

### **Terraform resources**

| Resource                                               | Purpose                             |
| ------------------------------------------------------ | ----------------------------------- |
| `azurerm_network_security_group`                       | Creates an NSG                      |
| `azurerm_network_security_rule`                        | Creates an individual security rule |
| `azurerm_subnet_network_security_group_association`    | Associates NSG with a subnet        |
| `azurerm_network_interface_security_group_association` | Associates NSG with a NIC           |
| `azurerm_application_security_group`                   | Creates an ASG                      |

### **Step 1: Create an NSG**

```hcl
resource "azurerm_network_security_group" "web_nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

### **Step 2: Create an inbound SSH rule**

```hcl
resource "azurerm_network_security_rule" "allow_ssh" {
  name                        = "Allow-SSH"
  priority                    = 100
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"

  source_port_range           = "*"
  destination_port_range      = "22"

  source_address_prefix       = "203.0.113.10/32"
  destination_address_prefix  = "*"

  resource_group_name         = azurerm_resource_group.rg.name
  network_security_group_name = azurerm_network_security_group.web_nsg.name
}
```

The IP `203.0.113.10` is a documentation-only example address. Replace it with your actual trusted public IP when testing.

### **Step 3: Create an inbound HTTP rule**

```hcl
resource "azurerm_network_security_rule" "allow_http" {
  name                        = "Allow-HTTP"
  priority                    = 200
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"

  source_port_range           = "*"
  destination_port_range      = "80"

  source_address_prefix       = "*"
  destination_address_prefix  = "*"

  resource_group_name         = azurerm_resource_group.rg.name
  network_security_group_name = azurerm_network_security_group.web_nsg.name
}
```

### **Step 4: Associate NSG with a subnet**

```hcl
resource "azurerm_subnet_network_security_group_association" "web_nsg_association" {
  subnet_id                 = azurerm_subnet.web_subnet.id
  network_security_group_id = azurerm_network_security_group.web_nsg.id
}
```

### **Step 5: Create an Application Security Group**

```hcl
resource "azurerm_application_security_group" "web_asg" {
  name                = "asg-web-servers"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

### **Step 6: Create a rule using an ASG**

```hcl
resource "azurerm_network_security_rule" "web_to_app" {
  name                        = "Allow-Web-To-App"
  priority                    = 300
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"

  source_port_range           = "*"
  destination_port_range      = "8080"

  source_application_security_group_ids = [
    azurerm_application_security_group.web_asg.id
  ]

  destination_address_prefix = "*"

  resource_group_name         = azurerm_resource_group.rg.name
  network_security_group_name = azurerm_network_security_group.app_nsg.name
}
```

The rule allows traffic from the Web ASG to the App NSG on TCP port 8080. In a complete configuration, the destination application servers must also be associated with an appropriate destination ASG, and the rule should reference that ASG rather than `"*"` if you want to restrict access specifically to those servers.

Official Terraform resources:

- [Network Security Group](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_group?utm_source=chatgpt.com)
- [Network Security Rule](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_rule?utm_source=chatgpt.com)
- [Application Security Group](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/application_security_group?utm_source=chatgpt.com)

## **16. NSG Flow Logs and Virtual Network Flow Logs**

Flow logs help you understand which network connections are allowed or denied.

They are useful for:

- Investigating network connectivity.
- Identifying unwanted traffic.
- Monitoring traffic patterns.
- Security analysis.
- Network troubleshooting.

**Important current update:** Azure NSG Flow Logs are scheduled for retirement on **30 September 2027**. Azure has already stopped supporting the creation of new NSG Flow Logs. Microsoft recommends migrating to **Virtual Network Flow Logs**.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



| NSG Flow Logs                                    | Virtual Network Flow Logs                |
| ------------------------------------------------ | ---------------------------------------- |
| Associated with NSGs                             | Associated with VNets                    |
| Logs traffic at NSG level                        | Logs network traffic at VNet level       |
| Being retired                                    | Recommended replacement                  |
| Existing logs remain in storage after retirement | Supported logging approach going forward |

Documentation: [NSG Flow Logs retirement and overview](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-overview?utm_source=chatgpt.com) and [Migration to Virtual Network Flow Logs](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-migrate?utm_source=chatgpt.com).

## **17. NSG Best Practices**

For production Azure environments, follow these practices:

1. Follow the principle of least privilege.
2. Avoid allowing SSH (22) and RDP (3389) from the entire internet.
3. Use subnet-level NSGs for common security requirements.
4. Use NIC-level NSGs only when additional VM-specific controls are required.
5. Use ASGs to simplify rules between application tiers.
6. Use Service Tags instead of manually maintaining Azure service IP ranges.
7. Maintain unique priorities and meaningful rule names.
8. Avoid unnecessary `Any` source and destination rules.
9. Review inbound and outbound rules regularly.
10. Use Azure Firewall for centralised network inspection where required.
11. Use IP Flow Verify and Effective Security Rules during troubleshooting.
12. Use Virtual Network Flow Logs for new flow logging implementations.

### **Recommended three-tier application security**

Consider a typical three-tier application:

[Architecture Challenges I Solved During Deployment | by Mohana Krishna Dharani Kumar | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/2E-0LlZ31ZSUadZGHRilmcidXGsn9tj8RItnWQbTkt6xddXmmKVPa9u7IjDeK7cPS78i5mzbiGsoclBvPMEc6BUOrShWWxdSSCWBb0VJk0J260l3ZW6zsJmvrwTgjrc_gG02npk6WTpLaQYzL9v0NCZmSqZxr57eYIdXnOC2nuY?purpose=inline)

[medium.com](https://medium.com/%40tinkukrishna1990/architecture-challenges-i-solved-during-deployment-4c81bd25cd17?utm_source=chatgpt.com)

| Source      | Destination | Port | Action |
| ----------- | ----------- | ---- | ------ |
| Internet    | Web         | 443  | Allow  |
| Web         | Application | 8080 | Allow  |
| Application | Database    | 1433 | Allow  |
| Internet    | Database    | Any  | Deny   |
| Web         | Database    | Any  | Deny   |

This provides network segmentation between application layers.

## **18. Important Azure NSG Interview Questions**

**Q1. What is an NSG?**

An NSG is a network security feature that allows or denies inbound and outbound traffic to Azure subnets and network interfaces.

**Q2. What is the priority range of NSG rules?**

100 to 4096 for custom security rules. Lower numbers have higher priority.

**Q3. What happens when two rules match the same traffic?**

The rule with the higher priority is evaluated first. Once a matching rule is found, processing stops.

**Q4. What are the default NSG rules?**

Inbound:

- AllowVNetInBound – 65000
- AllowAzureLoadBalancerInBound – 65001
- DenyAllInBound – 65500

Outbound:

- AllowVNetOutBound – 65000
- AllowInternetOutBound – 65001
- DenyAllOutBound – 65500

**Q5. Can we delete default NSG rules?**

No. Default rules cannot be deleted or modified. Custom rules can take precedence over them.

**Q6. Can an NSG be associated with both subnet and NIC?**

Yes. Both can apply to the same VM's network traffic.

**Q7. What happens if the subnet NSG allows traffic but the NIC NSG denies it?**

The traffic is denied because both applicable NSGs must permit the connection.

**Q8. What is an ASG?**

Application Security Group allows you to group VM network interfaces logically and reference those groups in NSG rules.

**Q9. What is a Service Tag?**

A Service Tag represents predefined IP address ranges for Azure services or network categories.

**Q10. Is NSG stateful or stateless?**

NSG is stateful. It tracks connections and automatically permits response traffic for allowed connections.

**Q11. What is the difference between NSG and Azure Firewall?**

NSG provides network access control at the subnet or NIC level. Azure Firewall provides centralised, stateful traffic inspection and filtering.

**Q12. Can NSG block internet access?**

Yes. You can create a custom outbound Deny rule for the `Internet` service tag.

**Q13. What is the difference between inbound and outbound NSG rules?**

Inbound controls incoming traffic, while outbound controls outgoing traffic.

**Q14. Can NSG filter traffic based on domain names?**

No. NSG does not provide FQDN-based application filtering. Azure Firewall supports FQDN-based application rules.

**Q15. What is Effective Security Rules?**

It shows the combined security rules applicable to a network interface, including subnet-level and NIC-level NSG rules.

**Q16. What is IP Flow Verify?**

It helps determine whether a particular traffic flow is allowed or denied by NSG rules.

**Q17. What is the difference between ASG and Service Tag?**

ASG groups application network interfaces, whereas Service Tag represents predefined Azure service or network IP ranges.

**Q18. What is the difference between NSG and UDR?**

NSG controls whether network traffic is allowed or denied. UDR controls where network traffic is routed.

**Q19. Can an NSG replace Azure Firewall?**

Not completely. They have different capabilities and are often used together.

**Q20. What is the recommended approach for allowing communication between Web and Application tiers?**

Use an NSG rule with the Web ASG as the source, the Application ASG as the destination, and only the required application port.

## **19. Practical Hands-on Lab**

I recommend practising these tasks in your Azure subscription using Terraform.

## **NSG Terraform practice checklist**

Lab completion

**0/10**

Create a Web NSG

Create an inbound SSH rule restricted to a trusted IP

Create an inbound HTTP rule on port 80

Create an inbound HTTPS rule on port 443

Create an outbound Deny rule for Internet access

Associate the NSG with a Web subnet

Create an Application NSG

Create Web and Application ASGs

Allow Web ASG to access Application ASG on port 8080

Test connectivity and troubleshoot using IP Flow Verify

## **20. Azure NSG – Quick Revision**

**Remember these important points**

- NSG = Network Security Group.
- Controls inbound and outbound traffic.
- Can be associated with Subnet and NIC.
- Custom rule priority = 100–4096.
- Lower priority number = Higher priority.
- Default rules = 65000, 65001, 65500.
- NSG is stateful.
- ASG = Logical grouping of VM network interfaces.
- Service Tag = Predefined IP ranges.
- UDR = Routing control.
- NSG Flow Logs retire on 30 September 2027.

## **21. Recommended next topic**

You have now covered:

1. Azure Cloud Adoption Framework (CAF)
2. Azure Hub-and-Spoke Architecture
3. Azure Firewall
4. Azure Network Security Groups

The next logical topic is **Azure Route Tables and User Defined Routes (UDR) in depth**.

We can cover system routes, custom routes, route priority, next-hop types, forced tunnelling, BGP propagation, routing between Hub and Spoke, troubleshooting, and Terraform implementation.
