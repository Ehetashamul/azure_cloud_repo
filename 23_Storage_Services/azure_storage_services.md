# **Azure Storage Services – Complete Notes (Basic to Advanced)**

Azure Storage is one of the most important topics for Azure Cloud and DevOps interviews. It is used to store application files, images, videos, backups, VM disks, logs, shared files, and large-scale analytics data.

This note covers the topic from fundamentals to production architecture, including Terraform, Azure CLI, security, networking, redundancy, lifecycle management, troubleshooting, and interview questions.

## **1. What is Azure Storage?**

Azure Storage is Microsoft's cloud storage platform. It provides scalable, durable, highly available, and secure storage services.

You can access Azure Storage using:

- Azure Portal
- Azure CLI
- Azure PowerShell
- REST APIs
- SDKs such as Python, .NET, Java
- Azure Storage Explorer
- AzCopy

Azure Storage supports HTTP and HTTPS-based access to its data services.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **2. Azure Storage services overview**

[Azure Storage Options: Object, File, Table, Queue, and More | Amit kumar posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/qge4xJFUtGl8byOEuIhRFt2JoNzT3ZRT4MOiTrgjK3DSSAf3WkiqbHaxe8F9G1cU9OcvAT9m42neI2fQZN_7huk16fINjrKgXzhChRCUUi-JYnKbVwS3KoZ0TJ5JW6xK8iZLlMwJd6HpJLWPwVHmaSifJtpIs2c6Xh351S4qhtI?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/amit-kumar-b53a5880_azure-cloudcomputing-devops-activity-7441931867806724096-K0Fs?utm_source=chatgpt.com)

Azure provides several storage services.

| Service                | Storage type                    | Main purpose                       |
| ---------------------- | ------------------------------- | ---------------------------------- |
| Blob Storage           | Object                          | Files, images, videos, backups     |
| Azure Files            | File                            | Shared network file storage        |
| Queue Storage          | Message queue                   | Asynchronous communication         |
| Table Storage          | NoSQL key-value                 | Structured, schemaless data        |
| Managed Disks          | Block                           | VM operating system and data disks |
| Data Lake Storage Gen2 | Object + hierarchical namespace | Big data and analytics             |
| Azure Elastic SAN      | Block storage                   | Enterprise shared block storage    |
| Azure NetApp Files     | Enterprise file                 | High-performance file workloads    |

**Remember these four core services:**

- Blob = Objects/files.
- Files = Shared folders.
- Queue = Messages.
- Table = NoSQL key-value data.

Microsoft's standard General Purpose v2 storage account supports Blob, Files, Queue, and Table services.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



## **3. What is a Storage Account?**

A Storage Account is the top-level Azure resource that provides a namespace and access endpoints for Azure Storage data.

Think of it as a container for your storage services.

### **Storage Account hierarchy**

**Azure Subscription**

**Resource Group**

**Storage Account**

mystorageaccount001

**Blob Containers**

Images, documents

**File Shares**

Shared folders

**Queues**

Messages

**Tables**

NoSQL entities

### **Example storage account endpoints**

Suppose your storage account name is:

`mystorageaccount001`

Its service endpoints look like:

```plaintext
Blob:
https://mystorageaccount001.blob.core.windows.net

File:
https://mystorageaccount001.file.core.windows.net

Queue:
https://mystorageaccount001.queue.core.windows.net

Table:
https://mystorageaccount001.table.core.windows.net
```

Each storage account has its own unique namespace.

### **Naming rules**

Storage account names:

- Must be globally unique.
- Must contain 3–24 characters.
- Can contain lowercase letters and numbers.
- Cannot contain hyphens or uppercase letters.

Example:

```plaintext
prodappstorage001
devopstfstate001
companybackup001
```

### **Types of storage accounts**

The most common account type is:

**Standard General-purpose v2 (GPv2)**

It supports:

- Blob Storage.
- Azure Files.
- Queue Storage.
- Table Storage.
- Data Lake Storage Gen2 capabilities when enabled.

Other specialized account types support specific performance and workload requirements.

For most general storage scenarios, GPv2 is the recommended starting point.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



Documentation: [Azure Storage Account overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview?toc=%2Fazure%2Fstorage%2Ffiles%2Ftoc.json\&utm_source=chatgpt.com).

## **4. Azure Blob Storage**

Very important

Blob stands for Binary Large Object.

Azure Blob Storage is designed to store large amounts of unstructured data.

Examples:

- Images.
- Videos.
- PDF files.
- Documents.
- Application logs.
- Backups.
- Static website content.
- Data files for analytics.

### **Blob Storage hierarchy**

```plaintext
Storage Account
      |
      +---- Container: images
      |          |
      |          +---- photo1.jpg
      |          +---- photo2.png
      |
      +---- Container: documents
      |          |
      |          +---- invoice.pdf
      |          +---- report.docx
      |
      +---- Container: backups
                 |
                 +---- backup1.zip
```

### **Three types of blobs**

| Blob type   | Purpose                         | Example                         |
| ----------- | ------------------------------- | ------------------------------- |
| Block Blob  | General-purpose object storage  | Images, PDFs, backups           |
| Append Blob | Optimized for append operations | Logs                            |
| Page Blob   | Random read/write access        | VHDs and disk-related workloads |

**Important:** Managed disks are the normal service for VM disks. You generally don't create a page blob manually to provision a VM disk.

### **Blob Storage access tiers**

Access tiers help optimize storage costs according to how frequently data is accessed.

## **Blob access tiers**

**Hot**

Frequent access

Frequently accessed application data, images, and active files.

**Cool**

Infrequent access

Data expected to be accessed less frequently, generally retained for at least 30 days.

**Cold**

Rare access

Data accessed very rarely, generally retained for at least 90 days.

**Archive**

Offline storage

