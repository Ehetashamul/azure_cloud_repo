# Azure Application Gateway

## Study Roadmap

| Level | Topics |
|---|---|
| Beginner | Problem, Layer 7, frontend/listener, backend pool, HTTP settings, routing rule |
| Intermediate | V2 SKU, autoscaling, health probes, host/path routing, TLS, WAF, DNS |
| Advanced | Zone redundancy, private/public gateways, multi-site routing, custom policies, rewrite, diagnostics, IaC, troubleshooting |

## Table of Contents

1. [What problem does Azure Application Gateway solve?](#what-problem-does-azure-application-gateway-solve)
2. [Major components](#major-components)
3. [SKU and deployment choices](#sku-and-deployment-choices)
4. [Request routing and rule processing](#request-routing-and-rule-processing)
5. [Backend health and probe design](#backend-health-and-probe-design)
6. [TLS, certificates, and DNS](#tls-certificates-and-dns)
7. [WAF and security](#waf-and-security)
8. [Networking and architecture](#networking-and-architecture)
9. [Rewrite, redirect, and session affinity](#rewrite-redirect-and-session-affinity)
10. [Monitoring and troubleshooting](#monitoring-and-troubleshooting)
11. [DevOps and Infrastructure as Code](#devops-and-infrastructure-as-code)
12. [Interview questions](#common-interview-questions-5-10-years)

## What problem does Azure Application Gateway solve?
Imagine your company has multiple web applications running on Azure.
```text
Users
	│
	▼
Public IP
	│
	▼
VM-1 (Website)
VM-2 (API)
VM-3 (Admin Portal)
```
Problems:
	• Every application needs its own Public IP ❌
	• SSL certificates need to be managed separately ❌
	• No protection from common web attacks ❌
	• Difficult to route users to different applications ❌
Azure Application Gateway solves all these problems.

### Simple Definition
	Azure Application Gateway is a Layer-7 (Application Layer) Load Balancer that intelligently routes HTTP/HTTPS traffic based on URL, Hostname, Headers, or Cookies while providing SSL termination and Web Application Firewall (WAF) protection.
Unlike Azure Load Balancer (Layer 4), Application Gateway understands HTTP requests.

### Real World Example
Suppose your company owns:
www.company.com
api.company.com
admin.company.com
Without Application Gateway
Internet
│
   ├────────► Website VM
   │
   ├────────► API VM
   │
   └────────► Admin VM
Three Public IPs
Three SSL Certificates
Three Entry Points

```text
With Application Gateway
				Internet
					│
			 Public IP
					│
					▼
		Azure Application Gateway
		+-----------------------+
		| SSL Termination       |
		| URL Routing           |
		| WAF                   |
		| Health Probes         |
		+-----------------------+
			│       │        │
			▼       ▼        ▼
		Website    API     Admin
```
Single Public IP
Single Entry Point
Centralized SSL
Centralized Security

### OSI Layer
Azure Application Gateway works at
Layer 7
(Application Layer)
It understands
	• URL
	• HTTP Headers
	• Cookies
	• Hostnames
	• Query Strings
This makes intelligent routing possible.

```text
How Request Flows
User
│

▼
DNS
│

▼
Public IP
│

▼
Azure Application Gateway
│

├── SSL Decryption

├── WAF Inspection

├── URL Matching

├── Health Check

└── Route Request

│

▼
Backend Pool
│

▼
Web Server
```

## Major components
1. Frontend IP
The public or private IP where users connect.
Example
20.50.100.10
or
app.company.com

2. Listener
Listener waits for incoming requests.
It listens on
	• HTTP (80)
	• HTTPS (443)
Example
HTTPS Listener
Host:
company.com
Port:
443

3. Backend Pool
Collection of backend servers.
Example
VM1
VM2
VM3
AKS
App Service

4. Backend Settings
Defines
	• Port
	• Protocol
	• Timeout
	• Cookie Affinity
Example
Protocol
HTTPS
Port
443
Timeout
30 sec

5. Health Probe
Application Gateway continuously checks
"Is backend healthy?"
Gateway
│

├── /health

├── /status

└── /

If unhealthy
↓
Traffic is not sent.

6. Routing Rule
Maps incoming requests to backend pools.
Example
/api/*
↓
API Server
/admin/*
↓
Admin Server
/
↓
Website

```text
URL Path Routing Example
User requests
company.com/images/logo.png
↓
Images Server

User requests
company.com/api/users
↓
API Server

User requests
company.com/admin
↓
Admin Server
```

Configuration
/api/*
→ API Pool

/images/*
→ Image Pool

/admin/*
→ Admin Pool

/*
→ Website Pool


Host-Based Routing
One Gateway
Many Domains
shop.company.com
↓

Shopping Server
--------------------
hr.company.com
↓

HR Server
--------------------
crm.company.com
↓

CRM Server
Only one Application Gateway is required.

SSL Termination
Normally
User
↓

Encrypted
↓

Backend Server decrypts
Every server handles SSL.

With Application Gateway
User
↓

Encrypted
↓

Application Gateway decrypts
↓

Plain HTTP or HTTPS
↓

Backend
Benefits
	• Better performance
	• Easier certificate management
	• Lower CPU usage on backend servers

End-to-End SSL
Sometimes security policies require encryption all the way to the backend.
User
↓

HTTPS
↓

Application Gateway
↓

HTTPS
↓

Backend
This is called End-to-End SSL.

Cookie-Based Session Affinity
Some applications require the same user to always hit the same server.
Without Affinity
User
↓

VM1
↓

VM2
↓

VM3
Session may break.

With Cookie Affinity
User
↓

VM2
↓

VM2
↓

VM2
Application Gateway inserts a cookie to keep requests on the same backend.

Web Application Firewall (WAF)
Application Gateway can include WAF.
It blocks attacks like
	• SQL Injection
	• Cross-Site Scripting (XSS)
	• Remote File Inclusion
	• Command Injection
	• Malicious Bots
Example
User
↓

Malicious Request
↓

Application Gateway WAF
↓

Blocked
×
Never reaches backend

Autoscaling
Traffic
Morning
500 Users
↓

2 Instances
--------------------
Evening
20,000 Users
↓

8 Instances
--------------------
Night
100 Users
↓

2 Instances
Application Gateway automatically scales based on demand.

Backend Types Supported
Application Gateway can route traffic to:
	• Azure Virtual Machines
	• Virtual Machine Scale Sets (VMSS)
	• Azure App Service
	• Azure Kubernetes Service (AKS) via Ingress Controller
	• Private IPs
	• On-premises servers (connected through VPN/ExpressRoute)

## SKU and Deployment Choices

| SKU | Scales | Zone redundant | Key note |
|---|---:|---:|---|
| Standard_v2 | Autoscaling and fixed scale | Yes | Recommended for new deployments |
| WAF_v2 | Autoscaling and fixed scale | Yes | Standard_v2 features plus Web Application Firewall |
| Standard | Fixed scale | No | Legacy generation |
| WAF | Fixed scale | No | Legacy generation |

Use **WAF_v2** when internet-facing HTTP/HTTPS applications need application-layer protection. Use **Standard_v2** for internal or application scenarios where WAF is not required.

Important points:

- Standard_v2 and WAF_v2 support autoscaling and availability zones.
- Public IP, private IP, or both frontend configurations can be used.
- Change from Standard to Standard_v2 or WAF to WAF_v2 requires migration planning; SKUs cannot simply be changed.
- Capacity Units (CU) represent compute, throughput, and connection usage. Autoscaling should use minimum and maximum instance counts that match the traffic and availability requirements.
- A subnet dedicated to Application Gateway is preferred. Do not place VM or other workloads in the gateway subnet.

## Request Routing and Rule Processing

### Listener types

| Listener | Typical use |
|---|---|
| Basic | One host and one backend route |
| Multi-site | Multiple host names on the same gateway and public IP |
| HTTPS | TLS termination using a certificate |
| HTTP | Redirect to HTTPS or intentionally serve HTTP |
| Private listener | Requests received through the private frontend IP |

### Routing rule types

| Rule | Routing basis |
|---|---|
| Basic routing rule | Listener to backend pool and HTTP settings |
| Path-based routing rule | URL path such as `/api/*` or `/images/*` |

For complex routing, use a **routing rule** that associates:

```text
Listener + URL path / host -> Backend HTTP settings -> Backend pool
```

Rules are evaluated based on:

1. Listener match
2. Host name
3. Path
4. Rule priority, where configured

Example:

```text
api.company.com/*       -> API pool
shop.company.com/*      -> Shop pool
shop.company.com/images/* -> Image pool
```

For overlapping path rules, make the matching rules and priorities explicit. Avoid catch-all configuration that hides an incorrect routing result.

## Backend Health and Probe Design

A custom health probe is recommended for production because it can verify an application-specific health endpoint rather than only a default route.

Example custom probe:

```text
Protocol: HTTPS
Host: app.internal.company.com
Path: /healthz
Expected status: 200-399
Interval: 30 seconds
Timeout: 30 seconds
Unhealthy threshold: 3
```

Probe behavior:

- `200-399` is generally the healthy status range.
- Use HTTPS probe settings when the backend expects HTTPS.
- Host name and Server Name Indication (SNI) must match a certificate accepted by the backend.
- For App Service, configure the probe host and backend setting host correctly.
- If a backend is in a private network, verify NSGs, route tables, DNS, and backend port reachability.

If a probe reports `Unhealthy`, check gateway metrics and diagnostics rather than assuming the backend application is at fault.

## TLS, Certificates, and DNS

### SSL/TLS termination

Add the public TLS certificate to the HTTPS listener. The certificate normally contains the DNS name such as `app.company.com`.

Production certificate practices:

- Prefer certificates stored in Azure Key Vault.
- Use an HTTPS listener for external-facing applications.
- Redirect HTTP port 80 to HTTPS port 443.
- Use a current TLS policy and remove obsolete protocols/ciphers.
- Renew certificates before expiration and test certificate rotation.

### End-to-end TLS

End-to-end encryption is configured with HTTPS on both:

```text
Client <-> HTTPS <-> Application Gateway <-> HTTPS <-> Backend
```

The backend certificate must be trusted or added to the trusted root certificate configuration. The backend host name must match the certificate and probe settings.

### DNS

Create a DNS record after obtaining the frontend public IP:

```text
app.company.com  CNAME  <application-gateway-public-ip-fqdn>
```

For a static public frontend IP, an A record can point directly to that IP. A private Application Gateway endpoint is published through a private DNS zone or internal DNS server.

## WAF and Security

WAF is available only on WAF/WAF_v2 SKUs.

### Modes

| Mode | Behavior |
|---|---|
| Detection | Logs matches but does not block |
| Prevention | Blocks matches according to WAF rules |

Use Detection for initial validation, then Prevention after tuning false positives.

### Core protections

- OWASP Core Rule Set
- SQL injection and cross-site scripting protection
- Bot and malformed request protection
- IP-based allow/block lists
- Custom rules
- Path/host/header/query-string exclusions where justified

Do not disable a rule globally until the application team confirms it is safe. Prefer exclusions for narrowly identified false positives.

## Networking and Architecture

### Subnet requirements

- Application Gateway uses its own dedicated subnet.
- The subnet must be large enough for the gateway instances and future scaling.
- For Standard_v2/WAF_v2, plan additional addresses for autoscaling and zone deployment.
- Use Network Security Groups carefully; do not block required Azure management traffic.

Common flow:

```text
Internet
   |
Public IP
   |
Application Gateway subnet
   |
NSG-controlled private backend subnet
   |
VM / VMSS / App Service private endpoint / AKS
```

### Internal-only gateway

A private frontend IP is used for internal applications. Connect clients through:

- The same virtual network
- VNet peering
- VPN Gateway
- ExpressRoute
- Azure Private DNS

### Identity and network dependencies

- Application Gateway does not replace Network Security Groups or Azure Firewall.
- Use NSGs for subnet and NIC traffic controls.
- Use Azure Firewall or a third-party NVA for outbound inspection if required.
- Route tables should not unintentionally redirect health traffic or gateway management traffic.
- Private backends require DNS and network routing to be verified.

## Rewrite, Redirect, and Session Affinity

### Redirect

Use redirects for:

- HTTP to HTTPS
- One host name to another
- One path to another

Redirect rules should be tested because loops can occur when source and destination conditions overlap.

### Rewrite

Rewrite rules can modify:

- HTTP request headers
- HTTP response headers
- URL path or query string

Common examples include adding security headers such as `X-Content-Type-Options`, forwarding `X-Forwarded-*` information, or removing sensitive server headers.

### Cookie affinity

Cookie affinity sends a client back to the same healthy backend. It is useful for legacy applications that store session state locally.

For cloud-native applications, prefer stateless services or centralized session storage such as Redis. Cookie affinity is not a substitute for application session design.

## Monitoring and Troubleshooting

Enable:

- Azure Monitor metrics
- Application Gateway access logs
- WAF logs
- Activity logs
- Diagnostic settings to Log Analytics or Azure Storage

Useful metrics include:

| Metric | Meaning |
|---|---|
| Unhealthy Host Count | Backend members failing probes |
| Throughput | Data processed by the gateway |
| Total Requests | Request volume |
| Failed Requests | Requests not successfully completed |
| Capacity Units | Capacity currently consumed |
| 4xx/5xx responses | Client or server response failures |

Troubleshooting sequence:

1. Verify DNS resolves to the expected frontend IP.
2. Confirm listener protocol, port, host name, and certificate.
3. Verify routing rule and path/host match.
4. Check custom probe response and backend application health.
5. Check NSG, UDR, firewall, DNS, and backend listening port.
6. Review HTTP settings, SNI, trusted root certificate, and backend host name.
7. Use WAF logs to identify blocked requests.

## DevOps and Infrastructure as Code

Application Gateway can be managed with:

- Azure CLI
- Azure PowerShell
- ARM/Bicep
- Terraform
- Azure DevOps or GitHub Actions pipelines

Recommended pipeline sequence:

```text
Plan
  |
  v
Deploy network and public/private IP
  |
  v
Deploy Application Gateway
  |
  v
Configure listener and certificate
  |
  v
Configure probe and backend settings
  |
  v
Configure routing and WAF policy
  |
  v
Run smoke test
  |
  v
Update DNS
```

Infrastructure practices:

- Store TLS certificates or Key Vault references, never in source code.
- Parameterize host names, environment names, backend pool IDs, and WAF policy mode.
- Deploy health probes and route rules with the application where ownership permits.
- Validate Bicep/Terraform changes before production.
- Create alerts for unhealthy hosts, capacity exhaustion, and WAF blocked requests.

For Kubernetes, options include:

- **Application Gateway Ingress Controller (AGIC)** for integrating Kubernetes Ingress resources with Application Gateway.
- **Application Gateway for Containers** for a Kubernetes Gateway API-based, cloud-native ingress experience.

Choose based on AKS version, existing gateway architecture, required features, and the organization's current support model.

## Hands-on Lab Design

Build one learning environment with both public and private endpoints:

1. Create a resource group and VNet with separate gateway, application, and management subnets.
2. Deploy two Linux VMs or VMSS instances running a simple web application.
3. Create a public Standard_v2 or WAF_v2 Application Gateway.
4. Add two backend pools:
   - `/` to the website pool
   - `/api/*` to the API pool
5. Add a custom health probe for `/healthz`.
6. Configure HTTP to HTTPS redirection.
7. Add a test hostname and TLS certificate.
8. Enable WAF in Detection mode; test SQL injection and XSS requests in a controlled environment.
9. Switch WAF to Prevention after reviewing logs and tuning false positives.
10. Add Azure Monitor alerts for unhealthy hosts and WAF blocks.
11. Test VM failure by stopping one instance and confirming traffic remains available.
12. Optional: add a private frontend and test access from a peered VNet or VPN client.

Expected verification:

- The public IP serves both host/path routes.
- HTTP redirects to HTTPS.
- One unhealthy backend receives no traffic.
- WAF blocks a known test request in Prevention mode.
- Access and WAF logs show the request and backend health.

## Azure Application Gateway vs Azure Load Balancer

Feature	Azure Application Gateway	Azure Load Balancer
OSI Layer	Layer 7	Layer 4
Protocol	HTTP/HTTPS	TCP/UDP
URL Routing	✅	❌
Host-Based Routing	✅	❌
SSL Termination	✅	❌
WAF	✅	❌
Cookie Affinity	✅	❌
Health Probe	✅	✅
TCP Load Balancing	❌	✅

## Azure Application Gateway vs Azure Front Door

Application Gateway	Front Door
Regional Service	Global Service
Works inside one Azure region	Global load balancing across regions
Layer 7	Layer 7
Internal or External	Public Internet only
Ideal for regional applications	Ideal for global applications

## DevOps Interview Scenario

Scenario: Your company hosts:
	• company.com
	• company.com/api
	• company.com/admin
You want:
	• One Public IP
	• SSL termination
	• WAF protection
	• URL-based routing
	• Automatic health checks
Solution:
	• Deploy one Azure Application Gateway.
	• Configure an HTTPS listener with a single SSL certificate.
	• Create backend pools for Website, API, and Admin.
	• Add URL path-based routing rules (/, /api/*, /admin/*).
	• Enable WAF in Prevention mode.
	• Configure health probes for each backend.
	• Enable autoscaling if traffic varies significantly.

## Common Interview Questions (5–10 Years)
1. Why use Azure Application Gateway instead of Azure Load Balancer?
Answer: Application Gateway operates at Layer 7 and supports URL-based routing, host-based routing, SSL termination, cookie affinity, and WAF. Azure Load Balancer works at Layer 4 and distributes TCP/UDP traffic without inspecting HTTP requests.
2. What is SSL termination?
Answer: The Application Gateway decrypts HTTPS traffic, processes it, and forwards it to the backend using HTTP or HTTPS, reducing certificate management overhead on backend servers.
3. What is a Backend Pool?
Answer: A logical group of backend targets (VMs, VMSS, App Services, AKS, or IP addresses) that receive traffic from the gateway.
4. What happens if a backend becomes unhealthy?
Answer: Health probes detect the failure, and the gateway stops routing traffic to that backend until it becomes healthy again.
5. What is the difference between WAF Detection and Prevention mode?
Answer: Detection mode logs malicious requests without blocking them, while Prevention mode actively blocks requests that match WAF rules.
6. Can Azure Application Gateway route traffic to AKS?
Answer: Yes. It integrates with AKS using the Application Gateway Ingress Controller (AGIC) or the newer Application Gateway for Containers, enabling Layer-7 routing to Kubernetes services.
7. What is the difference between Application Gateway and Application Gateway for Containers?
Answer: Application Gateway is a regional application delivery service commonly managed with Azure resources and Ingress integrations. Application Gateway for Containers is the newer Kubernetes Gateway API-based data plane and is managed as an Azure Kubernetes Network resource.
8. How do you design a highly available gateway?
Answer: Use a zone-redundant v2 SKU, deploy the gateway in a correctly sized dedicated subnet, configure autoscaling limits, use multiple healthy backends, and use custom probes.
9. What happens when no backend is healthy?
Answer: The gateway cannot successfully route the request and normally returns an HTTP 5xx response to the client. Verify probes, backend ports, DNS, NSG rules, route tables, and application health.
10. Why might a gateway return a healthy probe for the probe endpoint but the application still fail?
Answer: `/healthz` may not validate dependencies such as databases or downstream APIs. The probe should represent actual application readiness and must use the correct host, TLS settings, and status code.

## Quick Revision (30 Seconds)
	• Azure Application Gateway = Layer 7 Load Balancer
	• Routes HTTP/HTTPS traffic intelligently.
	• Supports URL-based and host-based routing.
	• Performs SSL termination or end-to-end SSL.
	• Uses health probes to avoid unhealthy backends.
	• Provides Web Application Firewall (WAF) for application security.
	• Supports cookie-based session affinity.
	• Can route traffic to VMs, VMSS, App Services, AKS, and on-premises backends.
	• Best choice when you need smart web traffic routing and application-level security.
