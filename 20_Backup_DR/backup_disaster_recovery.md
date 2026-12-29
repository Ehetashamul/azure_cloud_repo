# **Azure Backup and Disaster Recovery (DR) – Complete Notes from Basic to Advanced**

Backup and Disaster Recovery are two essential concepts in Azure infrastructure and DevOps engineering.

They are related, but they solve different problems:

- **Backup:** Protects data so that it can be recovered if it is deleted, corrupted, encrypted, or lost.
- **Disaster Recovery (DR):** Restores application services and infrastructure when a major failure makes the primary environment unavailable.

**Easy way to remember:**

> Backup protects your data. Disaster Recovery restores your business services.

## **1. Backup vs Disaster Recovery**

Imagine you have a production application running in Azure Central India.

It contains:

- Frontend hosted on Azure App Service.
- Backend API hosted on Azure App Service.
- Azure SQL Database.
- Virtual Machines.
- Storage Accounts.

Now consider two incidents.

**Scenario A – Accidental deletion**

A developer accidentally deletes an important database record or a VM disk gets corrupted.

You recover the required data using a backup.

**Scenario B – Regional disaster**

Your primary Azure region becomes unavailable.

You need to restore your application in another Azure region, such as South India, using replicated infrastructure and data.

This is Disaster Recovery.