Long-term retention. Data must be rehydrated before normal reading, which can take hours.

### **Important comparison**

| Feature                       | Hot      | Cool       | Cold        | Archive                           |
| ----------------------------- | -------- | ---------- | ----------- | --------------------------------- |
| Access frequency              | Frequent | Infrequent | Rare        | Very rare                         |
| Storage cost                  | Higher   | Lower      | Lower still | Lowest                            |
| Access cost                   | Lower    | Higher     | Higher      | Rehydration and retrieval charges |
| Minimum recommended retention | None     | 30 days    | 90 days     | 180 days                          |
| Online access                 | Yes      | Yes        | Yes         | No, offline                       |

These are general tier characteristics; actual availability, supported redundancy, and charges depend on the account and workload configuration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



**Interview question: Why would you use the Archive tier?**

For long-term retention of data that must be preserved but is rarely accessed, such as historical compliance records or old backups.

## **5. Blob lifecycle management**

Lifecycle management automatically moves or deletes blobs based on rules.

For example:

```plaintext
New file uploaded
       |
       v
     HOT
       |
       | After 30 days
       v
     COOL
       |
       | After 90 days
       v
     COLD
       |
       | After 180 days
       v
    ARCHIVE
       |
       | After retention period
       v
     DELETE
```

This helps reduce storage costs without requiring manual movement of files.

### **Example production scenario**

Your application stores customer invoices.

- First 30 days: Hot tier.
- After 30 days: Cool tier.
- After 90 days: Cold tier.
- After 365 days: Archive tier.
- After the legal retention period: Delete, if permitted by policy.

The actual policy must account for retention requirements, minimum tier durations, and rehydration costs.

### **Lifecycle management policy example**

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "move-old-files",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 180
            },
            "delete": {
              "daysAfterModificationGreaterThan": 730
            }
          }
        }
      }
    }
  ]
}
```

This is an illustrative lifecycle rule. Test the policy carefully before applying it to production data.

Documentation: [Azure Blob lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview?utm_source=chatgpt.com).

## **6. Azure Files**

Important for migration and infrastructure interviews

Azure Files provides fully managed cloud-based file shares.

Think of it as a network file server hosted in Azure.

You can mount the same file share from multiple machines.

### **Example**

Suppose you have three Azure VMs:

```plaintext
       Azure File Share
       Shared Documents
              |
       +------+------+
       |      |      |
      VM1    VM2    VM3
       |      |      |
       +------+------+
         Shared files
```

All three VMs can access the shared files, subject to configured permissions.

### **Protocols supported**

| Protocol | Usage                                                |
| -------- | ---------------------------------------------------- |
| SMB      | Commonly used by Windows and supported Linux clients |
| NFS      | Commonly used by Linux/Unix workloads                |
| REST API | Programmatic file access                             |

SMB and NFS support depends on the Azure Files share type and configuration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



### **Azure Files use cases**

- Replacing on-premises file servers.
- Shared application files.
- User home directories.
- Shared configuration files.
- Lift-and-shift migration.
- Persistent shared files for multiple VMs.

### **Azure Files vs Blob Storage**

| Feature                | Azure Files                   | Blob Storage                        |
| ---------------------- | ----------------------------- | ----------------------------------- |
| Storage model          | File share                    | Object storage                      |
| Structure              | Directories and files         | Containers and blobs                |
| Access                 | SMB, NFS, REST                | REST, SDK, HTTP(S)                  |
| Mount as network drive | Yes, supported configurations | Not as a traditional SMB file share |
| Best for               | Shared folders                | Documents, images, videos, backups  |

**Interview question: When would you use Azure Files instead of Blob Storage?**

When an existing application expects a shared file system and uses file-system operations such as opening, reading, writing, and updating files through SMB or NFS.

### **Azure File Sync**

Azure File Sync allows you to centralize file shares in Azure while keeping frequently accessed data cached on Windows Server machines on-premises.

Example:

```plaintext
On-premises Windows File Server
             |
             | Azure File Sync
             |
             v
       Azure File Share
             |
       Cloud storage
```

It is useful for hybrid file-server migrations and distributed offices.

Documentation: [Azure Files overview](https://learn.microsoft.com/azure/storage/files/storage-files-introduction?utm_source=chatgpt.com).

## **7. Azure Queue Storage**

Azure Queue Storage is used for asynchronous messaging between application components.

It helps decouple services so that one component does not need to wait for another component to finish processing.

### **Real-world example**

An e-commerce application allows users to upload images.

Without a queue:

```plaintext
User uploads image
       |
       v
Application processes image
       |
       v
Creates thumbnail
       |
       v
Returns response
```

The user may have to wait for image processing.

With a queue:

```plaintext
User uploads image
       |
       v
Application stores image in Blob
       |
       v
Message sent to Queue
       |
       v
Application returns response
       |
       v
Azure Function reads queue message
       |
       v
Creates thumbnail
```

Key DevOps concept

This is called asynchronous processing.

### **Queue Storage terminology**

| Term               | Meaning                                                                |
| ------------------ | ---------------------------------------------------------------------- |
| Storage Account    | Account containing the queue                                           |
| Queue              | Collection of messages                                                 |
| Message            | Individual work item                                                   |
| Producer           | Application sending messages                                           |
| Consumer           | Application processing messages                                        |
| Visibility timeout | Period during which a retrieved message is hidden from other consumers |
| Dequeue count      | Number of times a message has been retrieved                           |

Azure Queue Storage supports messages up to 64 KB and can hold millions of messages.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **Queue Storage vs Service Bus**

| Feature              | Storage Queue                 | Service Bus                                  |
| -------------------- | ----------------------------- | -------------------------------------------- |
| Main purpose         | Simple asynchronous messaging | Enterprise messaging                         |
| Message size         | Up to 64 KB                   | Larger limits depending on tier and protocol |
| Sessions             | No native sessions            | Supported                                    |
| Topics/subscriptions | No                            | Yes                                          |
| Duplicate detection  | No built-in equivalent        | Supported                                    |
| Dead-letter queue    | No native DLQ                 | Supported                                    |
| Complexity           | Simpler                       | More advanced                                |

**When to use which?**

- Storage Queue: simple background task processing.
- Service Bus: enterprise messaging, ordering/session requirements, topics, subscriptions, and dead-letter handling.

Documentation: [Azure Queue Storage](https://learn.microsoft.com/azure/storage/queues/storage-queues-introduction?utm_source=chatgpt.com).

## **8. Azure Table Storage**

Azure Table Storage is a NoSQL key-attribute store for structured, schemaless data.

It is useful when you need simple key-based access without relational database features.

Example:

```plaintext
Storage Account
      |
      v
