# **Azure Database Services – Complete Notes (Basic to Advanced)**

This topic covers Azure database services from a DevOps and cloud-architecture perspective, including database selection, architecture, networking, security, backup, high availability, disaster recovery, Terraform, and interview questions.

The most important thing to understand first is that **Azure offers different database services for different data models and workloads**. You should choose a database based on how the application stores, accesses, and scales its data—not simply based on popularity.

## **1. Azure database services overview**

Azure database services can be grouped into relational, NoSQL, caching, and analytics databases.

**Azure database services at a glance**

| Category        | Azure service                          | Typical use                                    |
| --------------- | -------------------------------------- | ---------------------------------------------- |
| Relational      | Azure SQL Database                     | Modern applications using SQL Server           |
| Relational      | Azure SQL Managed Instance             | Migrating existing SQL Server applications     |
| Relational      | SQL Server on Azure VM                 | Full control over SQL Server and OS            |
| Relational      | Azure Database for PostgreSQL          | Applications using PostgreSQL                  |
| Relational      | Azure Database for MySQL               | WordPress and MySQL-based applications         |
| NoSQL           | Azure Cosmos DB                        | Globally distributed, low-latency applications |
| In-memory cache | Azure Managed Redis                    | Caching, sessions, fast data access            |
| Analytics       | Microsoft Fabric / Azure data services | Large-scale analytics and reporting            |

Service selection overview: Microsoft Azure Architecture Center.&#x20;

Microsoft Learn+2



## **2. Relational vs NoSQL databases**

### **Relational database (SQL)**

A relational database stores data in tables with rows and columns. Tables can be connected using relationships and keys.

Example: an e-commerce application.

**Customers table**

| CustomerId | Name  | City    |
| ---------- | ----- | ------- |
| 101        | Ahmed | Lucknow |
| 102        | Rahul | Delhi   |

**Orders table**

| OrderId | CustomerId | Amount |
| ------- | ---------- | ------ |
| 5001    | 101        | 2500   |
| 5002    | 102        | 1800   |

Here, `CustomerId` connects the two tables.

Important concepts:

- Schema: structure of the database.
- Primary key: uniquely identifies a row.
- Foreign key: connects related tables.
- Index: improves query performance.
- Joins: retrieve data from multiple tables.
- Transactions: execute related operations as a logical unit.
- ACID: Atomicity, Consistency, Isolation, Durability.

**Where to use:** banking, payroll, billing, inventory, order management, and applications requiring structured data and transactional consistency.

### **NoSQL database**

NoSQL databases are designed for flexible data models and workloads that may need large-scale distribution.

Example JSON document:

```json
{
  "customerId": 101,
  "name": "Ahmed",
  "city": "Lucknow",
  "orders": [
    {
      "orderId": 5001,
      "amount": 2500
    }
  ]
}
```

Common NoSQL models:

| Model       | Example                        |
| ----------- | ------------------------------ |
| Document    | JSON documents                 |
| Key-value   | Redis                          |
| Graph       | Relationships between entities |
| Wide-column | Large distributed datasets     |

**Where to use:** product catalogs, IoT telemetry, user profiles, gaming, globally distributed applications, and high-volume event data.

### **SQL vs NoSQL**

| Feature       | SQL                                      | NoSQL                                    |
| ------------- | ---------------------------------------- | ---------------------------------------- |
| Structure     | Tables                                   | Documents, key-value, graph, etc.        |
| Schema        | Usually predefined                       | Often flexible                           |
| Relationships | Native joins and foreign keys            | Often handled through application design |
| Transactions  | Strong relational transactions           | Depends on database and data model       |
| Scaling       | Often vertical; horizontal options exist | Often designed for distributed scaling   |
| Example       | Azure SQL                                | Cosmos DB                                |

**Interview point:** NoSQL does not mean there are no transactions or consistency guarantees. Those capabilities depend on the database and its configuration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **3. Azure SQL family – the most important topic**

Azure SQL is a family of SQL Server-based services. It has three main deployment choices.

