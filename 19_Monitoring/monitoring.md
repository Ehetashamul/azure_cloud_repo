# **Azure Monitor – Complete Notes from Basic to Advanced**

Azure Monitor is the central monitoring and observability platform in Microsoft Azure. It helps DevOps and Cloud Engineers **collect, analyse, visualise, alert on, and respond to telemetry** from Azure resources, applications, infrastructure, and networks.

The key idea is:

> Azure Monitor tells you what is happening in your environment, helps you understand why it is happening, and alerts you when action is required.

## **1. What is Azure Monitor?**

Imagine you have a production application running on:

- Azure Virtual Machines
- Azure App Service
- Azure Functions
- Azure Kubernetes Service (AKS)
- Azure SQL Database
- Application Gateway and Load Balancer

You need answers to questions such as:

- Is the application available?
- Is CPU or memory usage too high?
- Are API requests failing?
- Why is the application responding slowly?
- Is a VM running out of disk space?
- Did a deployment introduce errors?
- Can we receive an alert when a service becomes unhealthy?

Azure Monitor provides the platform to collect and analyse the telemetry needed to answer these questions.

## **2. Azure Monitor architecture**

[Azure Monitor overview - Azure Monitor | Microsoft Learn](https://images.openai.com/static-rsc-4/qItw72MKbPyMXdgBMrz2QBqA8DCAZWshjKaFoB9Qe-ppX4Rkl6ShDnIyI-BTGSRUzFZ3sVZusygEr1ujYOzmHiMse9CcIUqCGAzVeKgo5jho76EWb-qR8OtM1EULzZIjhy0JuA2Vlr4pJHz4EDPN2EPAVkDLjtsRBuApgSeruTA?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/azure-monitor/overview?utm_source=chatgpt.com)

The high-level flow is:

```plaintext
Azure Resources / Applications
          |
          v
     Azure Monitor
          |
   +------+------+------+
   |      |      |      |
 Metrics Logs  Traces Alerts
   |      |      |      |
   +------+------+------+
          |
          v
 Analysis and Visualisation
          |
   +------+------+------+
   |      |      |      |
 Workbooks Dashboards Alerts
          |
          v
 Action Groups / Automation
```

**Important:** Azure Monitor is the overall monitoring platform. Log Analytics, Application Insights, Metrics Explorer, Alerts, and Workbooks are capabilities or experiences within that ecosystem.

## **3. The three pillars of observability**

Azure Monitor works with three major types of telemetry: metrics, logs, and traces. Events are also important for understanding changes and operational activity.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



**Metrics – What is happening?**

Numeric measurements collected over time.

Examples: CPU percentage, memory usage, request count, response time, disk IOPS.

**Logs – What happened?**

Records of events and operations.

Examples: application exceptions, VM system events, failed database connections, resource configuration changes.

**Traces – Where did the request go?**

Follow a request across multiple services.

Example: Frontend → API → Payment Service → SQL Database.

**Practical example:**

Your production API becomes slow.

1. Metrics show CPU usage has reached 95%.
2. Logs show repeated database timeout exceptions.
3. Distributed traces show that the database call is taking 8 seconds.

Together, these signals help you identify the root cause rather than just noticing that the application is slow.

## **4. Azure Monitor components – Understand the difference**

| Component                   | Purpose                                             |
| --------------------------- | --------------------------------------------------- |
| Azure Monitor               | Overall monitoring platform                         |
| Azure Monitor Metrics       | Numerical performance data                          |
| Log Analytics Workspace     | Stores and analyses logs                            |
| Application Insights        | Application performance monitoring (APM)            |
| Azure Monitor Agent (AMA)   | Collects guest OS data                              |
| Data Collection Rules (DCR) | Define what data to collect and where to send it    |
| Diagnostic Settings         | Send resource logs and metrics to destinations      |
| Alerts                      | Detect conditions and trigger notifications/actions |
| Action Groups               | Define what happens when an alert fires             |
| Workbooks                   | Build monitoring reports and visualisations         |
| Azure Monitor Dashboards    | Display monitoring information                      |
| Azure Monitor Insights      | Service-specific monitoring experiences             |

**Important distinction:** Log Analytics Workspace and Azure Monitor Workspace are different resources. Log Analytics Workspace is primarily for logs and KQL; Azure Monitor Workspace is used for Prometheus metrics and PromQL.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **5. Azure Monitor Metrics**

Metrics are numerical measurements collected at regular intervals.

Examples:

- VM Percentage CPU
- Available Memory Bytes (where collected)
- Disk Read Bytes
- App Service HTTP 5xx errors
- Application Gateway Throughput
- SQL Database CPU percentage

[Azure Monitor metric chart example - Azure Monitor | Microsoft Learn](https://images.openai.com/static-rsc-4/0V-i-rFLxqcV8YaXrpvxE8NKHXwQ1H1zzo1EM2CkaUfPfxXsoEH2SWogoB0mHUG9s-XVQtaFlo9upbT5oyOB8ekrC4SrTQsLw8jpgnyN5OxeW9mHAsYVgH-PrdTVj2L_vRoapvbleBm-ruc3HfBy7prlHYC4Ld3hsnwefLeWTps?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/metric-chart-samples?utm_source=chatgpt.com)

### **Important metric concepts**

| Concept          | Meaning                                                  |
| ---------------- | -------------------------------------------------------- |
| Metric namespace | Category containing related metrics                      |
| Metric name      | Measurement being collected                              |
| Dimension        | Additional attribute used to filter or split metric data |
| Time grain       | Interval at which data is represented                    |
| Aggregation      | How values are combined over a time interval             |

### **Aggregation types**

- Average – average value during the interval.
- Minimum – lowest value.
- Maximum – highest value.
- Total – sum of values.
- Count – number of measurements.

**Example:** You want to monitor VM CPU usage.

```plaintext
Resource: Virtual Machine
Metric: Percentage CPU
Aggregation: Average
Time range: Last 1 hour
```

You can use Metrics Explorer to visualise the CPU trend and create a metric alert.

### **Platform metrics vs custom metrics**

- **Platform metrics:** Automatically collected by Azure for supported resources.
- **Custom metrics:** Application or service-defined numerical measurements sent to Azure Monitor.

For example, your application might publish a custom metric called `OrdersProcessed`.

Platform metrics and logs have different storage and analysis characteristics.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **6. Azure Monitor Logs and Log Analytics Workspace**

A Log Analytics Workspace is a central destination for storing and analysing log data using Kusto Query Language (KQL).

[Tutorial - Add ingestion-time transformation to Azure Monitor Logs using Resource Manager templates - Azure Monitor | Microsoft Learn](https://images.openai.com/static-rsc-4/mTEPFlkUfYKM9FQvQ-HH8ozrov10A6pAo-FwQF9fwv06W0cBdoPhQ_a8ucFQAQ1iO3Ve7lX_nc-nm6FPvPnA26z4Lg9HBrfi6btFiJr-kyymlcehX5Vb251447JmesA6KY3TdznjG6FBmadYtJl5KnfeDmztoNc_BYPU9KIAM20?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/th-th/azure/azure-monitor/logs/tutorial-workspace-transformations-api?utm_source=chatgpt.com)

### **How it works**

```plaintext
Azure VM ---------+
App Service ------+
Azure Functions --+----> Log Analytics Workspace
Azure SQL --------+              |
AKS --------------+              v
                           KQL Queries
                                 |
                                 v
                         Analysis / Reports
                                 |
                                 v
                           Log Alerts
```

### **Important tables**

| Table             | Purpose                              |
| ----------------- | ------------------------------------ |
| `AzureActivity`   | Azure resource management activities |
| `Heartbeat`       | Agent connectivity and heartbeat     |
| `Perf`            | Performance data, where collected    |
| `Event`           | Windows event logs, where collected  |
| `Syslog`          | Linux system logs, where collected   |
| `AppRequests`     | Application request telemetry        |
| `AppExceptions`   | Application exception telemetry      |
| `AppDependencies` | Calls to external dependencies       |
| `AppTraces`       | Application trace messages           |

Table availability depends on which data sources and collection rules you configure.

### **KQL – Essential commands**

**1. Check VM heartbeat**

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastHeartbeat = max(TimeGenerated)
    by Computer
```

**2. Find CPU performance records**

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue)
    by Computer, bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

**3. Find application exceptions**

```kusto
AppExceptions
| where TimeGenerated > ago(24h)
| project TimeGenerated, AppRoleName,
          ExceptionType, ProblemId, OuterMessage
| order by TimeGenerated desc
```

**4. Find failed application requests**

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| project TimeGenerated, Name, ResultCode,
          DurationMs, AppRoleName
| order by TimeGenerated desc
```

**5. Find slow API requests**

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| summarize AvgDuration = avg(DurationMs),
            MaxDuration = max(DurationMs)
    by Name
| order by AvgDuration desc
```

**6. Count requests by HTTP status**

```kusto
AppRequests
| where TimeGenerated > ago(24h)
| summarize TotalRequests = count()
    by ResultCode
| order by TotalRequests desc
```

**Remember these KQL operators:**

| Operator            | Purpose                 |
| ------------------- | ----------------------- |
| `where`             | Filter records          |
| `project`           | Select columns          |
| `summarize`         | Aggregate data          |
| `count()`           | Count records           |
| `avg()`             | Calculate average       |
| `max()` / `min()`   | Find maximum/minimum    |
| `sort` / `order by` | Sort results            |
| `top`               | Return top records      |
| `bin()`             | Group time-series data  |
| `ago()`             | Specify a relative time |

## **7. How data reaches Azure Monitor**

This is one of the most important DevOps interview topics.

### **A. Diagnostic Settings**

Diagnostic Settings are configured on supported Azure resources to route resource logs and selected metrics to destinations such as:

- Log Analytics Workspace
- Storage Account
- Event Hubs
- Supported partner destinations

Example: You have an Azure Key Vault and want to monitor secret access events.

```plaintext
Azure Key Vault
      |
      v
Diagnostic Settings
      |
      v
Log Analytics Workspace
      |
      v
KQL Query / Alert
```

**Important:** Azure automatically collects platform metrics for supported resources, but resource logs generally need to be explicitly routed using Diagnostic Settings before you can query them in Log Analytics.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **B. Azure Monitor Agent (AMA)**

AMA collects guest operating system data from Azure VMs, other-cloud VMs, and on-premises machines.

Examples:

- Windows Event Logs
- Linux Syslog
- Performance counters
- Selected guest OS telemetry

```plaintext
Azure VM / Hybrid VM
        |
        v
Azure Monitor Agent
        |
        v
Data Collection Rule
        |
        v
Log Analytics Workspace
```

AMA is the supported agent for guest OS data collection; it replaces the legacy Log Analytics agent for these scenarios.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **C. Data Collection Rules (DCR)**

A DCR defines:

1. Which data sources to collect.
2. How to process or filter the data.
3. Where the collected data should be sent.

Example:

```plaintext
Source:
Windows VM

Data:
Windows System Events
CPU Performance Counters

Destination:
Log Analytics Workspace
```

**Interview difference:**

| Diagnostic Settings                                | DCR                                                           |
| -------------------------------------------------- | ------------------------------------------------------------- |
| Configured on supported Azure resources            | Defines collection configuration for supported data sources   |
| Commonly routes resource logs and platform metrics | Commonly configures guest OS and other agent-based collection |
| No AMA required for ordinary resource-log routing  | Used with AMA for agent-based collection                      |

## **8. Azure Monitor Alerts**

Alerts notify your team when a monitoring condition indicates a potential issue.

For example:

- VM CPU exceeds 80%.
- Application returns too many HTTP 5xx errors.
- VM becomes unavailable.
- A production resource is deleted.
- Azure reports a service outage affecting your subscription.

### **Alert architecture**

[Overview of Azure Monitor alerts - Azure Monitor | Azure Docs](https://images.openai.com/static-rsc-4/XcMYrEwpo-15jgHtnmFiP3RkhhiAy7vRonsn2LYN1VpzaeRNibVwYIaI-sMJMnJ_Bn92RKBLd_ODuJjd3nL4VBYOGCMqrJ0DrTBIRNSD2FOIpcrAf4skU15xiPXmHy0zpKK3jB2YbEMmhojBjLFpO-fKOcVDK2VPwmwgBdmQpVI?purpose=inline)

[docs.azure.cn](https://docs.azure.cn/en-us/azure-monitor/alerts/alerts-overview?utm_source=chatgpt.com)

```plaintext
Monitoring Data
      |
      v
  Alert Rule
      |
      v
 Condition Evaluated
      |
      v
 Condition Met?
      |
      v
   Alert Fired
      |
      v
  Action Group
      |
 +----+------+-------+
 |    |      |       |
Email SMS  Webhook  Azure Function
```

### **Types of Azure Monitor alerts**

| Alert type            | Purpose                                        | Example                          |
| --------------------- | ---------------------------------------------- | -------------------------------- |
| Metric alert          | Monitors numerical metrics                     | VM CPU above 80%                 |
| Log search alert      | Runs a KQL query periodically                  | More than 20 failed API requests |
| Activity log alert    | Monitors Azure control-plane events            | VM deleted                       |
| Resource Health alert | Detects resource health changes                | VM unavailable                   |
| Service Health alert  | Detects Azure service incidents or maintenance | Azure region issue               |
| Prometheus alert      | Evaluates PromQL expressions                   | Kubernetes pod or node metrics   |

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2

### **Metric alert example**

Requirement: Alert when VM CPU usage is above 80% for 5 minutes.

```plaintext
Resource: Production VM
Signal: Percentage CPU
Condition: Greater than 80%
Evaluation frequency: 1 minute
Window: 5 minutes
Severity: 2
Action: Send email to DevOps team
```

The evaluation frequency and window are separate concepts: the rule is checked periodically using data from the configured evaluation window.

### **What is an Action Group?**

An Action Group defines what Azure Monitor should do when an alert fires.

It can perform actions such as:

- Send email notifications.
- Send SMS or push notifications.
- Call a webhook.
- Trigger an Azure Function.
- Run an Automation Runbook.
- Create an ITSM incident.
- Trigger a Logic App.

### **Alert Processing Rules**

Alert Processing Rules help manage alerts after they are generated.

Examples:

- Suppress notifications during planned maintenance.
- Add or suppress action groups for selected alerts.
- Apply rules based on resource, severity, or other filters.
- Schedule notification suppression.

**Interview distinction:**

- Alert Rule = When should an alert fire?
- Action Group = What action should happen?
- Alert Processing Rule = How should the fired alert's notifications/actions be modified?

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

## **9. Application Insights – Application Performance Monitoring (APM)**

Application Insights is an Azure Monitor capability for monitoring application behaviour, performance, availability, and failures.

It is especially useful for applications built with:

- Python / FastAPI
- .NET
- Java
- Node.js
- Other supported OpenTelemetry-integrated frameworks

[Application map in Azure Application Insights - Azure Monitor | Microsoft Learn](https://images.openai.com/static-rsc-4/COZBsCEMZ50rpcAzvnSDRrn4dEdjKgY-zkxVTiARi-wIPLv1DR7XxDYwkRd9zvHt9b6-Z2FUEQvhMpOcXXClorbDtPtjsRyUwoYyM_fi64HH-rTJ5bfvC5IJQGk5UsGslu_7bR7iCDdbjXKvCTT0GyNL6pf98mBhlJuYxV9JaOE?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/th-th/azure/azure-monitor/app/app-map?utm_source=chatgpt.com)

### **What does Application Insights monitor?**

| Feature         | What it tells you                               |
| --------------- | ----------------------------------------------- |
| Requests        | Incoming HTTP requests and their response times |
| Dependencies    | Calls to SQL, HTTP APIs, and other services     |
| Exceptions      | Application errors and stack traces             |
| Traces          | Application-generated diagnostic messages       |
| Availability    | Whether your application endpoint is reachable  |
| Application Map | How services communicate                        |
| Performance     | Slow operations and bottlenecks                 |
| Live Metrics    | Near-real-time application telemetry            |

### **Application Insights architecture**

```plaintext
User
 |
 v
Frontend Application
 |
 v
Backend API
 |
 +------> SQL Database
 |
 +------> External Payment API
 |
 v
OpenTelemetry / Application Insights SDK
 |
 v
Application Insights
 |
 v
Azure Monitor
 |
 +----> Logs
 +----> Metrics
 +----> Distributed Traces
 +----> Alerts
```

### **Application Map**

Application Map helps you understand dependencies between components.

For example:

```plaintext
Frontend
   |
   v
Backend API
   |
   +------> Azure SQL
   |
   +------> Payment API
   |
   +------> Redis Cache
```

If the Payment API is slow, Application Map and distributed traces can help identify that dependency as a performance bottleneck.

### **Availability Tests**

Availability tests check whether your application endpoint is reachable and responding as expected.

Example:

```plaintext
Endpoint: https://myapp.azurewebsites.net/health

Expected result: HTTP 200
Test frequency: Configured interval
Failure: Generate alert
```

Use availability testing to check external endpoint availability, not as a replacement for internal application health monitoring.

### **Python FastAPI integration example**

Install the OpenTelemetry packages appropriate for your application and Azure Monitor exporter:

```bash
pip install fastapi uvicorn
pip install azure-monitor-opentelemetry
```

Basic instrumentation:

```python
from fastapi import FastAPI
from azure.monitor.opentelemetry import configure_azure_monitor

configure_azure_monitor()

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Application is running"}

@app.get("/health")
def health():
    return {"status": "healthy"}
```

Configure the Application Insights connection string securely using an environment variable:

```bash
APPLICATIONINSIGHTS_CONNECTION_STRING="your-connection-string"
```

For production, follow the official OpenTelemetry setup and instrumentation guidance for your framework. [Microsoft Learn – Enable OpenTelemetry for Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?utm_source=chatgpt.com).

## **10. Azure Monitor for Virtual Machines**

Azure Monitor can monitor both the Azure infrastructure hosting a VM and the guest operating system running inside it.

There is an important distinction:

| Host-level monitoring        | Guest OS monitoring                                                   |
| ---------------------------- | --------------------------------------------------------------------- |
| CPU usage of the VM resource | Processes and OS-level performance                                    |
| Network bytes                | Windows Event Logs                                                    |
| Disk IOPS                    | Linux Syslog                                                          |
| VM availability signals      | Memory and filesystem data collected through supported configurations |

### **VM Insights**

VM Insights provides deeper visibility into virtual machines, including performance and dependency information.

Typical monitoring requirements:

- CPU utilisation
- Memory utilisation
- Disk performance
- Network activity
- Process information
- Dependency information

### **Example: Monitor a production VM**

```plaintext
Production VM
     |
     +---- Azure Platform Metrics
     |
     +---- Azure Monitor Agent
                  |
                  v
            Data Collection Rule
                  |
                  v
          Log Analytics Workspace
                  |
                  v
             KQL Analysis
                  |
                  v
              Alert Rule
                  |
                  v
             DevOps Team
```

For agent-based VM monitoring, Microsoft recommends Azure Monitor Agent and DCRs.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **11. Azure Monitor for AKS**

For Kubernetes environments, monitoring should cover both cluster infrastructure and application workloads.

[Azure Monitor dashboards with Grafana in Azure Portal | AKS Engineering Blog](https://images.openai.com/static-rsc-4/tzEx6RIVru9YeHSpI2s6UpZYCMMJmRfsVuZofUxaKcIJqvGur3FiiVUZ1B__T0UtIGC0amIQGtGJ6GevSYlOzdYB8sHMaM0rl6Jcq_3xPumba_BDDMbomYWZs_n9YGpep8hfTN00rNTjptwsU7dayMi-EntNDCRZrFIXNCwS0y8?purpose=inline)

[blog.aks.azure.com](https://blog.aks.azure.com/2025/09/18/azure-monitor-grafana-dashboards-portal?utm_source=chatgpt.com)

Important monitoring areas:

| Area         | What to monitor                                     |
| ------------ | --------------------------------------------------- |
| Nodes        | CPU, memory, node readiness                         |
| Pods         | Restarts, failures, resource usage                  |
| Deployments  | Available replicas, rollout status                  |
| Containers   | CPU, memory, container logs                         |
| Cluster      | API server and control-plane health where supported |
| Applications | Request rate, latency, errors                       |
| Networking   | Network performance and connectivity                |

### **Important AKS monitoring technologies**

- **Container Insights:** Operational visibility into supported AKS cluster and container data.
- **Azure Monitor managed service for Prometheus:** Collects and stores Prometheus metrics.
- **Azure Managed Grafana:** Visualises Prometheus and other monitoring data.
- **Log Analytics:** Analyses logs using KQL.
- **Application Insights:** Monitors application-level telemetry.

### **Example: Kubernetes monitoring flow**

```plaintext
              AKS Cluster
                  |
       +----------+----------+
       |          |          |
      Nodes      Pods     Applications
       |          |          |
       +----------+----------+
                  |
          Monitoring Agents
                  |
       +----------+-----------+
       |                      |
       v                      v
  Prometheus Metrics      Container Logs
       |                      |
       v                      v
 Azure Monitor           Log Analytics
 Workspace               Workspace
       |                      |
       v                      v
     Grafana                 KQL
       |                      |
       +----------+-----------+
                  |
                Alerts
```

Official reference: [Microsoft Learn – Enable monitoring for Kubernetes](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/kubernetes-monitoring-enable?utm_source=chatgpt.com).

## **12. Activity Log vs Resource Logs vs Application Logs**

This is a common interview question.

| Type             | What it records                           | Example                                      |
| ---------------- | ----------------------------------------- | -------------------------------------------- |
| Activity Log     | Azure control-plane operations            | VM created, NSG updated, resource deleted    |
| Resource Logs    | Operations performed by an Azure resource | Key Vault access, Application Gateway access |
| Application Logs | Events generated by your application      | API exception, login failure, business error |
| Guest OS Logs    | Operating-system events                   | Linux Syslog, Windows Event Logs             |

**Example:**

Suppose someone deletes a production VM.

- Activity Log tells you who performed the delete operation and when.
- Resource logs provide operational details from supported services.
- Guest OS logs provide operating-system activity collected before the VM was deleted.
- Application logs show what happened inside the application.

Activity Log is automatically collected at the Azure subscription level. Resource logs generally need Diagnostic Settings configured for collection in Log Analytics.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



## **13. Azure Monitor vs Application Insights vs Log Analytics**

| Feature             | Azure Monitor                     | Application Insights                    | Log Analytics                  |
| ------------------- | --------------------------------- | --------------------------------------- | ------------------------------ |
| Main purpose        | Overall observability             | Application monitoring                  | Log analysis                   |
| VM monitoring       | Yes                               | Application telemetry on VM-hosted apps | Yes, for collected data        |
| Application errors  | Yes, through integrated services  | Yes                                     | Yes, when ingested             |
| KQL                 | Through Log Analytics             | Uses associated telemetry data          | Yes                            |
| Metrics             | Yes                               | Application metrics                     | Log-based analysis and queries |
| Distributed tracing | Yes, through integrated telemetry | Yes                                     | Can query trace data           |
| Alerts              | Yes                               | Integrated with Azure Monitor alerts    | Log alerts                     |

Remember:

**Azure Monitor is the umbrella platform. Application Insights focuses on application performance. Log Analytics provides the workspace and query experience for log data.**

## **14. Workbooks and Dashboards**

### **Azure Monitor Workbooks**

Workbooks help you build interactive monitoring reports using:

- Metrics
- KQL queries
- Charts
- Tables
- Parameters
- Text and visualisations

Example: A production operations workbook might contain:

```plaintext
Production Monitoring Workbook
  |
  +-- VM CPU and Memory
  +-- API Success and Failure Rate
  +-- Application Response Time
  +-- SQL Database Performance
  +-- AKS Pod Health
  +-- Active Alerts
```

### **Dashboards vs Workbooks**

| Azure Dashboard                 | Azure Monitor Workbook                   |
| ------------------------------- | ---------------------------------------- |
| General resource visualisation  | Advanced monitoring reports              |
| Can pin portal information      | Combines queries, charts, and parameters |
| Useful for operational overview | Useful for detailed analysis             |
| Simpler presentation            | More interactive and flexible            |

## **15. Azure Monitor and DevOps CI/CD**

Monitoring should be integrated into the complete application lifecycle.

```plaintext
Developer
   |
   v
Git Repository
   |
   v
Azure DevOps Pipeline
   |
   +---- Build
   +---- Unit Tests
   +---- Security Scan
   +---- Deployment
   |
   v
Azure App Service / AKS / Functions
   |
   v
Application Insights
   |
   v
Azure Monitor
   |
   +---- Performance Monitoring
   +---- Error Detection
   +---- Availability Monitoring
   +---- Alerts
   |
   v
DevOps Team
   |
   v
Troubleshooting / Rollback / Fix
```

### **Production deployment example**

Suppose you deploy a new version of a FastAPI application.

After deployment, configure monitoring for:

- HTTP 5xx response rate
- Average and p95 request duration
- Application exceptions
- Dependency failures
- Availability test failures

If the new deployment increases errors, Azure Monitor alerts the team. You can then investigate Application Insights and roll back the deployment if necessary.

**Advanced DevOps concept:** Use deployment annotations or release metadata to correlate a rise in errors with a particular release. This helps distinguish deployment-related regressions from unrelated infrastructure issues.

## **16. Terraform – Azure Monitor implementation**

For DevOps Engineers, monitoring resources should ideally be managed through Infrastructure as Code.

### **Example 1: Create a Log Analytics Workspace**

```hcl
resource "azurerm_log_analytics_workspace" "monitor" {
  name                = "law-production"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  sku                 = "PerGB2018"
  retention_in_days   = 30

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

### **Example 2: Create an Action Group**

```hcl
resource "azurerm_monitor_action_group" "devops" {
  name                = "ag-production-alerts"
  resource_group_name = azurerm_resource_group.rg.name
  short_name          = "prodalert"

  email_receiver {
    name          = "devops-team"
    email_address = "devops@example.com"
  }
}
```

Replace the example email with your actual notification address.

### **Example 3: Create a VM CPU metric alert**

```hcl
resource "azurerm_monitor_metric_alert" "cpu" {
  name                = "alert-vm-high-cpu"
  resource_group_name = azurerm_resource_group.rg.name
  scopes              = [azurerm_linux_virtual_machine.vm.id]

  description   = "Alert when VM CPU usage is high"
  severity      = 2
  frequency     = "PT1M"
  window_size   = "PT5M"
  auto_mitigate = true

  criteria {
    metric_namespace = "Microsoft.Compute/virtualMachines"
    metric_name      = "Percentage CPU"
    aggregation      = "Average"
    operator        = "GreaterThan"
    threshold       = 80
  }

  action {
    action_group_id = azurerm_monitor_action_group.devops.id
  }
}
```

### **Example 4: Create a diagnostic setting**

```hcl
resource "azurerm_monitor_diagnostic_setting" "vm" {
  name                       = "vm-diagnostics"
  target_resource_id         = azurerm_linux_virtual_machine.vm.id
  log_analytics_workspace_id = azurerm_log_analytics_workspace.monitor.id

  enabled_log {
    category = "AuditEvent"
  }

  enabled_metric {
    category = "AllMetrics"
  }
}
```

The diagnostic categories supported by each resource vary. Check the resource's available categories before applying this configuration.

**Terraform interview point:** Azure Monitor infrastructure can be deployed using Terraform, but the actual telemetry collection configuration, supported diagnostic categories, and agent installation must also be configured appropriately.

Official documentation: [Terraform – Azure Monitor Metric Alert](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_metric_alert?utm_source=chatgpt.com).

## **17. Azure CLI – Important commands**

### **Create a Log Analytics Workspace**

```bash
az monitor log-analytics workspace create \
  --resource-group rg-monitoring \
  --workspace-name law-production \
  --location centralindia
```

### **List workspaces**

```bash
az monitor log-analytics workspace list \
  --resource-group rg-monitoring \
  --output table
```

### **Show workspace details**

```bash
az monitor log-analytics workspace show \
  --resource-group rg-monitoring \
  --workspace-name law-production
```

### **List metric definitions for a VM**

```bash
az monitor metrics list-definitions \
  --resource <VM_RESOURCE_ID>
```

### **Query Log Analytics**

```bash
az monitor log-analytics query \
  --workspace <WORKSPACE_ID> \
  --analytics-query "Heartbeat | take 10" \
  --output table
```

### **List Azure Monitor alerts**

```bash
az monitor metrics alert list \
  --resource-group rg-monitoring \
  --output table
```

### **List Action Groups**

```bash
az monitor action-group list \
  --resource-group rg-monitoring \
  --output table
```

## **18. Monitoring security and networking**

In enterprise environments, monitoring data can contain sensitive information. It is important to protect both the data and its collection pipeline.

Important practices:

1. Use Azure RBAC to restrict access to monitoring workspaces.
2. Use managed identities where supported instead of hardcoded credentials.
3. Protect workspace access and configure private connectivity where required.
4. Avoid sending passwords, tokens, and sensitive personal information into application logs.
5. Configure retention according to business and compliance requirements.
6. Monitor changes to diagnostic settings and alert configurations.
7. Use separate workspaces or appropriate access controls for different teams and environments.

For private connectivity to Azure Monitor, investigate Azure Monitor Private Link Scope (AMPLS) and the associated Private Link configuration.

Documentation: [Microsoft Learn – Azure Monitor Private Link](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/private-link-security?utm_source=chatgpt.com).

## **19. Azure Monitor cost optimisation**

Monitoring is not automatically free. The cost depends on the features and data you use.

| Area                    | Cost consideration                                     |
| ----------------------- | ------------------------------------------------------ |
| Platform metrics        | Standard platform metrics are generally included       |
| Log Analytics ingestion | Volume of data ingested                                |
| Log retention           | Retention beyond included periods and applicable plans |
| Application Insights    | Telemetry ingestion and retention                      |
| Alerts                  | Depends on alert type and pricing model                |
| Managed Prometheus      | Metrics ingestion and storage pricing                  |
| Data export             | Destination and data transfer charges may apply        |

### **How to reduce monitoring costs**

- Collect only required logs.
- Avoid unnecessary verbose application logging.
- Filter unnecessary events through DCRs and supported transformations.
- Use appropriate retention periods.
- Avoid duplicate data collection.
- Review high-volume tables.
- Use sampling for application telemetry where appropriate.
- Monitor workspace ingestion using usage and cost information.

**Real-world example:** If every application instance sends excessive debug logs, your Log Analytics ingestion can increase significantly. Reducing unnecessary debug logging can reduce cost without sacrificing important operational visibility.

Official reference: [Microsoft Learn – Azure Monitor cost and usage](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/cost-usage?utm_source=chatgpt.com).

## **20. Production troubleshooting scenarios**

These are especially useful for Azure DevOps interviews.

### **Scenario 1: VM CPU suddenly reaches 95%**

**Investigation:**

1. Open Azure Monitor Metrics Explorer.
2. Select the VM and Percentage CPU.
3. Check the CPU trend and time range.
4. Use AMA and DCR-collected guest OS performance data to investigate processes.
5. Review relevant system and application logs.
6. Identify the process causing high CPU.
7. Apply corrective action.

### **Scenario 2: API response time has increased**

**Investigation:**

1. Open Application Insights.
2. Check request duration and p95 latency.
3. Review failed requests.
4. Check dependency duration.
5. Open distributed traces.
6. Identify slow database queries or external API calls.
7. Fix the bottleneck and monitor the next deployment.

### **Scenario 3: VM heartbeat is missing**

Possible reasons:

- VM is stopped or unavailable.
- Azure Monitor Agent is not running.
- DCR is not associated with the VM.
- Outbound connectivity is blocked.
- Agent configuration or permissions are incorrect.

Check:

```kusto
Heartbeat
| where TimeGenerated > ago(30m)
| summarize LastSeen = max(TimeGenerated)
    by Computer
```

Remember: missing heartbeat is an indicator to investigate, not definitive proof that the VM is stopped.

### **Scenario 4: Logs are not appearing in Log Analytics**

Check:

1. Is the correct Log Analytics Workspace configured?
2. Is Diagnostic Setting enabled for the resource?
3. Does the resource support the selected log category?
4. Is the DCR associated with the VM, if agent-based collection is used?
5. Is AMA healthy?
6. Are permissions and network connectivity correct?
7. Are you querying the correct workspace and table?

### **Scenario 5: Alert is not firing**

Check:

- Correct resource scope.
- Correct metric or signal.
- Correct threshold.
- Evaluation frequency.
- Evaluation window.
- Alert rule enabled state.
- Whether the condition was actually met.
- Action Group configuration.

### **Scenario 6: Deployment succeeded, but users report errors**

Check:

- Application Insights failed requests.
- Exception telemetry.
- Dependency failures.
- Response time.
- Deployment version.
- Application configuration and secrets.

Compare telemetry before and after deployment to determine whether the release introduced the issue.

## **21. Interview questions and answers**

**Q1. What is Azure Monitor?**

Azure Monitor is Microsoft's unified observability platform used to collect, analyse, and act on telemetry from Azure, hybrid infrastructure, and applications.

**Q2. What are the three pillars of observability?**

Metrics, logs, and distributed traces.

**Q3. What is the difference between metrics and logs?**

Metrics are numerical measurements collected over time, while logs are timestamped records of events.

**Q4. What is Log Analytics Workspace?**

It is a central resource used to store and query log data using KQL.

**Q5. What is KQL?**

Kusto Query Language is used to analyse and query log data in Azure Monitor.

**Q6. What is Application Insights?**

It is an application performance monitoring capability that helps identify application failures, performance issues, dependency problems, and availability issues.

**Q7. What is Azure Monitor Agent?**

AMA collects guest OS monitoring data from Azure and hybrid virtual machines.

**Q8. What is a DCR?**

A Data Collection Rule defines the data sources, collection configuration, optional processing, and destinations for monitoring data.

**Q9. What is the difference between Diagnostic Settings and DCR?**

Diagnostic Settings commonly route resource logs and metrics from supported Azure resources. DCRs configure data collection for supported agent-based and other collection scenarios.

**Q10. What is an Action Group?**

It defines the notifications and automated actions executed when an alert fires.

**Q11. What is the difference between metric and log alerts?**

Metric alerts evaluate numerical measurements. Log alerts evaluate query results from Log Analytics.

**Q12. What is Activity Log?**

It records subscription-level Azure control-plane events, such as resource creation, deletion, and configuration changes.

**Q13. What is VM Insights?**

It provides deeper performance and operational visibility into virtual machines.

**Q14. What is Container Insights?**

It provides monitoring and operational visibility into supported Kubernetes and container environments.

**Q15. How do you monitor an Azure App Service?**

Use Azure Monitor platform metrics, Application Insights, diagnostic settings, and alert rules to monitor availability, requests, errors, response time, and dependencies.

**Q16. How do you monitor an Azure Function?**

Use Application Insights to track executions, failures, exceptions, dependencies, and execution duration. Combine it with Azure Monitor alerts.

**Q17. How do you monitor AKS?**

Use Container Insights, managed Prometheus, Grafana, Log Analytics, and Application Insights.

**Q18. What is the difference between Azure Monitor Workspace and Log Analytics Workspace?**

Log Analytics Workspace stores log and trace data queried with KQL. Azure Monitor Workspace stores Prometheus metrics queried with PromQL.

**Q19. How do you reduce Azure Monitor costs?**

Control ingestion volume, filter unnecessary data, avoid duplicate collection, tune retention, and review high-volume tables.

**Q20. How would you design monitoring for a production application?**

I would monitor infrastructure metrics, application requests, errors, dependencies, availability, logs, and distributed traces. I would configure actionable alerts, dashboards, appropriate retention, and cost controls.

## **22. Practical hands-on project**



Recommended lab

**Build an end-to-end Azure monitoring solution**



Create a small environment with:

```plaintext
Resource Group
    |
    +---- Log Analytics Workspace
    |
    +---- Application Insights
    |
    +---- Azure App Service
    |
    +---- Action Group
    |
    +---- Metric / Log Alerts
    |
    +---- Workbook
```

### **Practical tasks**

- Create a Resource Group.
- Create a Log Analytics Workspace.
- Deploy a Python FastAPI application to Azure App Service.
- Configure Application Insights.
- Enable diagnostic settings for App Service.
- Generate successful and failed API requests.
- Query application telemetry using KQL.
- Create an alert for high HTTP 5xx errors.
- Create an Action Group.
- Configure an availability test.
- Build a Workbook with request count, failures, and response time.
- Reproduce a failure and investigate it.
- Deploy the monitoring infrastructure using Terraform.

**Expected result:** You should be able to explain how monitoring data is collected, stored, queried, visualised, and converted into actionable alerts.

## **23. Quick revision cheat sheet**

| Topic                   | Remember                           |
| ----------------------- | ---------------------------------- |
| Azure Monitor           | Overall monitoring platform        |
| Metrics                 | Numerical measurements             |
| Logs                    | Records of events                  |
| Traces                  | End-to-end request journey         |
| Log Analytics           | Log storage and KQL analysis       |
| Azure Monitor Workspace | Prometheus metrics and PromQL      |
| Application Insights    | Application performance monitoring |
| AMA                     | Guest OS data collection           |
| DCR                     | Data collection configuration      |
| Diagnostic Settings     | Resource log/metric routing        |
| Metric Alert            | Threshold-based monitoring         |
| Log Alert               | KQL-based monitoring               |
| Action Group            | Notification and automation        |
| Workbook                | Interactive monitoring report      |
| VM Insights             | VM monitoring                      |
| Container Insights      | Container/Kubernetes monitoring    |

## **24. Official Microsoft documentation**

These are the references I recommend keeping with your Markdown notes.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

**Microsoft Learn – Azure Monitor**

[Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/monitor-azure-monitor?utm_source=chatgpt.com)[Azure Monitor data platform](https://learn.microsoft.com/en-us/azure/monitoring-and-diagnostics/monitoring-overview-metrics?utm_source=chatgpt.com)[Azure Monitor Metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-platform-metrics?utm_source=chatgpt.com)[Monitor Azure resources](https://learn.microsoft.com/en-us/azure/azure-monitor/getting-started?utm_source=chatgpt.com)[Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview?WT.mc_id=AZ-MVP-5003548\&utm_source=chatgpt.com)[Data Collection Rules](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview?WT.mc_id=AZ-MVP-5000570\&utm_source=chatgpt.com)[Azure Monitor Alerts](https://learn.microsoft.com/en-us/azure/monitoring-and-diagnostics/monitoring-overview-alerts?utm_source=chatgpt.com)[Log Analytics and KQL tutorial](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-tutorial?utm_source=chatgpt.com)[Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview?utm_source=chatgpt.com)[Azure Monitor Workbooks](https://learn.microsoft.com/en-us/azure/azure-monitor/visualize/workbooks-overview?utm_source=chatgpt.com)

## **25. Recommended next topic in your Azure DevOps learning sequence**

After Azure Monitor, I recommend studying:

1. Azure Application Insights in depth – OpenTelemetry, distributed tracing, KQL and performance analysis.
2. Azure Monitor Alerts and Action Groups – advanced alert design.
3. Log Analytics and KQL – advanced queries and troubleshooting.
4. Azure Managed Grafana and Prometheus – AKS observability.
5. Azure Monitor with Terraform and Azure DevOps – complete monitoring automation.

**My recommendation:** Practise KQL and Application Insights first. These are particularly valuable when you need to troubleshoot real production issues across App Services, Functions, APIs, and AKS.