Table: Employees
      |
      +-- PartitionKey: IT
      |       |
      |       +-- RowKey: 101
      |       +-- RowKey: 102
      |
      +-- PartitionKey: HR
              |
              +-- RowKey: 201
```

### **Important concepts**

| Concept      | Explanation                                      |
| ------------ | ------------------------------------------------ |
| Table        | Collection of entities                           |
| Entity       | Individual record                                |
| PartitionKey | Groups related entities                          |
| RowKey       | Uniquely identifies an entity within a partition |
| Properties   | Attributes stored in an entity                   |

### **Table Storage vs Cosmos DB for Table**

Azure Cosmos DB for Table offers a higher-performance, globally distributed table API with additional capabilities.

Choose based on performance, distribution, consistency, and cost requirements rather than assuming both services are identical.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



Documentation: [Azure Table Storage overview](https://learn.microsoft.com/azure/storage/tables/table-storage-overview?utm_source=chatgpt.com).

## **9. Azure Managed Disks**

Important for VM and AKS architecture

Azure Managed Disks provide block-level storage for Azure Virtual Machines.

Think of them as virtual hard disks attached to VMs.

### **Types of managed disks**

| Disk type      | Typical usage                                                     |
| -------------- | ----------------------------------------------------------------- |
| Ultra Disk     | Very high-performance workloads                                   |
| Premium SSD v2 | High-performance workloads requiring flexible IOPS and throughput |
| Premium SSD    | Production workloads requiring high performance                   |
| Standard SSD   | Cost-effective general workloads                                  |
| Standard HDD   | Lower-cost workloads with less demanding performance needs        |

Exact availability depends on region, VM size, and workload configuration.

### **VM disk architecture**

**Azure Virtual Machine**

**OS Disk**

Operating system

**Data Disk**

Application data

**Temporary Disk**

Local temporary storage; data may be lost during VM lifecycle events

### **OS Disk**

Contains:

- Operating system.
- System files.
- Boot information.

### **Data Disk**

Contains:

- Application data.
- Database files.
- Application logs.
- Additional storage volumes.

### **Temporary Disk**

Provides temporary storage for workloads.

**Important interview point:** Do not store important persistent application data on the VM temporary disk.

### **Managed Disk vs Blob Storage**

| Feature      | Managed Disk                        | Blob Storage       |
| ------------ | ----------------------------------- | ------------------ |
| Storage type | Block                               | Object             |
| Primary use  | VM disks                            | Files and objects  |
| Access       | Attached to VM                      | REST, SDK, HTTP(S) |
| File system  | Can be formatted with a file system | Object-based       |
| Example      | Windows D: drive                    | Uploaded PDF       |

Documentation: [Azure Managed Disks overview](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview?utm_source=chatgpt.com).

## **10. Azure Data Lake Storage Gen2**

Azure Data Lake Storage Gen2 is built on Azure Blob Storage and provides hierarchical namespace capabilities for analytics workloads.

It is designed for:

- Big data processing.
- Data engineering.
- Data lakes.
- Machine learning datasets.
- Large-scale analytics.

### **Why use Data Lake?**

Imagine your company collects:

- Application logs.
- Customer activity.
- IoT sensor readings.
- Transaction history.
- Business reports.

These datasets can be stored in a data lake and processed by analytics services.

### **Architecture**

```plaintext
Data Sources
     |
     v
Data Ingestion
     |
     v
Azure Data Lake Storage Gen2
     |
     +---- Raw Data
     |
     +---- Processed Data
     |
     +---- Curated Data
     |
     v
Azure Databricks / Synapse / Fabric
     |
     v
Reports and Analytics
```

### **Hierarchical namespace**

Unlike a flat object namespace, hierarchical namespace supports directory and file semantics.

Example:

```plaintext
storageaccount/
    datalake/
        raw/
            sales/
            customer/
        processed/
            sales/
        curated/
            reports/