[cmty_blog_detail](https://images.openai.com/static-rsc-4/vcxk54hnwEmg2qjsHzO9fvkZ-R-435Y0xaaSQspWjbQ-qkrdoSOHQ-M8F-dHU_i0mLQcvxonM7aGxv-zR7IIq9rGNUcsKNMapQtUMbsicwGMuHXS7wGrpAhVUHatILsUyx3nJrhRMkQT6xo4-l9nOA0CwfxjbtE-QdLcCR9_95U?purpose=inline)

[community.dynamics.com](https://community.dynamics.com/blogs/post/?postid=22ce1a68-bb3f-4139-ae19-2a1d660286b1\&utm_source=chatgpt.com)

### **A. Azure SQL Database**

PaaS

A fully managed relational database service.

Microsoft manages:

- Database engine and operating system patching.
- Infrastructure maintenance.
- Built-in backups.
- High availability.
- Many routine database operations.

You manage:

- Database schema and queries.
- Users and permissions.
- Application connections.
- Performance tuning and workload design.
- Database-level configuration exposed by the service.

**Example:** You are developing a new .NET or Python application and need a managed SQL Server database. Azure SQL Database is a strong choice.

Important features:

| Feature               | Explanation                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------- |
| Single database       | Dedicated database resource                                                              |
| Elastic pool          | Multiple databases share a pool of compute resources                                     |
| Serverless            | Compute can automatically scale and pause after inactivity when configured and supported |
| Hyperscale            | Designed for large databases and high scalability                                        |
| Zone redundancy       | Helps protect against availability-zone failures                                         |
| Point-in-time restore | Restore to an earlier point within backup retention                                      |

Microsoft documentation: [Azure SQL Database overview](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview?view=azuresql-vm\&utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **B. Azure SQL Managed Instance**

PaaS

A managed SQL Server instance designed to provide high compatibility with existing SQL Server workloads.

Use it when:

- You have an existing on-premises SQL Server application.
- The application depends on instance-level features.
- You want to migrate with minimal application changes.
- You need private networking integration with an Azure VNet.

Example:

Your company has an on-premises SQL Server application with multiple databases and SQL Agent jobs. You want to migrate it to Azure without redesigning the application significantly.

Managed Instance may be a better fit than Azure SQL Database.

### **C. SQL Server on Azure Virtual Machines**

IaaS

You install and operate SQL Server on an Azure virtual machine.

You manage:

- Windows or Linux operating system.
- SQL Server installation and configuration.
- Patching and maintenance.
- Backup configuration.
- High availability configuration.
- Database engine and performance tuning.

Use it when you need:

- Full operating system access.
- Full SQL Server instance control.
- Specific SQL Server features or configurations.
- A lift-and-shift migration with minimal changes.

### **Azure SQL comparison – interview favourite**

| Feature                      | SQL Database                                      | Managed Instance         | SQL Server VM                 |
| ---------------------------- | ------------------------------------------------- | ------------------------ | ----------------------------- |
| Service model                | PaaS                                              | PaaS                     | IaaS                          |
| OS access                    | No                                                | No                       | Yes                           |
| SQL Server engine management | Microsoft                                         | Microsoft                | You                           |
| Patching                     | Microsoft                                         | Microsoft                | You manage                    |
| Backups                      | Built-in                                          | Built-in                 | You configure/manage          |
| VNet integration             | Private Endpoint and supported networking options | Native VNet deployment   | VNet                          |
| Compatibility                | Database-level                                    | High instance-level      | Full SQL Server control       |
| Best for                     | New cloud apps                                    | Existing SQL Server apps | Full control / lift-and-shift |

**Remember this interview rule:**

- New cloud-native application → Azure SQL Database.
- Existing SQL Server application needing high compatibility → Managed Instance.
- Full SQL Server and OS control → SQL Server on Azure VM.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2

## **4. Azure SQL architecture**

Understand the connection flow:

**User / Browser / Mobile App**

**Azure Front Door / Application Gateway**

**Application Layer – App Service / AKS / VM**

**Private Endpoint / Private DNS**

**Azure SQL Database**

Tables · Indexes · Stored Procedures · Transactions

Example production flow:

1. User sends a request to the application.
2. Front Door or Application Gateway routes the request.
3. The application runs on App Service, AKS, or a VM.
4. The application authenticates to Azure SQL.
5. The connection uses a private network path when configured.
6. SQL executes the query and returns the result.
7. The application sends the response to the user.

**Important:** Front Door and Application Gateway route application traffic. They are not database load balancers. Database connectivity is handled by the application using the database endpoint and connection configuration.

## **5. Azure Database for PostgreSQL**

PaaS

A fully managed PostgreSQL database service.

Typical use cases:

- Python applications.
- Django and FastAPI backends.
- Open-source applications.
- Geospatial applications using PostGIS.
- Applications that require PostgreSQL extensions.

The main deployment model to learn is **Flexible Server**.

Key features:

- Burstable, General Purpose, and Memory Optimized compute tiers.
- Configurable maintenance windows.
- Automated backups.
- Point-in-time restore.
- Private networking.
- Availability-zone-aware high availability.
- Stop/start capability for supported cost-saving scenarios.

For high availability, Azure can provision a primary and a physically separated standby. With synchronous replication, committed transactions are replicated to the standby.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



Documentation: [Azure Database for PostgreSQL Flexible Server](https://learn.microsoft.com/azure/postgresql/flexible-server/overview?utm_source=chatgpt.com).

## **6. Azure Database for MySQL**

PaaS

A fully managed MySQL Community Edition database.

Typical use cases:

- WordPress.
- PHP applications.
- E-commerce platforms.
- Existing MySQL applications.
- Open-source web applications.

Important features:

- Flexible Server deployment.
- Automated backups and point-in-time restore.
- High availability with automatic failover.
- Private networking or public access with firewall rules.
- Read replicas for scaling read workloads.
- Burstable, General Purpose, and Memory Optimized tiers.

Azure Database for MySQL Flexible Server supports backup retention configurable from 1 to 35 days.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



Documentation: [Azure Database for MySQL Flexible Server](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/overview?utm_source=chatgpt.com).

## **7. Azure Cosmos DB**

NoSQL / PaaS

Azure Cosmos DB is a globally distributed NoSQL database service designed for low-latency and highly scalable applications.

Typical use cases:

- IoT applications.
- Gaming platforms.
- User profiles.
- Product catalogs.
- Global applications.
- Real-time applications with large request volumes.

Important concepts:

| Concept              | Meaning                                      |
| -------------------- | -------------------------------------------- |
| Account              | Top-level Cosmos DB resource                 |
| Database             | Logical grouping of containers               |
| Container            | Stores items/documents                       |
| Item                 | Individual JSON document                     |
| Partition key        | Determines how data is distributed           |
| Request Units (RU/s) | Measure of database throughput consumption   |
| Consistency level    | Controls how reads observe replicated writes |

### **Cosmos DB hierarchy**

```plaintext
Cosmos DB Account
       |
       +-- Database
              |
              +-- Container
                     |
                     +-- Item (JSON document)
                     +-- Item (JSON document)
                     +-- Item (JSON document)
```

### **Partition key**

A partition key determines how Cosmos DB distributes data across logical and physical partitions.

Example:

```json
{
  "customerId": "C101",
  "orderId": "O5001",
  "amount": 2500
}
```

If your common queries retrieve orders by `customerId`, that may be a suitable partition-key candidate. You must also consider data distribution and avoid hot partitions.

### **Consistency levels**

Cosmos DB provides different consistency choices:

- Strong
- Bounded staleness
- Session
- Consistent prefix
- Eventual

The choice is a trade-off between consistency, availability, latency, and application requirements.

**Interview point:** RU/s is not simply the number of requests per second. It is a throughput measure that accounts for the resources consumed by database operations.

## **8. Azure Managed Redis – caching layer**

A database stores persistent application data. A cache stores frequently accessed data temporarily in memory to reduce response time and database load.

Example:

Without caching:

```plaintext
User → Application → Azure SQL Database
                    Every request queries SQL
```

With caching:

```plaintext
User → Application → Azure Managed Redis
                    Cache HIT → Return cached data

                    Cache MISS → Query Azure SQL
                                 Store result in cache
                                 Return result
```

Typical cached information:

- User sessions.
- Product details.
- Frequently accessed configuration.
- Shopping cart data.
- Frequently requested API responses.

**Important:** A cache is not normally a replacement for your primary database. Cache data can expire or be evicted, so the application must be able to retrieve persistent data from its source.

Microsoft documentation: [Azure Managed Redis documentation](https://learn.microsoft.com/azure/redis/?utm_source=chatgpt.com).

## **9. Database networking in Azure**

This is especially important for DevOps and cloud infrastructure interviews.

### **Public endpoint vs private endpoint**

| Feature      | Public access                                        | Private access                        |
| ------------ | ---------------------------------------------------- | ------------------------------------- |
| Connectivity | Public DNS endpoint                                  | Private IP / private network          |
| Exposure     | Can be internet-reachable, subject to firewall rules | Not exposed through a public IP       |
| Security     | Firewall and authentication controls                 | VNet connectivity plus authentication |
| Common use   | Restricted development or external access            | Production workloads                  |

For Azure SQL Database, you can use a Private Endpoint through Azure Private Link.

For Azure Database for PostgreSQL and MySQL Flexible Server, private VNet integration is also available.

### **Private Endpoint architecture**

**Application subnet**

App Service / AKS / VM

**Private DNS resolution**

Database hostname resolves to private IP

**Private Endpoint**

Private IP in your VNet

**Azure SQL Database**

Important points:

1. Create the Private Endpoint.
2. Configure the appropriate Private DNS zone.
3. Link the DNS zone to the application VNet.
4. Verify the database hostname resolves to the private IP.
5. Test connectivity from the application subnet.
6. Disable public network access only after private connectivity is verified.

**Common interview question:** I created a Private Endpoint, but my application still cannot connect. What would you check?

Answer:

- DNS resolution.
- Private DNS zone and VNet link.
- NSG and UDR rules.
- Firewall settings.
- Correct database hostname and port.
- Authentication and database permissions.
- Application connection string.

## **10. Database authentication and security**

### **Authentication options**

| Method                         | Explanation                                               |
| ------------------------------ | --------------------------------------------------------- |
| Username/password              | Traditional database authentication                       |
| Microsoft Entra authentication | Identity-based authentication                             |
| Managed Identity               | Passwordless authentication for supported Azure workloads |
| Service principal              | Application identity used for authentication              |

For production applications, prefer Managed Identity and Microsoft Entra authentication where supported.

Example architecture:

```plaintext
Azure App Service
       |
       | Managed Identity
       |
Microsoft Entra ID
       |
       | Token
       |
Azure SQL Database
       |
       | Database permissions
       |
Access granted
```

### **Database security checklist**

- Use least-privilege database permissions.
- Prefer Managed Identity where supported.
- Use Private Endpoint or private VNet integration.
- Avoid hardcoded database passwords.
- Store secrets in Azure Key Vault when secrets are required.
- Enable encryption at rest and in transit.
- Enable auditing and diagnostic logging.
- Monitor failed login attempts.
- Restrict public network access.
- Regularly review database access.

**Important distinction:** Managed Identity provides authentication. It does not automatically grant database permissions. You must configure the appropriate database user and roles.

## **11. Azure database backup, high availability and disaster recovery**

Understand these three concepts separately:

| Concept                | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| Backup                 | Recover deleted, corrupted, or accidentally modified data   |
| High Availability (HA) | Maintain service availability during infrastructure failure |
| Disaster Recovery (DR) | Recover service after a major regional failure              |

### **Azure SQL Database backup**

Azure SQL Database provides automated backups.

Important backup options:

| Backup option                | Purpose                                                |
| ---------------------------- | ------------------------------------------------------ |
| Point-in-time restore (PITR) | Restore to a previous point within retention           |
| Long-term retention (LTR)    | Keep selected backups for extended periods             |
| Geo-restore                  | Restore using geo-replicated backups in another region |

Microsoft documents automated full, differential, and transaction-log backups. The exact recovery options depend on the database tier and backup configuration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **Active geo-replication**

Active geo-replication continuously replicates an Azure SQL Database to a readable secondary database.

```plaintext
Primary Region                    Secondary Region

Azure SQL Database
       |
       | Asynchronous replication
       |
       +------------------------> Geo-secondary database
                                      |
                                      |
                                 Readable replica
```

Use cases:

- Disaster recovery.
- Read scaling.
- Regional business continuity.

### **Failover groups**

Failover groups provide disaster recovery for groups of databases and a stable listener endpoint for applications.

```plaintext
Primary Region                 Secondary Region

SQL Logical Server              SQL Logical Server
       |                              |
       |                              |
  Database A  ---------------->  Database A
  Database B  ---------------->  Database B
       |                              |
  Primary listener              Secondary listener
```

Applications connect through the listener rather than hardcoding a particular server endpoint.

### **PostgreSQL and MySQL HA**

Both Flexible Server offerings support HA configurations with standby replicas and automatic failover. The precise behavior and availability guarantees depend on the selected HA deployment model.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **Important interview distinction**

- Active geo-replication: database-level replication.
- Failover groups: coordinated failover for multiple databases with listener endpoints.
- Geo-restore: restore from geo-redundant backups.
- Zone-redundant HA: helps protect against availability-zone failures within a region.

For Azure SQL, geo-replication and failover groups are generally used for faster regional recovery, while geo-restore is a backup-based recovery approach.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **12. Database performance and scaling**

### **Vertical scaling**

Increase the compute resources of the database.

```plaintext
Before:  2 vCores
After:   8 vCores
```

Useful when the workload needs more CPU or memory.

### **Horizontal scaling**

Distribute workload across multiple database instances, replicas, or partitions.

Examples:

- Read replicas.
- Database sharding.
- Cosmos DB partitioning.
- Application-level data distribution.

### **Database performance concepts**

| Concept            | Purpose                                     |
| ------------------ | ------------------------------------------- |
| Indexing           | Speeds up data retrieval                    |
| Query optimization | Reduces query execution cost                |
| Connection pooling | Reuses database connections                 |
| Read replicas      | Offloads read traffic                       |
| Caching            | Reduces repeated database queries           |
| Partitioning       | Splits large datasets into manageable parts |
| Monitoring         | Identifies resource and query bottlenecks   |

### **Common performance problems**

**Problem 1: Slow SQL query**

Possible causes:

- Missing indexes.
- Poor query design.
- Large table scans.
- Blocking and locking.
- Insufficient compute resources.

**Problem 2: Too many database connections**

Solution:

- Use connection pooling.
- Set appropriate connection limits.
- Close connections properly.
- Avoid creating a new connection for every individual operation.

**Problem 3: High database CPU**

Solution:

- Identify expensive queries.
- Review execution plans.
- Optimize indexes.
- Check for inefficient application queries.
- Scale compute if required.

## **13. Terraform – Azure database resources**

For DevOps engineers, understand how database infrastructure is provisioned through Terraform.

### **Important Terraform resources**

| Resource                             | Purpose                    |
| ------------------------------------ | -------------------------- |
| `azurerm_mssql_server`               | Azure SQL logical server   |
| `azurerm_mssql_database`             | Azure SQL Database         |
| `azurerm_mssql_firewall_rule`        | SQL server firewall rule   |
| `azurerm_private_endpoint`           | Private connectivity       |
| `azurerm_private_dns_zone`           | Private DNS                |
| `azurerm_postgresql_flexible_server` | PostgreSQL Flexible Server |
| `azurerm_mysql_flexible_server`      | MySQL Flexible Server      |
| `azurerm_cosmosdb_account`           | Cosmos DB account          |

### **Example: Azure SQL Database using Terraform**

```hcl
resource "azurerm_mssql_server" "sql_server" {
  name                         = "devops-sql-server-001"
  resource_group_name          = azurerm_resource_group.rg.name
  location                     = azurerm_resource_group.rg.location
  version                      = "12.0"
  administrator_login          = var.sql_admin_username
  administrator_login_password = var.sql_admin_password

  minimum_tls_version = "1.2"

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}

resource "azurerm_mssql_database" "database" {
  name      = "application-db"
  server_id = azurerm_mssql_server.sql_server.id

  sku_name    = "S0"
  max_size_gb = 10

  tags = {
    Environment = "Production"
  }
}
```

**Security note:** Do not hardcode credentials in Terraform files or commit them to Git. Use secure pipeline variables or a suitable secrets-management approach. Terraform state may contain sensitive values, so protect it with access controls and encryption.

The example is a learning baseline. For production, add the appropriate private networking, identity configuration, backup requirements, auditing, and monitoring. Check the current provider documentation before applying it.

### **Example: PostgreSQL Flexible Server**

```hcl
resource "azurerm_postgresql_flexible_server" "postgres" {
  name                = "devops-postgres-001"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location

  version  = "16"
  sku_name = "B_Standard_B1ms"

  storage_mb   = 32768
  storage_tier = "P4"

  backup_retention_days = 7

  tags = {
    Environment = "Development"
    ManagedBy   = "Terraform"
  }
}
```

This is a basic development example, not a production sizing recommendation.

### **Example: Terraform pipeline for database infrastructure**

```plaintext
Developer pushes Terraform code
           |
           v
Azure DevOps Pipeline
           |
           v
Terraform Format
           |
           v
TFLint
           |
           v
tfsec / Trivy
           |
           v
Terraform Validate
           |
           v
Terraform Plan
           |
           v
Manual Approval
           |
           v
Terraform Apply
           |
           v
Azure Database Provisioned
           |
           v
Connectivity and Health Checks
```

For your learning pipeline, keep infrastructure provisioning separate from application database migrations. Terraform should manage the database infrastructure; a controlled deployment or migration tool should manage schema changes.

## **14. Monitoring and troubleshooting databases**

As a DevOps engineer, you should know how to monitor database health.

### **Azure monitoring services**

| Service                             | Purpose                                           |
| ----------------------------------- | ------------------------------------------------- |
| Azure Monitor                       | Database metrics and monitoring                   |
| Log Analytics                       | Query and analyze diagnostic logs                 |
| Application Insights                | Application dependency and performance monitoring |
| Azure SQL Query Performance Insight | Identify expensive queries                        |
| Azure alerts                        | Notify teams when thresholds are breached         |
| Microsoft Defender for Cloud        | Security recommendations and threat protection    |

### **Important metrics**

| Metric              | What it indicates                               |
| ------------------- | ----------------------------------------------- |
| CPU percentage      | CPU utilization                                 |
| Storage percentage  | Database storage consumption                    |
| Memory usage        | Memory pressure                                 |
| Connections         | Number of active connections                    |
| Deadlocks           | Transactions blocking each other                |
| Query duration      | Query execution time                            |
| DTU percentage      | Resource utilization under DTU purchasing model |
| Data I/O percentage | Data read/write resource utilization            |
| Log I/O percentage  | Transaction log resource utilization            |

### **Troubleshooting scenarios**

**Scenario 1: Application cannot connect to Azure SQL**

Check:

1. Database server status.
2. Connection string.
3. Firewall rules.
4. Private Endpoint connectivity.
5. Private DNS resolution.
6. Authentication.
7. NSG and UDR rules.

**Scenario 2: Database CPU is 95%**

Check:

1. Expensive queries.
2. Execution plans.
3. Missing indexes.
4. Blocking and deadlocks.
5. Database compute capacity.

**Scenario 3: Database storage is full**

Check:

1. Database storage consumption.
2. Transaction log growth.
3. Unnecessary data and indexes.
4. Retention and archival policies.
5. Whether storage scaling is required.

**Scenario 4: Application is receiving connection timeout errors**

Check:

1. Network connectivity.
2. DNS resolution.
3. Firewall and NSG rules.
4. Connection pool configuration.
5. Database availability.
6. Whether the application is exhausting connection limits.

## **15. Real-world production architecture**

Consider an e-commerce application hosted on Azure.

## **Production e-commerce architecture**

**Users**

**Azure Front Door + WAF**

**Application Gateway / API entry**

**App Service / AKS – Backend API**

**Azure SQL**

Orders, payments, customers

**Redis**

Cache, sessions, cart data

**Cosmos DB**

Product catalogue, flexible data

**Key Vault**

Secrets and certificates

**Private networking + monitoring + backup + DR**

### **Why use multiple databases?**

- Azure SQL: transactional data requiring relational consistency.
- Cosmos DB: flexible product or user data with globally distributed access requirements.
- Redis: frequently accessed data that benefits from caching.
- Key Vault: credentials and secrets, not application database records.

Do not introduce multiple database technologies without a real workload requirement. Each additional service adds operational complexity and cost.

## **16. Common Azure database interview questions**

### **Basic questions**

**Q1. What is Azure SQL Database?**

A fully managed PaaS relational database service based on the SQL Server engine.

**Q2. What is the difference between SQL and NoSQL?**

SQL uses relational tables and structured relationships. NoSQL supports data models such as documents, key-value, graph, and wide-column.

**Q3. What is the difference between Azure SQL Database and Managed Instance?**

SQL Database is designed for modern cloud applications, while Managed Instance offers higher SQL Server instance compatibility for existing applications.

**Q4. What is a primary key?**

A column or combination of columns that uniquely identifies each row.

**Q5. What is a foreign key?**

A constraint that establishes a relationship between tables.

**Q6. What is indexing?**

A database structure that improves data retrieval performance.

### **Intermediate questions**

**Q7. What is an Azure SQL Elastic Pool?**

A shared compute resource model that allows multiple databases to share allocated resources.

**Q8. What is Azure SQL Hyperscale?**

A service tier designed for large databases and scalable workloads using a separated compute and storage architecture.

**Q9. What is a Private Endpoint?**

A private IP-based network interface that connects to a supported Azure service through Azure Private Link.

**Q10. What is connection pooling?**

Reusing database connections instead of repeatedly creating and destroying them.

**Q11. What is database replication?**

Maintaining copies of database data on other database instances or regions.

**Q12. What is the difference between HA and DR?**

HA protects against failures that interrupt service availability. DR focuses on recovering from larger disasters, such as regional outages.

**Q13. What is Point-in-Time Restore?**

Restoring a database to a selected earlier point within its supported backup retention period.

**Q14. What is a read replica?**

A secondary database used to serve read workloads, reducing pressure on the primary.

### **Advanced questions**

**Q15. What is the difference between Active Geo-Replication and Failover Groups?**

Active Geo-Replication is configured per database. Failover Groups coordinate failover for multiple databases and provide listener endpoints.

**Q16. What happens if an Azure SQL primary region goes down?**

The recovery approach depends on the configured DR architecture. You may fail over to a geo-secondary using a failover group or recover from geo-redundant backups.

**Q17. How do you secure an Azure SQL Database?**

Use private connectivity, identity-based authentication, least-privilege access, encryption, auditing, and monitoring.

**Q18. How do you connect an App Service to Azure SQL without storing passwords?**

Use Managed Identity, configure the database identity and permissions, and connect using an appropriate token-based authentication method.

**Q19. What is RU/s in Cosmos DB?**

Request Units per second, a measure of the throughput consumed by database operations.

**Q20. What is a partition key in Cosmos DB?**

A property used to distribute documents across logical partitions. It affects scalability, query efficiency, and workload distribution.

**Q21. What are Cosmos DB consistency levels?**

Strong, bounded staleness, session, consistent prefix, and eventual.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



**Q22. How would you troubleshoot a slow database?**

Check query execution plans, CPU, I/O, indexes, blocking, connections, and database capacity.

**Q23. How would you implement database changes in a CI/CD pipeline?**

Use version-controlled database migration scripts, validate them, test against a non-production database, obtain approval, and apply migrations through a controlled deployment stage.

**Q24. Why should database passwords not be stored in Terraform code?**

They can leak through source control, logs, pipeline output, or Terraform state. Use secure secret handling and protect the state backend.

**Q25. How do you design a multi-region database architecture?**

Select an appropriate database replication or DR capability, configure secondary-region networking and application readiness, define RPO/RTO, and regularly test failover.

## **17. Hands-on practical lab**

Build a small application database environment.

Recommended learning project

**Lab 1 – Provision Azure SQL Database**

1. Create a Resource Group.
2. Create an Azure SQL logical server.
3. Create an Azure SQL Database.
4. Configure authentication.
5. Configure networking.
6. Connect using SQL Server Management Studio or Azure Data Studio.
7. Create a sample table.
8. Insert and retrieve data.

Example SQL:

```sql
CREATE TABLE Employees (
    EmployeeId INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Department VARCHAR(50),
    Salary DECIMAL(10,2)
);

INSERT INTO Employees
VALUES
(1, 'Ahmed', 'DevOps', 50000),
(2, 'Rahul', 'Cloud', 60000);

SELECT * FROM Employees;
```

**Lab 2 – Connect an application**

- Create an Azure App Service.
- Enable its Managed Identity.
- Configure Microsoft Entra authentication for Azure SQL.
- Create the database user and grant appropriate permissions.
- Connect the application to SQL.
- Test the connection.

**Lab 3 – Database backup and DR**

- Configure backup storage redundancy.
- Perform a point-in-time restore.
- Understand geo-replication and failover groups.
- Document your recovery procedure.

**Lab 4 – Terraform automation**

- Provision the SQL server and database using Terraform.
- Store Terraform state securely.
- Run `fmt`, `validate`, and `plan`.
- Add approval before production apply.
- Validate database connectivity after deployment.

## **18. Quick revision cheat sheet**

| Requirement                         | Azure service / feature              |
| ----------------------------------- | ------------------------------------ |
| Managed SQL database                | Azure SQL Database                   |
| Existing SQL Server migration       | SQL Managed Instance                 |
| Full SQL Server control             | SQL Server on VM                     |
| PostgreSQL application              | Azure Database for PostgreSQL        |
| MySQL application                   | Azure Database for MySQL             |
| Globally distributed NoSQL          | Cosmos DB                            |
| In-memory caching                   | Azure Managed Redis                  |
| Private database access             | Private Endpoint / VNet integration  |
| SQL backup recovery                 | PITR                                 |
| Long-term SQL backups               | LTR                                  |
| SQL regional DR                     | Failover Groups / Geo-Replication    |
| SQL performance                     | Query Store / performance monitoring |
| Passwordless application connection | Managed Identity                     |
| Infrastructure automation           | Terraform                            |

## **19. Official Microsoft documentation**

These are the primary references to keep alongside your Markdown notes.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

**Microsoft Learn – Azure databases**

- [Azure SQL service comparison](https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview?view=azuresql-vm\&utm_source=chatgpt.com)
- [Azure SQL Database overview](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview?view=azuresql-vm\&utm_source=chatgpt.com)
- [Azure SQL backup and restore](https://learn.microsoft.com/en-us/azure/azure-sql/database/recovery-using-backups?view=azuresql\&utm_source=chatgpt.com)
- [Azure SQL Active Geo-Replication](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-active-geo-replication?utm_source=chatgpt.com)
- [PostgreSQL Flexible Server](https://learn.microsoft.com/azure/postgresql/flexible-server/overview?utm_source=chatgpt.com)
- [MySQL Flexible Server](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/overview?utm_source=chatgpt.com)
- [Cosmos DB databases, containers and items](https://learn.microsoft.com/en-us/azure/cosmos-db/databases-containers-items?utm_source=chatgpt.com)
- [Cosmos DB partitioning](https://learn.microsoft.com/en-us/%20azure/cosmos-db/partitioning-overview?utm_source=chatgpt.com)
- [Cosmos DB consistency levels](https://learn.microsoft.com/azure/cosmos-db/consistency-levels?utm_source=chatgpt.com)
- [Cosmos DB reliability](https://learn.microsoft.com/en-us/azure/cosmos-db/high-availability?utm_source=chatgpt.com)

## **20. What you should master for DevOps interviews**

My recommended order of study:

1. Azure SQL Database vs Managed Instance vs SQL VM.
2. SQL database networking and Private Endpoint.
3. Managed Identity and database authentication.
4. Backup, PITR, HA, geo-replication and failover groups.
5. PostgreSQL and MySQL Flexible Server.
6. Cosmos DB, RU/s, partition keys and consistency.
7. Terraform database provisioning.
8. Database migration in CI/CD pipelines.
9. Monitoring and troubleshooting.

**Your practical goal:** Be able to explain how you would provision a database using Terraform, securely connect an Azure application to it, monitor it, back it up, and recover it after a failure.

Next topic in this learning sequence could be **Azure Storage Services – Storage Accounts, Blob, Files, Queues, Tables, redundancy, lifecycle management, Private Endpoints and Terraform**.