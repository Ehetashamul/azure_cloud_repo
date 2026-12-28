# Azure Load Balancer

## Table of Contents

1. [What is Azure Load Balancer?](#what-is-azure-load-balancer)
2. [How Azure Load Balancer Works](#how-azure-load-balancer-works-internally)
3. [Components](#components-explained)
4. [Types and SKUs](#types-of-azure-load-balancer)
5. [Outbound connectivity](#outbound-connectivity-and-snat)
6. [Session affinity and distribution](#load-distribution-algorithm)
7. [Azure DevOps and production deployment](#real-time-azure-devops-scenario)
8. [Troubleshooting](#troubleshooting-production-traffic)
9. [Interview questions](#common-azure-devops-interview-questions)

## What is Azure Load Balancer?

Definition
Azure Load Balancer is a Layer 4 (Transport Layer) load balancing service that distributes TCP and UDP traffic across multiple backend resources to provide:
	• High Availability
	• Fault Tolerance
	• Scalability
	• Low Latency
It makes sure that no single server receives all client requests.
	Interview Answer (30 seconds):
	"Azure Load Balancer is a Layer 4 load balancing service that distributes incoming TCP and UDP traffic across healthy backend resources such as Virtual Machines, Virtual Machine Scale Sets, or IP addresses. It improves availability by routing traffic only to healthy instances using health probes."

Why Do We Need Azure Load Balancer?
```text
Without Load Balancer
				 Internet
					 │
					 ▼
				 Web Server
					 │
					 ▼
			  Single Point of Failure
```
Problems
	• Server overload
	• Downtime
	• Poor scalability
	• No redundancy

```text
With Load Balancer
										Internet
												│
												▼
							Azure Load Balancer
								│      │      │
								▼      ▼      ▼
							VM1     VM2     VM3
```
Benefits
	• Traffic distribution
	• Automatic failover
	• Horizontal scaling
	• High availability

### OSI Layer
One of the most commonly asked interview questions.
Service	OSI Layer	Protocol
Azure Load Balancer	Layer 4	TCP / UDP
Azure Application Gateway	Layer 7	HTTP / HTTPS
Azure Front Door	Layer 7	Global HTTP / HTTPS

```text
## How Azure Load Balancer Works Internally
		Client Request
			│
			▼
		Public IP Address
			│
			▼
	   Frontend IP Configuration
			│
			▼
	     Load Balancing Rule
			│
			▼
	   Backend Address Pool
			│
			▼
	 Health Probe Validation
			│
	 ┌────────────┴────────────┐
	 ▼                         ▼
     Healthy VM               Unhealthy VM
	 │                           │
	 ▼                           ▼
 Receives Traffic             No Traffic
```

## Components Explained

### 1. Frontend IP Configuration
The entry point of the Load Balancer.
It accepts client traffic.
Types
	• Public Frontend IP
	• Private Frontend IP
Example
```text
Internet
↓

20.45.xx.xx
↓

Frontend IP
```

### 2. Backend Address Pool
Contains backend resources.
Supported resources
	• Virtual Machines
	• Virtual Machine Scale Sets
	• IP addresses
	• Availability Sets
Example
```text
Backend Pool
VM1
VM2
VM3
```

### 3. Health Probe
The Health Probe continuously checks whether backend instances are healthy.
Example
```text
LB
│

├── VM1 ✓
├── VM2 ✓
└── VM3 ✗
If VM3 fails,
Traffic
VM1 ✓
VM2 ✓
VM3 ✗
↓

No traffic to VM3
```
Health Probe Protocols
	• TCP
	• HTTP
	• HTTPS
Interview Tip
	Health Probe never restarts a VM. It only decides whether that VM should receive traffic.

### 4. Load Balancing Rule
Defines
Frontend IP
↓
Frontend Port
↓
Backend Pool
↓
Backend Port
Example
Public IP
80
↓

Backend Pool
↓

VM Port 80

### 5. Inbound NAT Rule
Unlike Load Balancing Rules,
Inbound NAT Rule forwards traffic to one specific VM.
Example
52.xx.xx.xx
33891
↓

VM1
3389
52.xx.xx.xx
33892
↓

VM2
3389
Used for
	• SSH
	• RDP
	• Administrative access

```text
### Request Flow (Step by Step)
User opens website
↓

DNS resolves Public IP
↓

Azure Load Balancer
↓

Health Probe checks backend
↓

Healthy VM selected
↓

Traffic forwarded
↓

VM responds
↓

Response reaches user
```

## Load Distribution Algorithm
Azure Load Balancer does not use Round Robin.
It uses a hashing algorithm.
Default
5-Tuple Hash
Uses
	• Source IP
	• Source Port
	• Destination IP
	• Destination Port
	• Protocol
Benefits
	• Even distribution
	• Connection persistence
	• Better performance
Other options
	• 2-Tuple Hash
	• 3-Tuple Hash

## Types of Azure Load Balancer

### Public Load Balancer
Internet
↓

Public LB
↓

Web Servers
Use Cases
	• Websites
	• APIs
	• Internet-facing applications

### Internal Load Balancer
Application Tier
↓

Internal LB
↓

Database Servers
Use Cases
	• Database tier
	• Internal applications
	• Microservices
	• Private APIs

## Azure Load Balancer SKU
Interviewers frequently ask this.

| Basic SKU | Standard SKU |
|---|---|
| Legacy SKU | Recommended for production |
| Restricted feature set | Zone-redundant and zone-aligned options |
| Retired and no longer available for new deployments | Production feature set |
| Public frontend is not secure by default | Secure-by-default; NSG rules control inbound traffic |
| Limited availability zone support | Supports Availability Zones and zone-resilient designs |

> **Important:** Basic Load Balancer is retired. Do not design new infrastructure on it. Inventory and migrate existing Basic resources to Standard Load Balancer.

## Session Persistence
Also called
Source IP Affinity
Options
	• None
	• Client IP (2-Tuple)
	• Client IP + Protocol (3-Tuple)
Useful when
	• Shopping carts
	• Banking sessions
	• Stateful applications

### Health Probe Failure Scenario
          LB
/ | \
VM1 VM2 VM3
✓  ✗  ✓
Traffic
VM1 ← Requests

VM2 ← Blocked

VM3 ← Requests

When VM2 recovers
Health Probe ✓
↓

Traffic resumes automatically

## Outbound Connectivity and SNAT

An inbound load-balancing rule does not automatically provide all outbound Internet connectivity for Standard Load Balancer.

For outbound traffic from backend instances, use one of:

- Azure NAT Gateway, recommended for production egress
- A Standard Load Balancer outbound rule
- A public IP or public IP prefix assigned as outbound frontend

NAT Gateway provides an explicit outbound architecture, scales SNAT ports, and avoids complexity when many backend instances use the Internet.

Production considerations:

- Default outbound access behavior differs across Azure networking configurations.
- SNAT exhaustion can cause intermittent connection failures.
- Use Azure Firewall or a network virtual appliance when outbound traffic must be inspected.
- NSGs filter traffic in addition to load-balancer rules.

## Advanced Load Balancer Features

| Feature | Use case |
|---|---|
| HA ports | Load-balance all ports and protocols for a private frontend |
| Floating IP (Direct Server Return) | Preserve the destination IP at the backend, commonly used with SQL Server Always On and some NVAs |
| Inbound NAT rules | Direct traffic to one specific backend instance |
| Inbound NAT pools | Direct RDP/SSH traffic to VMSS instances using port ranges |
| Outbound rules | Control backend Internet egress and SNAT configuration |
| Cross-zone load balancing | Distribute traffic between healthy instances across availability zones |
| TCP reset | Send a reset when an idle TCP connection or probe failure closes the flow |

HA ports and floating IP are not required for every application. Enable them only when the backend protocol or destination-IP behavior requires it.

## Real-Time Azure DevOps Scenario
Suppose your application is deployed using an Azure DevOps pipeline.
Azure DevOps Pipeline
↓

Terraform
↓

Virtual Machine Scale Set
↓

Azure Load Balancer
↓

Users
Deployment Flow
	1. Azure DevOps pipeline deploys a new application version.
	2. New VM instances are added to the backend pool.
	3. Health probes verify the new instances.
	4. Only healthy instances begin receiving traffic.
	5. Existing user traffic continues without interruption.
When combined with VMSS health probes and an orchestrated rolling upgrade, this can reduce downtime. It does not guarantee zero downtime: application startup, probe configuration, upgrade policy, capacity, and session handling must also be designed correctly.

## Azure Load Balancer vs Application Gateway
Azure Load Balancer	Application Gateway
Layer 4	Layer 7
TCP/UDP	HTTP/HTTPS
No SSL termination	SSL termination supported
No URL routing	URL/path-based routing
No Web Application Firewall	WAF available
Best for network traffic	Best for web applications

## Azure Load Balancer vs Azure Front Door
Azure Load Balancer	Azure Front Door
Regional	Global
Layer 4	Layer 7
TCP/UDP	HTTP/HTTPS
Single-region traffic	Multi-region traffic
Internal or public	Public edge service for global web applications

## Limitations
	• Layer 4 only (no HTTP header inspection)
	• No SSL/TLS termination
	• No URL/path-based routing
	• No cookie-based session affinity
	• Cannot act as a Web Application Firewall
	• Regional service (not global)

## Troubleshooting Production Traffic

Investigate from the frontend inward:

1. Confirm the public or private frontend IP and the frontend port.
2. Verify DNS for a public frontend or routing/DNS for a private frontend.
3. Confirm the load-balancing rule, backend protocol, and backend port.
4. Review the backend pool and ensure the NIC/IP configuration is a member.
5. Verify each health probe protocol, port, host, path, interval, timeout, and unhealthy threshold.
6. Check NSGs on NICs and subnets for conflicting allow/deny rules.
7. Confirm route tables, UDRs, Azure Firewall, or NAT Gateway behavior.
8. Check the VM or application listener with:

```bash
sudo ss -ltnp
curl -v http://127.0.0.1:<port>/<health-path>
```

| Symptom | Likely checks |
|---|---|
| Frontend timeout | DNS, public IP, frontend configuration, route/NSG, backend port |
| Frontend connection reset | Probe failure, application listener, load-balancing rule mismatch |
| Only one backend receives traffic | Session affinity/hash behavior or probe incorrectly marking other instances |
| Intermittent outbound failures | SNAT port exhaustion or missing explicit outbound connectivity |
| SSH/RDP works through Bastion but not public NAT | Inbound NAT rule and backend listening port |

Use Azure Load Balancer health probe status, Network Watcher connection troubleshooting, NSG flow logs where enabled, and Azure Monitor metrics for diagnosis.

## Common Azure DevOps Interview Questions
Q1. Why is Azure Load Balancer a Layer 4 service?
Answer: Because it makes routing decisions using TCP/UDP information (IP addresses, ports, and protocol) rather than HTTP content, URLs, or headers.

Q2. Does Azure Load Balancer terminate SSL?
Answer: No. SSL/TLS termination is handled by Azure Application Gateway, Azure Front Door, or the application itself.

Q3. What happens when a backend VM fails?
Answer: Health probes detect the failure, mark the VM as unhealthy, and stop sending new traffic to it. Once the VM passes the health checks again, it automatically re-enters the backend pool.

Q4. Can Azure Load Balancer distribute HTTP traffic?
Answer: It forwards HTTP traffic as TCP packets but cannot inspect HTTP headers or perform Layer 7 routing. For URL-based routing or SSL termination, use Azure Application Gateway.

Q5. Which Azure service should you use for a public website requiring SSL offloading and Web Application Firewall?
Answer: Azure Application Gateway (or Azure Front Door for global scenarios).

Q6. Can Azure Load Balancer work with Virtual Machine Scale Sets?
Answer: Yes. It's commonly used with VM Scale Sets to automatically distribute traffic across dynamically scaling VM instances.

Q7. Does Azure Load Balancer support cross-zone load balancing?
Answer: Yes. A zone-redundant Standard Load Balancer frontend and healthy backend instances across zones can improve resiliency. Availability of a zone-redundant frontend depends on the Azure region and correct resource configuration.

### Beginner

**Q8. What is the difference between a public and internal load balancer?**

**Answer:** A public load balancer has an Internet-facing frontend IP and distributes public traffic. An internal load balancer exposes a private frontend IP and distributes traffic from a VNet or connected network.

**Q9. What does a health probe measure?**

**Answer:** It measures whether Azure should consider a backend healthy enough to receive new traffic. It does not restart or repair the VM.

### Intermediate

**Q10. How do you configure session persistence?**

**Answer:** Use the load-balancing rule's distribution mode. `None` uses the configured 5-tuple hash behavior, `Client IP` uses a 2-tuple hash, and `Client IP and protocol` uses a 3-tuple hash. Session persistence does not replicate application state.

**Q11. What is the difference between an inbound NAT rule and a load-balancing rule?**

**Answer:** A load-balancing rule distributes traffic among all healthy backend members. An inbound NAT rule sends traffic to one specific backend instance and is typically used for direct SSH/RDP access.

### Advanced

**Q12. How do you diagnose unexplained outbound failures from backends?**

**Answer:** Check explicit SNAT configuration and SNAT port allocation, NAT Gateway usage, outbound rules, public IP prefixes, NSGs, route tables, Azure Firewall, and the application’s destination/timeouts. A probe and inbound rule can be healthy even if outbound connections fail.

**Q13. How would you design a highly available internal multi-tier application?**

**Answer:** Place frontends and backends in separate subnets, use a zone-redundant Standard Internal Load Balancer, distribute VMSS instances across zones, configure application health probes, restrict traffic with NSGs, use NAT Gateway or Azure Firewall for controlled egress, and add monitoring and deployment safeguards.

## Quick Revision
Azure Load Balancer
↓

Layer 4
↓

TCP / UDP
↓

Frontend IP
↓

Load Balancing Rule
↓

Backend Pool
↓

Health Probe
↓

Healthy VM
↓

Response
## Interview Memory Trick
F → B → H → R → N
	• F = Frontend IP (Entry point)
	• B = Backend Pool (Servers)
	• H = Health Probe (Health checks)
	• R = Load Balancing Rule (Traffic mapping)
	• N = NAT Rule (Direct access to a specific VM)