```

It is useful for organizing large datasets and managing access through directory and file ACLs.

**Interview question: Is Data Lake Storage Gen2 a completely separate storage engine from Blob Storage?**

No. It builds on Blob Storage and adds hierarchical namespace functionality for analytics and file-system-style operations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1



Documentation: [Azure Data Lake Storage Gen2 introduction](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction?utm_source=chatgpt.com).

## **11. Azure Storage redundancy**

Very important interview topic

Azure Storage redundancy maintains multiple copies of your data to protect against hardware failures, zone failures, or regional disasters.

There are six commonly discussed redundancy configurations.

| Option  | Full form                              | Replication                           |
| ------- | -------------------------------------- | ------------------------------------- |
| LRS     | Locally Redundant Storage              | Within one datacenter                 |
| ZRS     | Zone-Redundant Storage                 | Across availability zones             |
| GRS     | Geo-Redundant Storage                  | Local copies plus secondary region    |
| RA-GRS  | Read-Access Geo-Redundant Storage      | GRS plus secondary read access        |
| GZRS    | Geo-Zone-Redundant Storage             | Zone redundancy plus secondary region |
| RA-GZRS | Read-Access Geo-Zone-Redundant Storage | GZRS plus secondary read access       |

### **A. LRS – Locally Redundant Storage**

[Locally Redundant Storage (LRS)](https://images.openai.com/static-rsc-4/1BxCR0zO_qW89wLxppmnoV2GZwj4TPlWnfxcehCGN9HSm9y_arAmKnygXNiedbK3AXczKiPA1Esr4IvRdqdNbDS7piltG5WqC5uhpAl-w3jhdhOiJT7mbHGknToExRopE92OhKU7SUq1YHVxIAo1aq-sS_YMJHoitImElyU5grI?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/locally-redundant-storage-lrs-vikas-kale-mc7af?utm_source=chatgpt.com)

- Maintains three synchronous copies in a single physical location.
- Protects against individual hardware failures.
- Does not protect against the loss of the entire datacenter.

### **B. ZRS – Zone-Redundant Storage**

[Redundância de Armazenamento de Dados no Azure (Storage)](https://images.openai.com/static-rsc-4/m2hAOT1NSDZ1UFzDW1b3zW1FWYrP3_-LRE99dIvHzl2Wq3bYqMB5i-LQjGEJN4M7WsexGFavePlWxrGH9Xbz0B3Z0YUdDkeLbNG2HoNM-hAcTh9U6ghLFIMNvMmxpmQemKw2ouEedQNiYQFDwSjGXpkNJrlx-nP98SvfrFX-6I8?purpose=inline)

[pt.linkedin.com](https://pt.linkedin.com/pulse/redund%C3%A2ncia-de-armazenamento-dados-azure-storage-marcio-nardi-pera?utm_source=chatgpt.com)

- Maintains synchronous copies across availability zones in a region.
- Protects against the failure of an individual availability zone.
- Does not provide geo-redundancy to another region.

### **C. GRS – Geo-Redundant Storage**

[How Azure Storage account customer-managed unplanned failover works - Azure Storage | Microsoft Learn](https://images.openai.com/static-rsc-4/5PaGARau_nMaDtrWRSljExvpySgtRm8f1rxtwXl9b23uOwoaHN826RbY6MuH3XTbQK_6C9EBKEek4GC3Dy3KPpvHGZPhDsiT3vtRMz79BOyLyNWCohCQMWoU5aMWDR3IT9-tKNA-h9R2PquLwLDqLOo9T3Wqb6bQYI41fyyEXwM?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/th-th/azure/storage/common/storage-failover-customer-managed-unplanned?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json\&utm_source=chatgpt.com)

- Maintains three copies in the primary region using LRS.
- Asynchronously replicates data to a secondary region.
- Maintains three copies in the secondary region.
- Protects against regional disasters, subject to replication lag and failover.

### **D. RA-GRS – Read-Access Geo-Redundant Storage**

- Provides GRS replication.
- Allows read access to the secondary region.
- Does not automatically make the secondary region the primary.

### **E. GZRS – Geo-Zone-Redundant Storage**

- Uses ZRS in the primary region.
- Asynchronously replicates data to a secondary region.
- Maintains local redundancy in the secondary region.

### **F. RA-GZRS**

- Provides GZRS replication.
- Allows read access to the secondary region.

### **Redundancy comparison**

| Feature               | LRS | ZRS | GRS             | RA-GRS          | GZRS            | RA-GZRS         |
| --------------------- | --- | --- | --------------- | --------------- | --------------- | --------------- |
| Three copies          | Yes | Yes | Yes + secondary | Yes + secondary | Yes + secondary | Yes + secondary |
| Multiple zones        | No  | Yes | No              | No              | Yes             | Yes             |
| Secondary region      | No  | No  | Yes             | Yes             | Yes             | Yes             |
| Secondary read access | No  | No  | No              | Yes             | No              | Yes             |
| Regional protection   | No  | No  | Yes             | Yes             | Yes             | Yes             |

**Important:** GRS and GZRS replication to the secondary region is asynchronous. A regional failover can therefore result in some data loss depending on the replication lag.

Also, secondary read access is different from failover. RA-GRS and RA-GZRS allow reading the secondary copy, but they do not automatically redirect your application to it.

The exact redundancy options depend on the storage service, account type, and region.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+2



## **12. Azure Storage security**

Storage accounts often contain sensitive business information, backups, application files, and infrastructure state files. Security is therefore critical.

### **A. Authentication and authorization**

Azure Storage supports different ways to authorize access.

| Method              | Description                               |
| ------------------- | ----------------------------------------- |
| Microsoft Entra ID  | Identity-based authentication             |
| Azure RBAC          | Controls what an identity can do          |
| Managed Identity    | Passwordless identity for Azure workloads |
| SAS token           | Time-limited delegated access             |
| Storage account key | Account-level shared secret               |

Microsoft recommends Microsoft Entra ID with Azure RBAC where supported.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **B. Storage account access keys**

A storage account normally has two access keys:

```plaintext
Storage Account
     |
     +---- Key1
     |
     +---- Key2