[Backup Disaster Recovery | The NIC Group, Inc.](https://images.openai.com/static-rsc-4/yfBqjyvUIFOQUU8JZnZwlFedFQz5osCUKS7YyknTLPCBlNxrqOvzqBaJACfkLjxJNh91sMDRL0sQpvadnyDSd4m2amxiBo2Ojh2zs8WpFVRFJOwWFybA4_lrPcrfNeor3bSrBFl6pXsnEWRFfg3IXPKwWpzXuCQNotFsICFSwRI?purpose=inline)

**Backup**

Recover lost or corrupted data.

[Low-code Process Automation > Automation - Test and Production environments > Automation Service Overview > Reliability > Disaster Recovery](https://images.openai.com/static-rsc-4/pruUfzXWLMpnhI4VzhdjS6NqrqagTpE25oVhfMujIfIGlI-MDtthyBpTjB7--jG6PWPPeqzU47Ndw3O0zFYY7MpjkSzoWbIfMuESspZvI4LvbgOzUqlKqG0_suhdeYlJ8tuwzYtI8S_N5zBA-mlUu4Et3Qks1MiMwoZWtlNl754?purpose=inline)

**Disaster Recovery**

Restore application availability.

## **2. Backup vs DR – Core differences**

| Parameter         | Backup                                      | Disaster Recovery                                    |
| ----------------- | ------------------------------------------- | ---------------------------------------------------- |
| Main purpose      | Data protection                             | Business continuity                                  |
| Focus             | Recover data                                | Recover services                                     |
| Typical failure   | Accidental deletion, corruption, ransomware | Region failure, major outage                         |
| Recovery location | Usually backup vault or alternate storage   | Secondary region/site                                |
| Recovery method   | Restore backup                              | Failover and failback                                |
| RTO               | Depends on restore process                  | Depends on DR architecture                           |
| RPO               | Depends on backup frequency                 | Depends on replication frequency                     |
| Cost              | Backup storage and operations               | Secondary infrastructure, replication and operations |
| Example           | Restore a VM from yesterday's backup        | Run the application in another region                |

**Important:** Backup and DR should be designed together. Replication alone is not a substitute for backup because corrupted or maliciously modified data can also be replicated.

## **3. RPO and RTO – Most important DR concepts**

These two concepts are frequently asked in Azure DevOps interviews.

### **RPO – Recovery Point Objective**

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

```plaintext
Last successful backup: 10:00 AM
Failure occurs:         12:00 PM
Backup frequency:       Every 1 hour
```

If you restore the latest successful backup from 11:00 AM, you lose approximately one hour of data.

RPO = 1 hour

In simple words:

**How much data can the business afford to lose?**

### **RTO – Recovery Time Objective**

RTO defines the maximum acceptable time to restore a service after a failure.

Example:

```plaintext
Application failure: 12:00 PM
Application restored: 02:00 PM
```

RTO = 2 hours

In simple words:

**How much downtime can the business tolerate?**

### **RPO vs RTO**

[RTO and RPO in Cloud Disaster Recovery as a Service (DRaaS)](https://images.openai.com/static-rsc-4/_9rH4J3tIbQBKngQrzQWzONZ1vQboAefMUESMoeXwFXtRp08enw0OsQcKgXdzYpD4pcD44aEMnlTpmahXWA7mdjZ7N5S9Cx-Y-gI04RwEY7QY-l4uQPM8PpZH6IS9-wAGykMj5J3xG81rQyShq9AevnuVMsDc5kjrodraXFhsiU?purpose=inline)

[exabytes.my](https://www.exabytes.my/blog/rto-and-rpo-for-disaster-recovery/?utm_source=chatgpt.com)

| Requirement | Meaning                  | Example    |
| ----------- | ------------------------ | ---------- |
| RPO         | Maximum data loss        | 15 minutes |
| RTO         | Maximum service downtime | 1 hour     |

A business requiring very low RPO and RTO generally needs more sophisticated replication and failover architecture, which can increase cost and complexity.

## **4. Azure Backup – Complete overview**

Azure Backup is a native Azure service used to protect data and recover it when required.

It supports backup for workloads such as:

- Azure Virtual Machines
- Azure Files
- SQL Server running on Azure VMs
- SAP HANA running on Azure VMs
- On-premises Windows servers
- Supported Azure databases and other workloads

Azure Backup provides centralised backup management, policies, recovery points, and restore operations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



[نظرة عامة على الهندسة المعمارية - Azure Backup | Microsoft Learn](https://images.openai.com/static-rsc-4/6F_0HK5uc9JZ4siLBPKCoSWT2KhpjQIS_busEFT5Mr_95EqT-DJ88TFucJRotBPt2JFeT7oTrD5qn_1j6_Fnv99QvTHRx5DpYhe7mHp4ZmhNpG0RyNkLrzIXQH83JnqpUaAQITdZiopudbA-SLgjectOm-U_azeNpdrzY_Vy4ts?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ar-sa/azure/backup/backup-architecture?utm_source=chatgpt.com)

### **Azure Backup architecture**

```plaintext
       Production Resources
                |
      +---------+----------+
      |         |          |
     VM      Azure Files  SQL on VM
      |         |          |
      +---------+----------+
                |
                v
           Azure Backup
                |
                v
       Backup Policy Applied
                |
                v
       Recovery Services Vault
                |
                v
         Recovery Points
                |
                v
          Restore Process
```

### **Important Azure Backup components**

| Component               | Purpose                                            |
| ----------------------- | -------------------------------------------------- |
| Azure Backup            | Backup and recovery service                        |
| Recovery Services vault | Stores recovery points for supported workloads     |
| Backup vault            | Stores backup data for newer supported workloads   |
| Backup policy           | Defines schedule and retention                     |
| Recovery point          | A point-in-time backup that can be restored        |
| Azure Backup Agent      | Enables backup for supported on-premises workloads |
| Azure Monitor           | Monitoring and alerting for backup operations      |

### **Recovery Services vault vs Backup vault**

This is an important interview topic.

| Recovery Services vault                                     | Backup vault                                                                                |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Used for Azure VMs and several traditional backup workloads | Used for newer supported workloads                                                          |
| Supports SQL Server and SAP HANA on Azure VMs               | Supports workloads such as Azure Database for PostgreSQL and supported AKS backup scenarios |
| Supports Azure Files backup                                 | Supports supported Azure Blob backup scenarios                                              |
| Supports Azure Site Recovery                                | Not the vault used for Azure Site Recovery                                                  |

**Remember:** Choose the vault based on the workload's support matrix, not simply based on which vault name sounds newer.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **5. How Azure VM Backup works**

Suppose you have a production VM running a backend application.

You want to back it up every day.

The process:

1. Create a Recovery Services vault.
2. Configure backup storage redundancy.
3. Define a backup policy.
4. Select the VM to protect.
5. Enable backup.
6. Azure Backup creates recovery points according to the policy.
7. When required, restore the VM, disks, or supported files.

[5 Azure Backup and Recovery Best Practices |  NetApp](https://images.openai.com/static-rsc-4/AJ1J5CwF-EXF9pmGN5HFagubQotsegrbhj43sA2HvkJk2oKA_YVEJQh7Hxbuhcru9Ly_8F3HHp8pn4vN_1b3BCuzADhJkn2hrGhBaLESsaAhznWSClFKKVz-J0UmbcfAdn04LuUlRh6O9Zh9aF_LRaqDMPen5-3hqmY3CqcpuxU?purpose=inline)

[netapp.com](https://www.netapp.com/blog/5-considerations-before-you-backup-on-azure/?utm_source=chatgpt.com)

```plaintext
Azure VM
   |
   v
Azure Backup
   |
   v
VM Snapshot
   |
   v
Backup Data Transfer
   |
   v
Recovery Services Vault
   |
   v
Recovery Point
   |
   v
Restore VM / Disks / Files
```

Azure Backup uses snapshots and transfers backup data to the vault. It supports application-consistent backups for supported workloads, helping to recover applications in a consistent state.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **Types of VM backup consistency**

| Type                   | Meaning                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------- |
| Crash-consistent       | Similar to recovering after an unexpected power failure                                     |
| File-system-consistent | File system is in a consistent state                                                        |
| Application-consistent | Application-aware backup coordinates with supported applications to capture consistent data |

For databases and transactional applications, application-consistent backups are generally preferable where supported.

## **6. Backup policies – Schedule and retention**

A backup policy defines when backups happen and how long recovery points are retained.

Example:

```plaintext
Backup Policy: Production-VM-Policy

Daily Backup:       10:00 PM
Daily Retention:    30 Days

Weekly Backup:      Sunday
Weekly Retention:   12 Weeks

Monthly Backup:     First Sunday
Monthly Retention:  12 Months

Yearly Backup:      Annual
Yearly Retention:   5 Years
```

Illustrative policy only. Actual supported schedules and retention limits depend on the workload and policy type.

### **Short-term vs long-term retention**

- Short-term retention: Useful for accidental deletion and recent corruption.
- Long-term retention: Useful for audit, compliance, and historical recovery.

### **Important interview question**

**What happens if a VM is deleted accidentally?**

If it was protected by Azure Backup and its recovery points remain available, you can restore the VM or its disks using the Recovery Services vault.

Deleting the production VM does not necessarily delete its protected backup data.

## **7. Azure Backup storage redundancy**

Backup vaults and Recovery Services vaults have storage redundancy options, depending on the vault and workload.

For Recovery Services vaults, common choices include:

- LRS – Locally Redundant Storage
- ZRS – Zone-Redundant Storage
- GRS – Geo-Redundant Storage

| Option | Replication                                                               | Protection              |
| ------ | ------------------------------------------------------------------------- | ----------------------- |
| LRS    | Multiple copies within one physical location in a region                  | Local hardware failures |
| ZRS    | Copies across availability zones in the primary region                    | Zone failure            |
| GRS    | Primary-region copies plus asynchronous replication to a secondary region | Regional disaster       |

### **Cross Region Restore (CRR)**

For supported Recovery Services vault workloads, Cross Region Restore allows you to restore backup data into the secondary paired region.

For example:

```plaintext
Primary Region: Central India
       |
       v
Recovery Services Vault
       |
       | GRS replication
       v
Secondary Region
       |
       v
Cross Region Restore
       |
       v
Restore VM in Secondary Region
```

Important points:

- CRR is associated with GRS-enabled Recovery Services vaults.
- It allows you to restore in the paired secondary region.
- It can be used for disaster recovery exercises as well as actual regional outages.
- Workload and region support must be checked.

**Do not confuse CRR with Azure Site Recovery.** CRR restores backup data; Site Recovery replicates workloads for failover.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **8. Azure Backup security – Ransomware protection**

Backup is not useful if an attacker can delete or encrypt every recovery point.

Azure Backup provides several security capabilities.

| Feature                        | Purpose                                                           |
| ------------------------------ | ----------------------------------------------------------------- |
| Soft Delete                    | Protects deleted backup data for a retention period               |
| Enhanced Soft Delete           | Provides configurable and always-on protection options            |
| Immutable Vault                | Prevents protected recovery points from being modified or deleted |
| Multi-user Authorization (MUA) | Requires an additional approval layer for critical operations     |
| Azure RBAC                     | Controls who can perform backup and restore operations            |
| Encryption                     | Protects backup data at rest and in transit                       |

### **Soft Delete**

Imagine an attacker obtains privileged access and deletes backup data.

With soft delete enabled, deleted backup data can remain recoverable for the configured protection period.

### **Immutable Vault**

An immutable vault prevents operations that could cause the loss of protected recovery points.

You can lock immutability to make it irreversible.

### **Multi-user Authorization**

MUA adds a separate approval requirement for certain critical backup operations using Resource Guard.

This helps protect backups if an administrator's account is compromised.

These capabilities are important for ransomware-resilient backup architecture.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **9. Azure Disaster Recovery – Azure Site Recovery (ASR)**

Azure Site Recovery is Microsoft's disaster recovery service for replicating workloads and orchestrating failover and recovery.

It is especially relevant for:

- Azure VMs
- Supported on-premises VMware workloads
- Supported Hyper-V workloads
- Other supported environments and configurations

[Azure Site Recovery における Azure から Azure へのディザスター リカバリー アーキテクチャ - Azure Site Recovery | Microsoft Learn](https://images.openai.com/static-rsc-4/-Xu14FloEBgLF_RcWGbnJEfSFIr1-AuXNIn7smG45nK-Z0CAgqp1U7WDtszYc8hUonZei0kByxsmS0zbC_y-ZDiWV19TdzN55YDJVlPysKFDu3htkZCXZ8i0RG5L76SPg66wqd4jAQYuEvUgL1o-hV9u244FAtOO0DaUMTSKsKs?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/ja-jp/azure/site-recovery/azure-to-azure-architecture?utm_source=chatgpt.com)

### **ASR architecture**

Suppose your production application runs in Central India and you want disaster recovery in South India.

```plaintext
             PRIMARY REGION
              Central India
                   |
          +--------+--------+
          |                 |
       VM - Web          VM - API
          |                 |
          +--------+--------+
                   |
                   v
            Azure Site Recovery
                   |
             Replication
                   |
                   v
             SECONDARY REGION
               South India
                   |
          +--------+--------+
          |                 |
      Replica Web       Replica API
          |                 |
          +--------+--------+
                   |
             Failover
                   |
                   v
           Application Running
           in Secondary Region
```

The secondary environment is prepared through replication and recovery planning. It is not necessarily a fully running duplicate application all the time.

### **How ASR works**

1. Configure the primary and target environments.
2. Enable replication for supported VMs.
3. Initial replication copies the VM data.
4. Subsequent changes are continuously replicated.
5. Configure recovery plans and dependencies.
6. Perform test failovers.
7. During an actual disaster, initiate planned or unplanned failover.
8. Bring the application online in the target environment.
9. After the primary environment is restored, perform reprotection and failback as appropriate.

Azure Site Recovery provides replication, failover, and recovery capabilities to support business continuity.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



## **10. ASR replication – Primary vs Secondary data**

This is one of the most important concepts to understand.

Suppose your primary VM has a 100 GB disk.

```plaintext
Primary VM (Central India)
        |
        | Initial replication
        v
Secondary VM replica (South India)
        |
        | Continuous replication of changes
        v
Replica remains ready for recovery
```

### **What happens to data?**

| Stage               | Primary region              | Secondary region                              |
| ------------------- | --------------------------- | --------------------------------------------- |
| Initial replication | Original VM and disks       | Initial copy is created                       |
| Normal operation    | Application is running      | Changes are continuously replicated           |
| Disaster            | Primary becomes unavailable | Latest available replica is used for failover |
| After failover      | May be unavailable          | Application runs in secondary region          |

**Important:** Replication is not necessarily synchronous. There can be a replication lag, so the secondary copy may not contain every last write from the primary.

The actual RPO depends on workload, replication health, network conditions, and configuration.

### **What happens during failover?**

There are two common situations:

**Planned failover**

Used when the primary environment is still available, such as during planned maintenance.

- Coordinate application shutdown or quiescence.
- Synchronise outstanding changes where supported.
- Fail over to the secondary environment.
- Validate the application.

**Unplanned failover**

Used when the primary environment is unavailable.

- Initiate failover using the latest suitable recovery point.
- Start the replicated VMs in the target region.
- Reconfigure traffic and dependencies as needed.
- Validate the application.

### **What is failback?**

Failback means returning the application to the original primary environment after it has recovered.

```plaintext
Normal:
Central India  ------> South India (replication)

Disaster:
Central India  X       South India (failover)

Recovery:
South India    ------> Central India (reprotection)

Failback:
Central India becomes primary again.
```

**Interview point:** Failover moves production to the recovery environment. Failback returns production to the original environment after recovery. Reprotection prepares replication in the reverse direction.

## **11. Recovery Plans in Azure Site Recovery**

A Recovery Plan is a sequence of actions used to coordinate recovery of multiple machines.

Suppose your application has three VMs:

- Web VM
- Application VM
- Database VM

The application has dependencies. You cannot expect the frontend to work before the database is available.

A recovery plan can define groups and startup order.

[About recovery plans in Azure Site Recovery - Azure Site Recovery | Microsoft Learn](https://images.openai.com/static-rsc-4/ko1x-cSf9cWhXKmJQ8FroCsI-GcwM9N5qybN4tek_maLcVpfkiG1VtYLub_4CS4tc79XaE9v4oNWSx6iYbM2HYyPrZaQJbv5BfnR4gtiwRxsyhysGF5VNvEQgR1e2uC2_qnBovKie2zhk5OWK-02WWTTNgmQE6xJ_zAczs4bL1o?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/site-recovery/recovery-plan-overview?utm_source=chatgpt.com)

```plaintext
Recovery Plan
      |
      v
Group 1: Database VM
      |
      v
Group 2: Application VM
      |
      v
Group 3: Web VM
      |
      v
Application Validation
```

You can also add automation steps, such as:

- Run scripts.
- Configure network settings.
- Update DNS or application configuration.
- Send notifications.
- Validate application health.

The exact orchestration options depend on the recovery scenario and supported configuration.

### **Test Failover**

A test failover lets you validate your DR configuration without disrupting the production environment.

Example:

1. Select a recovery point.
2. Start a test failover.
3. Use an isolated test network.
4. Start the recovered VMs.
5. Test connectivity and application functionality.
6. Clean up the test failover.

**Best practice:** Regularly test your recovery plan. A DR architecture that has never been tested should not be considered proven.

## **12. Azure Storage redundancy – LRS, ZRS, GRS, RA-GRS, GZRS and RA-GZRS**

You have already studied these concepts in Azure Storage. They are closely related to backup and disaster recovery, but storage redundancy is not the same as a backup service.

[Azure Data Lake Store Gen2 is GA | James Serra's Blog](https://images.openai.com/static-rsc-4/2X-91Gzhnc_TEjoVsh35Hkwez5jFMoJFQxrJjX5QAASn2-uoN2aTv_HjYscpYHac6IBJQv5bF_VULAQpwHc_OicJCvNh9FediBd7_bPIEMZzACvyPmauQGvIwwfeQtUye7Gb-oXsxpaYNLsJhUB6JiDGMvyBNv-6QSPOK1nXyWw?purpose=inline)

[jamesserra.com](https://www.jamesserra.com/archive/2019/02/azure-data-lake-store-gen2-is-ga/?utm_source=chatgpt.com)

| Type    | Primary region                               | Secondary region             | Read access to secondary |
| ------- | -------------------------------------------- | ---------------------------- | ------------------------ |
| LRS     | Three synchronous copies within one location | No                           | No                       |
| ZRS     | Synchronous copies across availability zones | No                           | No                       |
| GRS     | LRS in primary region                        | Asynchronous geo-replication | No                       |
| RA-GRS  | LRS in primary region                        | Asynchronous geo-replication | Yes                      |
| GZRS    | ZRS in primary region                        | Asynchronous geo-replication | No                       |
| RA-GZRS | ZRS in primary region                        | Asynchronous geo-replication | Yes                      |

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

### **Understand the difference between GRS and RA-GRS**

**GRS:**

```plaintext
Primary Region
    |
    v
Storage Account
    |
    | Asynchronous replication
    v
Secondary Region
    |
    v
Data replicated but not directly readable
```

**RA-GRS:**

```plaintext
Primary Region
    |
    v
Storage Account
    |
    | Asynchronous replication
    v
Secondary Region
    |
    v
Read-only access available
```

### **Important: What happens during a primary-region outage?**

- GRS: Secondary data is not directly readable while the primary remains the designated primary.
- RA-GRS: Secondary data can be read using the secondary endpoint.
- Both require a storage account failover to make the secondary region the new primary for normal read/write access.

RA-GRS does not mean automatic application failover. Your application may still need to switch endpoints or use an appropriate failover design.

### **Is secondary data always exactly the same as primary data?**

No.

GRS and RA-GRS use asynchronous replication. There can be replication lag.

For example:

```plaintext
10:00 AM  Primary data updated
10:02 AM  Primary data updated again
10:03 AM  Region becomes unavailable

Secondary may contain data only up to an earlier point.
```

The exact replication lag is variable; do not assume that the secondary region always contains the latest write.

**Important interview distinction:**

- GRS = Geographic replication.
- RA-GRS = Geographic replication plus secondary read access.
- Neither is a replacement for a separate backup and retention strategy.

## **13. Azure SQL Database – Backup and DR**

Azure SQL Database has built-in backup capabilities, so you do not normally configure a VM-style Recovery Services vault for its standard automated database backups.

### **SQL Database backup types**

| Backup type            | Purpose                                 |
| ---------------------- | --------------------------------------- |
| Full backup            | Complete database backup                |
| Differential backup    | Changes since the last full backup      |
| Transaction log backup | Changes recorded in the transaction log |

Azure SQL Database manages its automated backup schedule and retention according to its service configuration.

### **Point-in-Time Restore (PITR)**

Suppose a developer accidentally executes:

```sql
DROP TABLE Customers;
```

You need to recover the database to a point before the table was deleted.

Point-in-Time Restore lets you restore a database to an earlier time within the available backup retention period.

```plaintext
10:00 AM  Database healthy
11:00 AM  Accidental deletion
12:00 PM  Issue detected

Restore database to 10:55 AM
```

The restored database is created as a separate database; you can validate it and then switch your application to it.

### **Long-Term Retention (LTR)**

LTR is used to retain database backups for longer periods, such as years, for compliance and audit requirements.

### **Geo-restore**

Geo-restore allows you to restore a database using geo-replicated backups to a server in another Azure region.

It is generally a lower-cost disaster recovery option compared with maintaining an actively replicated secondary database, but recovery can take longer and can involve data loss due to asynchronous backup replication.

### **Active Geo-Replication**

Active geo-replication maintains secondary readable databases in other regions.

It is useful when you need a more prepared secondary database and faster recovery than restoring from backup.

### **Auto-failover groups**

Auto-failover groups provide a managed failover mechanism for SQL databases across regions.

They include listener endpoints that help applications connect to the current primary after failover.

[Failover Groups Overview & Best Practices - Azure SQL Database | Microsoft Learn](https://images.openai.com/static-rsc-4/BjMlFZsTCHIAY4LY-r1duzkvsLYaxYSo1kFecjJkKoGk43hKXpI7cl_tVZkfehEarWf4VulKi4_qroDdy3HjK02BhUiawyXpwKXII0KpwMkXF7-8pYuRhj-QPrl4Qkwaxc-A8tM5ea87jnv3kb2v0OXiEhjYZYGVeQ7a7oed-6k?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/azure-sql/database/auto-failover-group-sql-db?view=azuresql-db\&utm_source=chatgpt.com)

| SQL feature            | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| PITR                   | Recover database to an earlier time                         |
| LTR                    | Retain backups for a longer duration                        |
| Geo-restore            | Restore from geo-replicated backups                         |
| Active geo-replication | Maintain readable secondary databases                       |
| Auto-failover group    | Coordinate failover across regions using listener endpoints |

Microsoft documentation: [Azure SQL Database backup and restore](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-recovery-using-backups?utm_source=chatgpt.com) and [Azure SQL Database disaster recovery guidance](https://learn.microsoft.com/azure/azure-sql/database/disaster-recovery-guidance?utm_source=chatgpt.com).

## **14. Azure Backup vs Azure Site Recovery vs Storage Replication**

This comparison is particularly important for interviews.

| Feature            | Azure Backup                             | Azure Site Recovery             | Storage Replication                     |
| ------------------ | ---------------------------------------- | ------------------------------- | --------------------------------------- |
| Primary purpose    | Data protection                          | Workload DR                     | Data redundancy                         |
| Main focus         | Recovery points                          | Replicated workloads            | Replicated storage data                 |
| Restore capability | Yes                                      | Failover and recovery           | Depends on service and failover support |
| Replication        | Backup copies                            | Continuous workload replication | Storage-level replication               |
| Typical use        | Accidental deletion, ransomware recovery | Regional or site outage         | Storage durability and availability     |
| Example            | Restore VM from yesterday's backup       | Start VM in secondary region    | GRS storage replication                 |

**Remember:**

- Azure Backup = Restore from recovery points.
- Azure Site Recovery = Replicate and fail over workloads.
- Storage redundancy = Keep data copies across locations or regions.

## **15. End-to-end Azure production DR architecture**

Consider an enterprise application hosted in Azure.

The production architecture:

- Azure Front Door
- Application Gateway
- App Service or AKS
- Azure SQL Database
- Storage Account
- Virtual Machines

You want to design a secondary region for disaster recovery.

[Architecture Considerations for High Availability within and across Azure Regions | by Jaimin Soni | Medium](https://images.openai.com/static-rsc-4/Xl72Et4aL6IAXhK2QIbTbsO0u7hsF_znzKRK7uq4LanEh1SdS3mYUYWgovzxHwq-lKeE_r4IMxkjF6MjeBWw0p-BT9jsrMUIYTkLY-P2Gh8A1smfRhRHMtidwp2mVRK6NHuzkPabtXBt8-wZSkI9aycxgMxgAvC0HN1esOGSS-U?purpose=inline)

[jaimin-soni.medium.com](https://jaimin-soni.medium.com/architecture-considerations-for-high-availability-within-and-across-azure-regions-102bc417497a?utm_source=chatgpt.com)

### **Example architecture**

**Global traffic management**

**Azure Front Door**

Routes traffic to the healthy regional endpoint

Primary

**Central India**

App Gateway

App Service / AKS

SQL Primary

Storage Primary

Production traffic

Recovery

**South India**

App Gateway

App Service / AKS

SQL Secondary

Storage Secondary

Ready for failover

Backup and workload replication are configured independently

**Azure Backup / Recovery Services Vault**

Protected recovery points and retention

### **What happens during a regional disaster?**

1. Confirm the primary region is unavailable and assess the incident.
2. Initiate failover for supported replicated workloads.
3. Make sure secondary infrastructure and dependencies are ready.
4. Promote or fail over the SQL database according to the selected DR strategy.
5. Validate storage availability and application configuration.
6. Update regional traffic routing through Azure Front Door or the appropriate traffic manager.
7. Verify application health, authentication, DNS, and connectivity.
8. Inform stakeholders that the secondary region is serving production traffic.

**Critical:** Azure Front Door does not replicate your application or database. It helps route traffic. You must independently design the regional infrastructure, database replication, storage, identity, networking, and secrets recovery.

## **16. Terraform – Azure Backup and DR resources**

For your DevOps notes, these are important Terraform resources.

| Resource                                     | Purpose                                      |
| -------------------------------------------- | -------------------------------------------- |
| `azurerm_recovery_services_vault`            | Create Recovery Services vault               |
| `azurerm_backup_policy_vm`                   | Define VM backup policy                      |
| `azurerm_backup_protected_vm`                | Protect a supported VM with Azure Backup     |
| `azurerm_site_recovery_fabric`               | Configure an ASR fabric                      |
| `azurerm_site_recovery_protection_container` | Configure a protection container             |
| `azurerm_site_recovery_replication_policy`   | Define replication policy                    |
| `azurerm_site_recovery_replicated_vm`        | Configure replicated VM                      |
| `azurerm_storage_account`                    | Create storage with redundancy configuration |

### **Example: Recovery Services vault**

```hcl
resource "azurerm_recovery_services_vault" "backup" {
  name                = "rsv-production"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  sku                 = "Standard"

  storage_mode_type = "GeoRedundant"

  soft_delete_enabled = true

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

### **Example: VM backup policy**

```hcl
resource "azurerm_backup_policy_vm" "daily" {
  name                = "production-daily-backup"
  resource_group_name = azurerm_resource_group.rg.name
  recovery_vault_name = azurerm_recovery_services_vault.backup.name

  timezone = "UTC"

  backup {
    frequency = "Daily"
    time      = "22:00"
  }

  retention_daily {
    count = 30
  }

  retention_weekly {
    count    = 12
    weekdays = ["Sunday"]
  }
}
```

### **Important Terraform considerations**

- Use the correct vault region and supported workload combination.
- Configure storage redundancy before protecting workloads where possible.
- Check the provider's current schema and workload-specific requirements.
- Do not assume all Azure Backup and Site Recovery operations are supported by a single Terraform resource.
- Protect Terraform state because it may contain sensitive infrastructure details.
- Test restoration separately from Terraform deployment.

Official provider reference: [Terraform – Recovery Services Vault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/recovery_services_vault?utm_source=chatgpt.com).

## **17. Azure Backup and DR – Production best practices**

For an enterprise production environment, follow these practices:

### **Backup best practices**

1. Define backup policies according to business RPO and retention requirements.
2. Enable soft delete and immutable backup protection where appropriate.
3. Use Multi-user Authorization for critical backup operations.
4. Separate backup administration from production administration.
5. Configure appropriate vault redundancy.
6. Monitor backup job failures.
7. Regularly test VM, disk, file, and database restoration.
8. Keep long-term backups according to compliance requirements.

### **Disaster Recovery best practices**

1. Define primary and secondary regions.
2. Identify application dependencies.
3. Configure replication for critical workloads.
4. Define recovery plans and startup sequences.
5. Configure network connectivity in the secondary region.
6. Prepare DNS and traffic-routing changes.
7. Test failover and failback.
8. Document recovery procedures and assign responsibilities.
9. Validate RTO and RPO through actual recovery exercises.

### **The 3-2-1 backup principle**

A useful general backup strategy:

- 3 copies of important data.
- 2 different storage types or locations.
- 1 copy off-site or isolated from the primary environment.

For cloud systems, also consider immutable backups and separate administrative boundaries.

## **18. Interview questions and answers**

**Q1. What is the difference between Backup and DR?**

Backup protects data and enables recovery from previous recovery points. DR restores application services after a major outage.

**Q2. What is RPO?**

Recovery Point Objective is the maximum acceptable amount of data loss measured in time.

**Q3. What is RTO?**

Recovery Time Objective is the maximum acceptable time to restore a service.

**Q4. What is Azure Backup?**

Azure Backup is a managed Azure service used to protect workloads and recover data using backup recovery points.

**Q5. What is Azure Site Recovery?**

ASR is a disaster recovery service that provides continuous replication, failover, and recovery of supported workloads.

**Q6. What is a Recovery Services vault?**

It is an Azure resource that stores recovery points and manages backup operations for supported workloads.

**Q7. What is a Backup vault?**

It is a vault used to manage backup data for newer supported Azure workloads.

**Q8. What is Cross Region Restore?**

It allows supported Azure Backup workloads to be restored in a secondary paired region when the Recovery Services vault is configured appropriately.

**Q9. What is the difference between GRS and RA-GRS?**

GRS asynchronously replicates data to a secondary region without direct secondary read access. RA-GRS additionally permits read access to the secondary endpoint.

**Q10. Is GRS a backup?**

No. GRS is storage-level geographic redundancy. It does not provide the same independent recovery-point history and protection as Azure Backup.

**Q11. What is failover?**

Failover is the process of switching an application or workload to a recovery environment.

**Q12. What is failback?**

Failback returns the workload to its original production environment after recovery.

**Q13. What is a Recovery Plan in ASR?**

A Recovery Plan orchestrates the recovery of multiple machines in a defined sequence, with supported automation and validation steps.

**Q14. What is a test failover?**

It validates the DR setup in an isolated test environment without interrupting production.

**Q15. What is Point-in-Time Restore?**

PITR restores a supported database to an earlier time using available automated backups.

**Q16. What is an Azure SQL failover group?**

It provides managed cross-region failover for supported Azure SQL databases and listener endpoints for application connectivity.

**Q17. Does Azure Backup automatically provide regional DR for every VM?**

No. Backup provides recovery points. You must configure an appropriate cross-region restore or another DR solution according to your requirements.

**Q18. Does ASR replace Azure Backup?**

No. ASR replicates workloads for recovery, while Azure Backup maintains recovery points for data protection.

**Q19. What happens if ransomware encrypts production data?**

Replication might also replicate the encrypted data. Recover from a clean, suitable backup recovery point, using appropriate backup security controls.

**Q20. How would you design DR for a production application?**

I would first define RPO and RTO, identify application dependencies, choose an appropriate secondary region, configure workload replication and database DR, implement traffic routing, protect recovery points using Azure Backup, and regularly test failover and failback.

## **19. Practical hands-on project**



Recommended lab

&#x20;Build a complete backup and disaster recovery environment.



### **Lab architecture**

```plaintext
Resource Group
    |
    +---- Primary VM
    |
    +---- Recovery Services Vault
    |          |
    |          +---- Backup Policy
    |          +---- VM Backup
    |          +---- Recovery Points
    |
    +---- Azure Site Recovery
               |
               +---- Replication
               +---- Recovery Plan
               +---- Test Failover
               +---- Actual Failover
```

### **Practical checklist**

- Create a Resource Group.
- Create a Windows or Linux VM.
- Create a Recovery Services vault.
- Configure backup storage redundancy.
- Create a daily backup policy.
- Enable VM backup.
- Run an on-demand backup.
- Check recovery points.
- Delete a test file and restore it.
- Restore a VM or its disks in a test environment.
- Configure Azure Site Recovery for a supported VM scenario.
- Configure a recovery plan.
- Perform a test failover.
- Validate application connectivity.
- Clean up the test failover.
- Document the RPO and RTO achieved.

Note: Cross-region ASR and some recovery features require specific VM, region, networking, and subscription configurations. Check the support matrix before starting the lab.

## **20. Quick revision cheat sheet**

| Azure concept           | Remember                                           |
| ----------------------- | -------------------------------------------------- |
| Azure Backup            | Protect and restore data                           |
| Azure Site Recovery     | Replicate and recover workloads                    |
| Recovery Services vault | Backup vault for supported traditional workloads   |
| Backup vault            | Backup vault for newer supported workloads         |
| RPO                     | Maximum acceptable data loss                       |
| RTO                     | Maximum acceptable downtime                        |
| Recovery point          | Point-in-time backup                               |
| Backup policy           | Schedule and retention                             |
| CRR                     | Restore backup data in secondary region            |
| Failover                | Switch to recovery environment                     |
| Failback                | Return to original environment                     |
| Test failover           | Validate DR without disrupting production          |
| GRS                     | Geographic replication                             |
| RA-GRS                  | Geographic replication + secondary read access     |
| GZRS                    | Zone redundancy + geographic replication           |
| PITR                    | Restore database to an earlier time                |
| LTR                     | Long-term database backup retention                |
| Immutable vault         | Protect recovery points from modification/deletion |

## **21. Official Microsoft documentation**

Keep these links in your DevOps learning repository.

**Azure Backup**

[Azure Backup overview](https://learn.microsoft.com/en-in/azure/backup/backup-overview?utm_source=chatgpt.com)[Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-recovery-services-vault-overview?utm_source=chatgpt.com)[Backup vault overview](https://learn.microsoft.com/azure/backup/backup-vault-overview?utm_source=chatgpt.com)[Create and configure Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-create-rs-vault?utm_source=chatgpt.com)[Immutable vault for Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept?tabs=recovery-services-vault\&utm_source=chatgpt.com)

**Disaster Recovery**

[Azure Site Recovery overview](https://learn.microsoft.com/azure/site-recovery/site-recovery-overview?utm_source=chatgpt.com)[Enable Azure VM replication](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-enable-replication?utm_source=chatgpt.com)

**Storage and Database DR**

[Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)[Azure SQL Database backup and restore](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-recovery-using-backups?utm_source=chatgpt.com)[Azure SQL Database DR guidance](https://learn.microsoft.com/azure/azure-sql/database/disaster-recovery-guidance?utm_source=chatgpt.com)

## **22. What should you learn next?**

I recommend this sequence for your Azure infrastructure and DevOps interview preparation:

1. Azure Backup – hands-on VM backup and restore.
2. Azure Site Recovery – replication, failover and failback.
3. Azure Storage redundancy – LRS, ZRS, GRS, RA-GRS, GZRS.
4. Azure SQL DR – PITR, geo-replication and failover groups.
5. End-to-end multi-region Azure architecture.

**The most important interview concept to master:** If an interviewer asks you to design a production DR solution, explain RPO/RTO first, then backup, replication, secondary-region infrastructure, traffic routing, failover, and failback.