```

These keys provide broad access to storage services, depending on the account configuration.

Why two keys?

They allow key rotation without necessarily interrupting applications:

1. Application uses Key1.
2. Regenerate Key2.
3. Update applications to use Key2.
4. Regenerate Key1 when safe.

**Best practice:** Prefer identity-based authentication over account keys wherever supported.

### **C. SAS – Shared Access Signature**

A SAS token grants limited access to storage resources.

You can control:

- Which resource can be accessed.
- Allowed permissions.
- Start and expiry time.
- Allowed protocols.
- Optional IP restrictions.

Example:

```plaintext
https://storage.blob.core.windows.net/images/photo.jpg
?sv=...
&sp=r
&se=...
&sig=...
```

In this example, `sp=r` represents read permission.

Three SAS types to know:

| Type                | Description                                               |
| ------------------- | --------------------------------------------------------- |
| User delegation SAS | Signed using Microsoft Entra credentials for Blob Storage |
| Service SAS         | Signed using a storage account key                        |
| Account SAS         | Grants delegated access to multiple storage services      |

**Interview question: Why use SAS instead of sharing the storage account key?**

SAS provides more granular, time-limited access rather than exposing a broadly privileged account key.

### **D. Encryption at rest**

Azure Storage automatically encrypts stored data at rest.

You can use:

- Microsoft-managed keys.
- Customer-managed keys through Azure Key Vault.

### **E. Encryption in transit**

Use HTTPS to protect data transferred between applications and Azure Storage.

### **F. Soft delete and versioning**

These features help recover from accidental deletion or modification.

| Feature               | Purpose                                                             |
| --------------------- | ------------------------------------------------------------------- |
| Blob soft delete      | Recover deleted blobs                                               |
| Container soft delete | Recover deleted containers                                          |
| Blob versioning       | Retain previous versions of blobs                                   |
| Point-in-time restore | Restore block blob data to an earlier state within supported limits |
| Immutable storage     | Protect data from modification or deletion for a retention period   |

**Important:** Soft delete, versioning, and immutable storage are different protection mechanisms. They are not interchangeable and should be configured according to recovery and compliance requirements.

Documentation:

- [Azure Storage security guide](https://learn.microsoft.com/azure/storage/common/storage-security-guide?utm_source=chatgpt.com)
- [Blob soft delete](https://learn.microsoft.com/azure/storage/blobs/soft-delete-blob-overview?utm_source=chatgpt.com)
- [Blob versioning](https://learn.microsoft.com/azure/storage/blobs/versioning-overview?utm_source=chatgpt.com)

## **13. Azure Storage networking**

Storage accounts can be accessed through public endpoints or private connectivity.

### **Public endpoint**

```plaintext
Application / User
        |
        v
Internet
        |
        v
Storage Account Public Endpoint
        |
        v
Blob / Files / Queue / Table
```

Access can be restricted through storage firewall and network rules.

### **Private Endpoint**

Important for production

A Private Endpoint provides a private IP address in your VNet for a supported Azure Storage service.

```plaintext
              Azure VNet
     +---------------------------+
     |                           |
     |    Application Subnet     |
     |          |                |
     |          v                |
     |    Private Endpoint       |
     |     10.0.2.5              |
     |          |                |
     +----------|----------------+
                |
                v
          Azure Private Link
                |
                v
          Storage Account
```

Benefits:

- Private IP connectivity.
- Reduced exposure to public networks.
- VNet-based access control.
- Integration with private DNS.

### **Storage Private Endpoint subresources**

A storage account has separate service endpoints for its data services.

| Service                | Private Endpoint subresource |
| ---------------------- | ---------------------------- |
| Blob                   | `blob`                       |
| Data Lake Storage Gen2 | `dfs`                        |
| Azure Files            | `file`                       |
| Queue                  | `queue`                      |
| Table                  | `table`                      |

For Data Lake Storage Gen2, applications often need both `dfs` and `blob` private endpoints because different operations can use the respective endpoints.

### **Private DNS zones**

Common zones:

| Service   | Private DNS zone                     |
| --------- | ------------------------------------ |
| Blob      | `privatelink.blob.core.windows.net`  |
| Files     | `privatelink.file.core.windows.net`  |
| Queue     | `privatelink.queue.core.windows.net` |
| Table     | `privatelink.table.core.windows.net` |
| Data Lake | `privatelink.dfs.core.windows.net`   |

### **Important interview scenario**

**Question:** I have created a Private Endpoint for Blob Storage, but my application cannot access it. What will you check?

Answer:

1. Private Endpoint connection status.
2. Private DNS zone configuration.
3. VNet link.
4. DNS resolution from the application environment.
5. NSG and UDR rules.
6. Storage firewall configuration.
7. Whether the application is using the correct storage hostname.
8. Whether its identity has the required data-plane RBAC role.

Remember: Creating a Private Endpoint does not automatically disable the storage account's public network access. You must configure that separately after validating private connectivity.

Documentation: [Private Endpoints for Azure Storage](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints?utm_source=chatgpt.com).

## **14. Azure Storage disaster recovery and data protection**

Storage redundancy and backup are related, but they are not the same.

### **Redundancy vs backup**

| Redundancy                                   | Backup                                               |
| -------------------------------------------- | ---------------------------------------------------- |
| Maintains copies of data                     | Maintains recoverable historical data                |
| Helps protect against infrastructure failure | Helps recover deleted or corrupted data              |
| Replication may copy unwanted changes        | Backup provides recovery points                      |
| Does not replace backup                      | Does not necessarily provide continuous availability |

### **Example scenario**

Suppose your production application stores customer files in Blob Storage.

An employee accidentally deletes a container.

What would help?

- Container soft delete, if enabled.
- Blob soft delete, if enabled.
- Versioning, for previous blob versions.
- A separate backup solution where required.

GRS alone is not a substitute for these protections because deletion or unwanted modifications can also be replicated.

### **Azure Storage protection checklist**

- Select suitable redundancy.
- Enable blob soft delete.
- Enable container soft delete.
- Enable versioning where appropriate.
- Configure lifecycle management.
- Consider immutable storage for compliance.
- Configure Azure Backup where supported and required.
- Test restore operations.
- Document recovery procedures.

## **15. Azure Storage monitoring and cost optimization**

### **Monitoring**

Use Azure Monitor to monitor storage account health and performance.

Important metrics:

| Metric                 | Meaning                            |
| ---------------------- | ---------------------------------- |
| Transactions           | Number of storage operations       |
| Availability           | Successful request availability    |
| Success E2E Latency    | End-to-end response latency        |
| Success Server Latency | Storage service processing latency |
| Used Capacity          | Storage consumption                |
| Ingress                | Incoming data                      |
| Egress                 | Outgoing data                      |

### **Troubleshooting examples**

**Scenario 1: High storage latency**

Check:

- Storage account metrics.
- Request patterns.
- Transaction volume.
- Client network latency.
- Storage tier and performance limits.

**Scenario 2: High storage cost**

Check:

- Unused data.
- Blob access tiers.
- Data retrieval charges.
- Transaction costs.
- Redundancy selection.
- Unnecessary old versions and snapshots.
- Lifecycle management policies.

**Scenario 3: Application receives HTTP 403**

Possible causes:

- Incorrect SAS token.
- SAS expired.
- Missing RBAC data role.
- Incorrect storage account key.
- Network restrictions.
- Shared Key access disabled while the application still uses account keys.

**Scenario 4: Application receives HTTP 404**

Possible causes:

- Incorrect container name.
- Incorrect blob path.
- Resource deleted.
- Incorrect endpoint or DNS resolution.

### **Cost optimization best practices**

1. Use the appropriate access tier.
2. Apply lifecycle management.
3. Delete unnecessary data.
4. Monitor transaction and egress costs.
5. Avoid excessive replication when not required.
6. Use reserved capacity where suitable and available.
7. Review snapshots and old versions.
8. Select suitable disk performance rather than overprovisioning.

## **16. Terraform – Azure Storage Account**

For DevOps interviews, you should know how to provision storage infrastructure using Terraform.

### **Important Terraform resources**

| Resource                                | Purpose                          |
| --------------------------------------- | -------------------------------- |
| `azurerm_storage_account`               | Creates storage account          |
| `azurerm_storage_container`             | Creates Blob container           |
| `azurerm_storage_blob`                  | Uploads a blob                   |
| `azurerm_storage_share`                 | Creates Azure file share         |
| `azurerm_storage_queue`                 | Creates storage queue            |
| `azurerm_storage_table`                 | Creates storage table            |
| `azurerm_storage_management_policy`     | Configures lifecycle rules       |
| `azurerm_private_endpoint`              | Creates private connectivity     |
| `azurerm_private_dns_zone`              | Creates private DNS zone         |
| `azurerm_storage_account_network_rules` | Configures storage network rules |

### **A. Create a Storage Account**

```hcl
resource "azurerm_storage_account" "storage" {
  name                     = "devopstfstate001"
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  account_kind             = "StorageV2"

  min_tls_version                 = "TLS1_2"
  allow_nested_items_to_be_public = false
  shared_access_key_enabled       = false

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

This is a learning example. If Shared Key access is disabled, your clients and Terraform authentication must use supported identity-based authorization.

### **B. Create a Blob Container**

```hcl
resource "azurerm_storage_container" "container" {
  name                  = "application-data"
  storage_account_id    = azurerm_storage_account.storage.id
  container_access_type = "private"
}
```

### **C. Create a Blob**

```hcl
resource "azurerm_storage_blob" "blob" {
  name                   = "sample.txt"
  storage_account_name   = azurerm_storage_account.storage.name
  storage_container_name = azurerm_storage_container.container.name
  type                   = "Block"
  source                 = "sample.txt"
}
```

### **D. Configure storage lifecycle management**

```hcl
resource "azurerm_storage_management_policy" "lifecycle" {
  storage_account_id = azurerm_storage_account.storage.id

  rule {
    name    = "archive-old-blobs"
    enabled = true

    filters {
      blob_types = ["blockBlob"]
    }

    actions {
      base_blob {
        tier_to_cool_after_days_since_modification_greater_than = 30
        tier_to_archive_after_days_since_modification_greater_than = 180
        delete_after_days_since_modification_greater_than = 730
      }
    }
  }
}
```

Check the current AzureRM provider schema and lifecycle rule constraints before deploying. In production, review how the rules interact with versioning, snapshots, retention, and archive rehydration.

### **E. Create Azure File Share**

```hcl
resource "azurerm_storage_share" "fileshare" {
  name               = "shared-data"
  storage_account_id = azurerm_storage_account.storage.id
  quota              = 100
}
```

### **F. Create a Storage Queue**

```hcl
resource "azurerm_storage_queue" "queue" {
  name               = "image-processing"
  storage_account_id = azurerm_storage_account.storage.id
}
```

### **G. Create a Private Endpoint for Blob**

```hcl
resource "azurerm_private_endpoint" "blob_pe" {
  name                = "blob-private-endpoint"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  subnet_id           = azurerm_subnet.private.id

  private_service_connection {
    name                           = "blob-connection"
    private_connection_resource_id = azurerm_storage_account.storage.id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }
}
```

This creates the Private Endpoint connection. A production implementation should also configure the private DNS zone, VNet link, and appropriate DNS integration.

**Important Terraform learning point:** For Terraform remote state, use a dedicated storage account and Blob container. Restrict access, enable appropriate recovery protection, and use identity-based authentication.

## **17. Azure CLI – Storage commands**

These are useful for hands-on labs and interviews.

### **Login and subscription**

```bash
az login

az account show

az account set --subscription "<subscription-id>"
```

### **Create a storage account**

```bash
az storage account create \
  --name devopstfstate001 \
  --resource-group rg-devops \
  --location centralindia \
  --sku Standard_LRS \
  --kind StorageV2
```

### **Create a container**

```bash
az storage container create \
  --name application-data \
  --account-name devopstfstate001 \
  --auth-mode login
```

### **Upload a file**

```bash
az storage blob upload \
  --account-name devopstfstate001 \
  --container-name application-data \
  --name sample.txt \
  --file ./sample.txt \
  --auth-mode login
```

### **List blobs**

```bash
az storage blob list \
  --account-name devopstfstate001 \
  --container-name application-data \
  --output table \
  --auth-mode login
```

### **Download a blob**

```bash
az storage blob download \
  --account-name devopstfstate001 \
  --container-name application-data \
  --name sample.txt \
  --file ./downloaded.txt \
  --auth-mode login
```

### **Create an Azure File Share**

```bash
az storage share-rm create \
  --resource-group rg-devops \
  --storage-account devopstfstate001 \
  --name shared-data \
  --quota 100
```

### **Check storage account properties**

```bash
az storage account show \
  --name devopstfstate001 \
  --resource-group rg-devops \
  --output table
```

### **Change redundancy**

```bash
az storage account update \
  --name devopstfstate001 \
  --resource-group rg-devops \
  --sku Standard_ZRS
```

Redundancy conversion is subject to service, account, and regional support. Check the account's supported conversion path before running this command.

## **18. Azure Storage in a DevOps project**

This is especially relevant to your Terraform and Azure DevOps learning.

### **Scenario 1: Terraform remote backend**

You have multiple engineers working on the same Terraform infrastructure.

Without remote state:

```plaintext
Engineer A → Local terraform.tfstate
Engineer B → Local terraform.tfstate
```

This can lead to inconsistent state and conflicting deployments.

With remote state:

```plaintext
Engineer A ----+
               |
               v
       Azure DevOps Pipeline
               |
               v
       Azure Storage Account
               |
               v
       Blob Container
               |
               v
       Shared Terraform State
               |
               v
         State Locking
```

Azure Blob Storage supports Terraform remote state with state locking and consistency mechanisms.

Example backend configuration:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-devops"
    storage_account_name = "devopstfstate001"
    container_name       = "tfstate"
    key                  = "production.terraform.tfstate"
    use_azuread_auth     = true
  }
}
```

The backend must be bootstrapped before Terraform can use it. Ensure the pipeline identity has the required Blob data-plane permissions and access to the storage account.

**Why use Azure Storage for Terraform state?**

- Centralized state management.
- Team collaboration.
- Blob-based state locking.
- Recovery options.
- Access control.
- Integration with Azure DevOps.

### **Scenario 2: Application file uploads**

```plaintext
User
 |
 v
Frontend
 |
 v
Backend API
 |
 v
Azure Blob Storage
 |
 v
Blob Container
 |
 v
Uploaded files
```

Use Managed Identity for application access where supported, rather than embedding account keys.

### **Scenario 3: Background processing**

```plaintext
Application
    |
    +---- Upload file to Blob
    |
    +---- Send message to Queue
                   |
                   v
             Azure Function
                   |
                   v
             Process file
                   |
                   v
             Update result
```

This pattern separates user-facing application work from background processing.

### **Scenario 4: VM shared storage**

```plaintext
Azure VM 1 ----+
               |
Azure VM 2 ----+---- Azure Files
               |
Azure VM 3 ----+
```

Use Azure Files when multiple VMs need a shared file system.

## **19. Common Azure Storage interview questions**

### **Basic**

**Q1. What is Azure Storage?**

A managed cloud storage platform that provides object, file, queue, table, and block storage capabilities.

**Q2. What is a Storage Account?**

A top-level Azure resource that provides a namespace and endpoints for Azure Storage services.

**Q3. What is Blob Storage?**

Object storage for unstructured data such as documents, images, videos, logs, and backups.

**Q4. What is the difference between Blob and Files?**

Blob is object storage, whereas Azure Files provides managed network file shares accessible through SMB and NFS.

**Q5. What are the four core Azure Storage services?**

Blob, Files, Queue, and Table.

**Q6. What is GPv2?**

General-purpose v2, the standard storage account type recommended for most common Azure Storage workloads.

### **Intermediate**

**Q7. What is the difference between Hot, Cool, Cold, and Archive?**

They are Blob access tiers designed for different access frequencies and storage-cost requirements.

**Q8. What is the difference between LRS and ZRS?**

LRS maintains three copies in one physical location, whereas ZRS maintains copies across availability zones.

**Q9. What is the difference between GRS and RA-GRS?**

Both provide geo-redundancy. RA-GRS additionally provides read access to the secondary region.

**Q10. What is the difference between GRS and GZRS?**

GRS uses LRS in the primary region before asynchronous geo-replication; GZRS uses ZRS in the primary region before asynchronous geo-replication.

**Q11. What is SAS?**

A Shared Access Signature provides delegated, limited access to a storage resource.

**Q12. What is a Private Endpoint?**

A private IP-based connection to a supported Azure service using Azure Private Link.

**Q13. What is lifecycle management?**

A policy-based feature that automatically moves or deletes blobs based on age or other supported conditions.

**Q14. What is Azure File Sync?**

A service that synchronizes Windows Server file shares with Azure Files and supports cloud tiering.

**Q15. What is Azure Data Lake Storage Gen2?**

Blob Storage with hierarchical namespace capabilities for large-scale analytics workloads.

### **Advanced**

**Q16. How do you secure a Storage Account?**

Use Microsoft Entra ID, RBAC, Managed Identity, private networking, HTTPS, encryption, and appropriate recovery protections.

**Q17. What is the difference between account keys and SAS?**

Account keys provide broad account access. SAS provides scoped, delegated access with selected permissions and validity periods.

**Q18. What happens if a GRS primary region becomes unavailable?**

The secondary contains asynchronously replicated data. A failover may be required to make it the primary endpoint, and recent writes may be missing due to replication lag.

**Q19. How do you recover accidentally deleted blobs?**

Use configured blob soft delete, container soft delete, versioning, point-in-time restore, or an appropriate backup solution.

**Q20. How do you implement storage account security in Terraform?**

Configure HTTPS-only traffic, minimum TLS, public access restrictions, private endpoints, RBAC, secure key handling, and monitoring.

**Q21. What is the difference between Blob Storage and Managed Disks?**

Blob Storage stores objects, whereas Managed Disks provide block storage for Azure VMs.

**Q22. Why use Azure Queue Storage?**

To decouple application components and process tasks asynchronously.

**Q23. What is the purpose of the temporary disk in an Azure VM?**

It provides temporary local storage for data that can be recreated. It should not hold important persistent data.

**Q24. How do you reduce Azure Storage cost?**

Use access tiers, lifecycle management, suitable redundancy, data cleanup, and monitoring of transactions and egress.

**Q25. Why use Azure Storage as Terraform remote state?**

It provides centralized state storage, access control, recovery options, and locking to help prevent concurrent state modifications.

## **20. Hands-on practical project**

Recommended project for your DevOps portfolio

Build a secure Azure Storage environment using Terraform and Azure DevOps.

### **Project architecture**

```plaintext
                 Azure DevOps
                      |
                      v
                Terraform Pipeline
                      |
           +----------+----------+
           |          |          |
           v          v          v
       Storage    Private     RBAC
       Account    Endpoint   Assignment
           |
     +-----+-------+
     |     |       |
     v     v       v
    Blob  Files   Queue
     |
     v
 Lifecycle Management
     |
     v
 Backup / Soft Delete / Versioning
```

### **Implementation tasks**

| Step | Task                                   |
| ---- | -------------------------------------- |
| 1    | Create Resource Group                  |
| 2    | Create GPv2 Storage Account            |
| 3    | Configure LRS or ZRS                   |
| 4    | Create Blob container                  |
| 5    | Create Azure File Share                |
| 6    | Create Queue                           |
| 7    | Configure lifecycle management         |
| 8    | Enable blob soft delete and versioning |
| 9    | Configure Private Endpoint and DNS     |
| 10   | Configure Managed Identity and RBAC    |
| 11   | Deploy using Terraform pipeline        |
| 12   | Test upload, download, and recovery    |

### **Suggested repository structure**

```plaintext
azure-storage-project/
│
├── modules/
│   └── storage-account/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── README.md
│
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   └── prod/
│       ├── main.tf
│       ├── terraform.tfvars
│       └── backend.tf
│
├── pipelines/
│   └── storage-deployment.yml
│
└── README.md
```

### **Pipeline stages**

```plaintext
Developer Push
      |
      v
Terraform Format
      |
      v
TFLint
      |
      v
Security Scan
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
Post-deployment Validation
```

## **21. Quick revision cheat sheet**

| Requirement                              | Azure service          |
| ---------------------------------------- | ---------------------- |
| Store images and PDFs                    | Blob Storage           |
| Store shared folders                     | Azure Files            |
| Asynchronous messages                    | Queue Storage          |
| Simple NoSQL key-value data              | Table Storage          |
| VM operating system disk                 | Managed Disk           |
| VM data disk                             | Managed Disk           |
| Big data analytics                       | Data Lake Storage Gen2 |
| Enterprise high-performance file storage | Azure NetApp Files     |
| Long-term blob retention                 | Archive tier           |
| Frequently accessed blobs                | Hot tier               |
| Automatic data tiering                   | Lifecycle Management   |
| Cross-zone protection                    | ZRS                    |
| Cross-region protection                  | GRS / GZRS             |
| Secondary-region read access             | RA-GRS / RA-GZRS       |
| Private storage connectivity             | Private Endpoint       |
| Temporary delegated access               | SAS                    |
| Passwordless access                      | Managed Identity       |
| Terraform remote state                   | Azure Blob Storage     |

## **22. Official Microsoft documentation**

Use these Microsoft Learn resources as your primary references.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

**Azure Storage – Microsoft Learn**

- [Introduction to Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-decide-blobs-files-disks?utm_source=chatgpt.com)
- [Storage Account overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview?toc=%2Fazure%2Fstorage%2Ffiles%2Ftoc.json\&utm_source=chatgpt.com)
- [Blob Storage and Azure Files](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json\&utm_source=chatgpt.com)
- [Choose an Azure storage service](https://learn.microsoft.com/azure/architecture/guide/technology-choices/storage-options?utm_source=chatgpt.com)
- [Blob access tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview?utm_source=chatgpt.com)
- [Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy?utm_source=chatgpt.com)
- [Storage network security](https://learn.microsoft.com/azure/storage/common/storage-network-security?utm_source=chatgpt.com)
- [Authorize access to storage data](https://learn.microsoft.com/azure/storage/common/authorize-data-access?utm_source=chatgpt.com)
- [Lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview?utm_source=chatgpt.com)
- [Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-introduction?utm_source=chatgpt.com)
- [Data Lake Storage Gen2](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction?utm_source=chatgpt.com)
- [Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview?utm_source=chatgpt.com)

## **23. What you should master for DevOps interviews**

My recommended priority order:

1. Storage Account architecture and GPv2.
2. Blob Storage and access tiers.
3. Azure Files vs Blob Storage.
4. LRS, ZRS, GRS, RA-GRS, GZRS and RA-GZRS.
5. Private Endpoint and Private DNS.
6. SAS vs account keys vs Managed Identity.
7. Soft delete, versioning, lifecycle management.
8. Managed Disks.
9. Terraform remote state using Azure Blob Storage.
10. Terraform provisioning and Azure DevOps automation.

**One important interview exercise:** Explain how you would create a secure storage account for a production application, disable public access, configure Private Endpoint and DNS, grant the application's Managed Identity access, enable recovery protection, and deploy everything through Terraform.

That single scenario connects Azure Networking, Security, Identity, Storage, Terraform, and CI/CD.

**Next topic in your Azure learning sequence: Azure Compute Services** — Virtual Machines, VM Scale Sets, App Service, Azure Functions, AKS, Container Apps, availability sets, availability zones, autoscaling, and compute architecture.