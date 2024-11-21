## Resources
- https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/?practice-assessment-type=certification

- [AZ-900 (Azure Fundamentals) | Get Certified in just 6 hours | (Exam Cram💡)](https://www.youtube.com/watch?v=_WWJJYGF9ts)
 
- [Microsoft Azure Fundamentals Certification Course (AZ-900) UPDATED – Pass the exam in 8 hours! - YouTube](https://www.youtube.com/watch?v=5abffC-K40c)

------

## Describe Cloud Concepts

#### Describe Cloud Computing - 7.11.24
- Shared Responsability Model
  + IaaS, PaaS, SaaS
- Cloud models: Private cloud, Public Cloud, Hybryd Cloud, Multi-cloud
- Azure Arc, Azure VMWare Solution
- Consumption Based Model
  + CapEx, OpEx

#### Describe Benefits of using Cloud Services - 7.11.24
- Availability, Scalability 
  + Scale Vertical: Scale up, scale down cpu,ram...
  + Scale Horizontal scale out, scale in vms,containers...
- MS Azure Well-Architected Framework
- Reliability, Predictability (performance, cost)
  + Cost estimates: Total Cost Ownership (TCO), Pricing Calculator
- Security, Governance
- Manageability
  + Management of the cloud: managing cloud resources
  + Management in the cloud: how to manage them (web portal, CLI, APIs, PowerShell)

#### Describe Cloud Service Types - 7.11.24
- IaaS: Cloud provider responsible of physical infra and its access to Internet
  + Scenarios: Lift and shift migrations, Testing and deployment
- PaaS: Cloud provider also maintains OS, DBs and dev tools. Identity, Apps and Network responsible may vary depending on configuration.
  + Scenarios: dev environment, analytics/Business intelligence.
- SaaS: Client responsible of data placed into app, what devices and what users can access.
  + Scenarios: email, business productivity apps, finance and expense tracking.

----
## Describe Azure architecture and services

#### Describe the core architectural components of Azure - 8.11.24
- Azure account > Subscriptions > Resource Groups > Resources
- Azure free account: free access to popular products for 12 months, credit to use in first 30 days, access to 25+ products always free. Phone number, credit card and MS or GH account.
- Azure free student account. No credit card required, access to developer tools + 100$ credit.
- MS Learn sandbox. Creates temporary subscription for you at no cost.
  - `Get-Date`, `az version`, `az interactive`
  - [Azure portal with learn subscription](https://portal.azure.com/learn.docs.microsoft.com)
- Physical infrastructure: 
  - Datacenters
  - Regions: 1-n datacenters in same geographic region.
  - Availability Zones (1-n datacenters): Physically separate datacenters within 1 Azure region.
    - Mission-critical apps: Configure 1 availability zone and replicate to other availability zones.
    - Primarly for VMs, managed disks, load balancers and SQL dbs.
  - Region pairs (at least 300 miles away): fallbacks
    - West US/East US, South-East Asia/East Asia
    - Most regions are paired in two directions, but not always (i.e. Brazil South)
  - Sovereign Regions: isolated from main instance of Azure
- AZ Management Infrastructure
  - AZ Resources and resource Groups
    - Resource Group has 1-n Resources. Resource can only pertain to 1 RG. RG can't be nested.
  - AZ Subscriptions
    - Billing and scale
    - An AZ subscription links to an AZ Account (identity in Entra ID or directory which Entra ID trusts).
    - An account can have 1-n subscriptions.
    - Additional subscriptions for environments (test,dev..), org structures, billing.
  - AZ Management Groups
    - Level of scope above Subscriptions
    - Management groups can be nested.
    - Scenarios: Create hierarchy that applies a policy (location US Region..), Provide user access to multiple subscriptions (Azure RBAC)
    - 10k MGs supported in a single directory, MG tree supports up to 6 level depth, each MG and Subscription can support only one parent.

#### Describe Azure compute and networking services - 8.11.24, 9.11.24
- Virtual Machines
  - Virtualize the hardware
  - Virtual Machine Scale Sets: create and manage a group of identical, load-balanced VMs.
  - Virtual Machine Availability Sets (various power and network connectivity): grouping in two ways: Update domain / Fault domain
  - Scenarios: test/dev, running apps in the cloud, extending datacenter to cloud, disaster recovery. 
  - Custom Script Extension: download and run scripts i.e. to install nginx
- Azure Virtual Desktop 
  - Enhance security: MS Entra ID, RBACs. Separated apps and data.
- Containers
  - Virtualize the Operating Systems.
  - Docker and others.
  - Container cluster orchestration.
  - Better portability, performance.
  - Azure Container Instances: PaaS. You simply upload a container and the service runs it for you.
  - Azure Container Apps: PaaS. Same but with more features such load balancing and scaling.
  - Azure Kubernetes Service: Container orchestration service. Manages lifecycle of containers.
  - Scenarios: website with 3 containers: frontend, backend, storage.
- Azure functions
  - an event wakes the function, alleviating the need to keep resources provisioned when there are no events.
  - stateless (default, restart everytime they respond to an event) / stateful (Durable Functions - context passed through the function to track prior activity)
- Azure App Service
  - HTTP-based service for hosting we applications (.NET, Java, Ruby, Python....)
  - Web apps, API apps, WebJobs, Mobile apps
  - You can choose Wintel or Linux. 
- Azure virtual networking
  - Public (public IP addresses) vs Private endpoints (within virtual network and private IP addresses).
  - Isolation and segmentation: can create multiple isolated virtual networks. Either external or external DNS server.
  - Internet communications: set public IP adress or putting resource behind a public load balancer.
  - Communicate between Azure resources - AZ virtual networks.
  - Communicate with on-prem resources - AZ allows to link resources in on-prem within Azure subscription.
    - Point-to-site VPNs, site-to-site VPNs, Azure ExpressRoute (private connectivity that doesn't travel over the internet).
  - Route network traffic (route traffic between subnets) - route tables, Border Gateway Protocol (BGP).
  - Filter network traffic (filter traffic between subnets) - network security groups, network virtual appliances.
    - NSG contain rules for ports allowance. `az network nsg rule list`
  - Connect virtual networks: virtual networking peering. traffic is private and travels on the MS backbone network, never entering public internet.
    - User-defined routes (UDR)
- Azure virtual private networks
  - AZ VPN Gateways
    - allows connect onprem datacenter to virtual networks (site-to-site), individual devices to virtual networks (point-to-site) and virtual networks to other virtual networks (network-to-network).
    - Only 1-1 VPN Gateway - virtual network.
  - VPN types:
    - policy-based: specify statically IP address of packets that should be encrypted through each tunnel
    - route-based: IPSec tunnels modeled as a network interface or virtual tunnel interface. Preferred for onprem devices. More resilient to topology changes (i.e. new subnets).
      - Use it for: connections between virtual networks, point-to-site connections, multisite connections, coexistence with an Azure ExpressRoute gateway.
- High-availability scenarios
  - Active/standby: default. Failover. few seconds disruption for planned maintenance, 90 seconds for unplanned disruptions.
  - Active/active: Thanks to introduction of the BGP routing protocol. Here you assign unique public IP address to each instance.
  - ExpressRoute failover: as ExpressRoute circuits aren't inmune to physical problems, you can also provision a VPN gateway that uses internet as alternative method of connectivity.
  - Zone-redundant gateways. Uses Standard public IP addresses, instead of Basic public IP addresses.
- Azure ExpressRoute
  - Allows to extend on-prem networks into MS cloud over a private connection, with help of connectivity provider. Each location would have its own ExpressRoute circuit.
  - Benefits: Connectivity to MS cloud services, Global connectivity (across your on-prem sites), Dynamic routing (BGP - Border Gateway Protocol), Built-in redundancy.
  - Connectivity models: Colocation at cloud exchange (datacenter colocated at a cloud exchange, like an ISP), Point-to-point Ethernet connection, Any-to-any networks (integrate your WAN with Azure by providing connetions), Directly from ExpressRoute sites (100 Gbps or 10Gbps).
  - Security considerations: data doesn't travel over the internet, however DNS queries, certificate revocation list checking and Azure Content Delivery Network are still sent over public internet.
- Azure DNS: hosting service for DNS domains.
  - Reliability and performance, Security, Ease of use.
  - Customizable virtual networks with private domains. Allows using custom domain names in your Private Virtual Networks, rather than being stuck with Azure provided-names.
  - Alias records
  - You can't use Azure DNS to buy a domain name. You can buy it through App Service domains or third-party domain name register. Once bought, they can be hosted in Azure DNS for record management.

#### Describe Azure storage services - 9.11.24
- Storage accounts:
  - Standard general-purpuse v2: blobs, file shares, queues and tables. Most scnarios using Azure Storage.
  - Premium block blobs: block blobs and append blobs. Scenarios with high transaction rates or small objects with require low latency.
  - Premium file shares: high-performance scale applications. Supports SMB and NFS file shares.
  - Premium page blobs.
- Blob (Binary large objects) storage = Object storage
- Storage account endpoints: having unique namespace in Azure for your data. Storage account name must be unique within Azure.
- Redundancy types: LRS, GRS, RA-GRS, ZRS, GZRS, RA-GZRS
  - Redundancy in the primary region (always replicated 3 times in the primery region)
    - LRS - Locally redundant storage: 11 nines of durability (99.999999999%) of objects over a given year. Protection agains server rack and drive failures
    - ZRS - Zone-redundant storage: replicated across 3 Azure availability zones in the primary region. At least 12 nines. For high availability applications. Also to restricting replicatio within a region or meet data governance requirements.
  - Redundancy in the primary region 
    - The paired secondary region is based on Azure Region Pairs and can't be changed. 
    - By default data in the secondary region isn't available for read or write access unless there's a failover to secondary region. You can choose to failover in an event of unavailability.
    - Replication is asynchronous. A failure that affects primary region may result in data loss if the primary region can't be recovered. The interval between most recent writes to primary region and the last write to secondary region is known as the recovery point objective (RPO).
    1. GRS (Geo-redundant storage): 3 times replicated locally (LRS) in primary region + 1 time async to secondary sites. 16 nines.
    2. GZRS (Geo-zone-redundant storage): 3 replication across 3 different availability zones (ZRS) in primary region + replicated to secondary geo region with LRS. Recommended for maximum consistency, durability and availability, excellent performance and resilience for disaster recovery.
    3. Read access to data in the secondary region. You can enable this, by default it's not accessible in secondary region.
- Azure Storage Services
  - Azure Blobs: 
    - Unstructured data. Scenarios: serving images or documents, storing files for distributed access, streaming video/audio, storing data for backpu/restore, DR and archiving, storing data for analysis by a service. Blob over disk storage is that it doesn't require developers to think about or manage disks. 
    - Access via http/https, REST API, Azure PowerShell, Azure CLI, Azure Storage client library.
    - Blob storage tiers: hot access tier (accessed frequently), cool access (infrequently accessed and stored for at least 30 days), cold access (same but stored at least 90 days), archive access (rarely access and stored for at least 180 days)
    - Archive storage stores data offline and offers lowest storage costs, but also the highest cost to rehydrate and access data.
  - Azure Files:
    - Fully managed file shares accessible via Server Message Block (SMB - Win,Linux,macOS) or Network File System (NFS - Linux, macOS) protocols. SMB Azure file shares can be cached on Windows Servers with Azure File Sync.
  - Azure Queues:
    - For storing large number of messages. Each individual messsage can be up to 64KB in size. Commonly used to create a backlog of work to process asynchronously.
    - Queue storage can be combined with compute functions like Azure functions to take an action when message is received - submit button trigger a message to the Queue storage.
  - Azure Disks:
    - Block-level for use with Azure VMs. Conceptually are the same as physical disks, but they are virtualized.
  - Azure Tables:
    - Stores large amounts of structured data. NoSQL datastore. Ideal for structured, non-relational data.
- Identify Azure data migration options
  - Azure Migrate (real-time): helps you migrate from an on-premises env to cloud. Provides: unified migration platform, range of tools, assessment of migration.
  - Azure Data Box (async): physical migration to transfer large amounts of data in a quick, inexpensive and reliable way. You can order the DataBox and they send you the device. Max capacity 80 TB.
    - It can be to Azure or from Azure (DR, Sec requirements, migrate back).
  - Small data movements: AzCopy (command-line utility to copy blobs or files, unidirectional), Azure Storage Explorer (standalone app with GUI to manage files), Azure File Sync (bi-directional synced from Windows file server to Azure).

#### Describe Azure identity, access and security - 11.11.24
- Directory services: MS Entra ID
  - When you connect your on-prem AD with MS Entra ID, MS can help protect you by detecting suspicious sign-in attempts at no cost.
  - Authentication (++ self-service password reset, multifactor authentication, custom list of banned passwords, smart lockout devices), Single sign-on, Application management, Device management.
  - Microsoft Entra Connect: synchronizes changes between on-prem AD and MS Entra ID.
  - MS Entra Domain Service: provices managed domain services (domain join, group policy, LDA, Kerberos/NLTM authentication). i.e. run legacy applications
    - You create a MS Entra Domain Services *managed domain* defining a unique namespace (which is the domain name). Two Win Servers domain controllers are then deployed to Azure region.
    - one-way synchronization from Entra ID to Entra Domain Services, then synchronizes to managed domain.
- Authentication methods
  - Single Sign-on (SSO): SSO is only as secure as the initial authenticator, because the subsequent connections are all based on the security of the initial authenticator.
  - Multifactor authentication (MFA). smth user knows, smth user has, smth user is. MS Entra has this.
  - Passwordless authentication. You replace the password for smth you have, plus smth you are. Needs setup on a device before it can work. Once registered and enrrolled, then MS knows that computer is yours. Now you only need to provide smth you know or are(PIN/fingerprint).
    - MS Entra ID offers: Windows Hello for Business, Microsoft Authenticator app, FIDO2 security keys.
      - Fast Identity Online (FIDO) is an open  standard for passwordless authentication. Typically USB, but could be BT or NFC.
- Azure external identities
  - Person, device, service, etc, that is outside your organization. Capabilities:
    - B2B collaboration: lettting them use their preferred identity to sign-in to your MS or Enterprise applications.
    - B2B direct connect: establish mutual, two way trust with antoher MS Entra organization.
    - MS Azure Directory business to customer (B2C).
- Azure conditional access
  - Tool that MS Entra ID uses to allow (or deny) access to resources based on identity signals (who the user is, where the user is, what device the user is requesting access from). During sign-in, Conditional Access collects signals from the user, makes decisions basded on those signals, and then enforces that decision by allow/deny or challenge for a multifactor authentication.
  - Scenarios: require MFA depending on requestor's role, location, network... Require access to services only through approved client applications. Require users to access your application only from managed devices. Block access from untrusted sources (such as locations).
  - A user might not be challenged for second authentication factor if they're at known location. 
- Azure role-based access control (RBAC)
  - Azure provides built-in roles that describe common access rules for cloud resources. You can also define your own roles.
  - Scope: Management group, single subscription, resource group, singe resource.
  - Azure RBAC is hierarchical, in that when you grant access at a parent scope, those permissions are inherited by all child scopes
  - Azure RBAC doesn't enforce access permissions at the application or data level. Application security must be handled by your application.
- Zero Trust model
  - Verify explicitely, use least privilege access, assume breach.
  - Zero Trust model requires every device to authenticate, instead of assuming it's safe for being in the network.
- Defense-in-depth
  - The objective of defense-in-depth is to protect information and prevent it from being stolen by those who aren't authorized to access it.
  - Layers:
    - Physical security, Identity and access, Perimeter (DDoS, perimeter firewalls), Network, Compute, Application, Data
- Microsoft Defender for Cloud
  - monitoring tool for security posture management and threat protection.
  - Because Defender for Cloud is an Azure-native service, many Azure services are monitored and protected without needing any deployment. However, if you also have an on-premises datacenter or are also operating in another cloud environment...
  - Azure-native protections: Azure PaaS services, Azure data services, Networks.
  - Defend hybryd resources. To extend protection to on-prem machines, deploy Azure Arc and enable Defender for Cloud's enhanced security features.
  - Defend resources running in other clouds (AWS, GCP). AWS tool, Microsoft Defender for Containers, MS Defender for Servers.
  - Assess, Secure (security posture, score values) and Defend (security alerts)

-----

## Describe Azure management and governance

#### Describe cost management in Azure - 12.11.24
- Azure also offers the ability to commit to using a set amount of cloud resources in advance and receiving discounts on those “reserved” resources, in some cases up to 72 percent.
- Pricing Calculator: designed to give you an estimated cost for provisioning resources in Azure. You don't need an Azure subscription to use it.
- TCO (total cost of ownership) calculator: designed to help you compare the costs for running an on-premises infrastructure compared to an Azure Cloud infrastructure. You don't need an Azure subscription to use it.
- Cost Management provides the ability to quickly check Azure resource costs, create alerts based on resource spend (budget alerts, credit alerts, department spending quota alerts), and create budgets that can be used to automate management of resources.
  + Azure Consumption API
- A budget is where you set a spending limit for Azure. You can set budgets based on a subscription, resource group, service type, or other criteria. When you set a budget, you will also set a budget alert.
  + A more advanced use of budgets enables budget conditions to trigger automation that suspends or otherwise modifies resources once the trigger condition has occurred.
- Resource tags are another way to organize resources. Tags provide extra information, or metadata, about your resources.
  + You can add, modify, or delete resource tags through Windows PowerShell, the Azure CLI, Azure Resource Manager templates, the REST API, or the Azure portal.
  + You can use Azure Policy to enforce tagging rules and conventions. For example, you can require that certain tags be added to new resources as they're provisioned.
  + Resources don't inherit tags from subscriptions and resource groups, meaning that you can apply tags at one level and not have those tags automatically show up at a different level.
  + A resource tag consists of a name and a value. You can assign one or more tags to each Azure resource. ie. (CostCenter, AppName, Owner, Impact...)

#### Describe features and tools in Azure for Governance and compliance - 12.11.24
- Microsoft Purview is a family of data governance, risk, and compliance solutions that helps you get a single, unified view into your data.
  + automated data discovery, sensitive data classification, end-to-end data lineage.
  + Risk and compliance
  + Unified data governance - help manage on-prem , multicoud and SaaS data.
- Azure Policy enables you to create, assign, and manage policies that control or audit your resources. These policies enforce different rules across your resource configurations so that those configurations stay compliant with corporate standards.
  + Initiative: Group of related policies.
  + At any level: resource, RG, subscription...
  + Azure Policies are inherited.
  + Comes with built-in policy and initiative definitions for Storage, Networking, Compute, Security Center and Monitoring.
  + Integrates with Azure DevOps pipelines.
- Resource locks - prevents resources from being accidentally deleted or changed.
  + can be applied at any level, inherited.
  1. Delete - prevents users from delete resource
  2. ReadOnly - prevents users from update or delete resource.
  + To modify a locked resource, you must first remove the lock
- Service Trust portal - provides access to various content, tools, and other resources about Microsoft security, privacy, and compliance practices. - https://servicetrust.microsoft.com/
  + To access some of the resources on the Service Trust Portal, you must sign in as an authenticated user with your Microsoft cloud services account (Microsoft Entra organization account)

#### Describe features and tools for managing and deploying Azure resources - 12.11.24
- Azure Portal, Azure Cloud Shell (PowerShell-cmdlets, CLI)
- Azure Arc - In utilizing Azure Resource Manager (ARM), Arc lets you extend your Azure compliance and monitoring to your hybrid and multi-cloud configurations. Azure Arc simplifies governance and management by delivering a consistent multi-cloud and on-premises management platform.
  + Currently Azure Arc allows you to manage this outside of Azure: Servers, Kubernetes clusters, Azure data services, SQL Server, Virtual machines (preview).
- Azure Resource manager and Azure ARM Templates - deployment and management service for Azure. Anytime you do anything with your Azure resources, ARM is involved.
  + Manage your infrastructure through declarative templates rather than scripts. A Resource Manager template is a JSON file that defines what you want to deploy to Azure.
- Infrastructure as code - Infrastructure as code is a concept where you manage your infrastructure as lines of code. As you get more comfortable in the cloud, you can use the infrastructure as code concept to manage entire deployments using repeatable templates and configurations. ARM templates and Bicep are two examples of using infrastructure as code with the Azure Resource Manager to maintain your environment.
  + ARM Templates (json). Posibility of nesting templates on another, also add PowerSHell or Bash scripts. Declarative syntax.
  + Bicep (json) - simpler, more concise style.

#### Describe monitoring tools in Azure - 12.11.24
- Azure Advisor - Azure Advisor evaluates your Azure resources and makes recommendations to help improve reliability, security, and performance, achieve operational excellence, and reduce costs. - Reliability, Security, Performance, Operational Excellence, Cost.
- Azure Service Health - Azure Status (Azure globally), Service Health (focuses on services and regions you are using, outages and so on, alerts), Resource Health (tailored to your actual resources).
- Azure Monitor - Azure Monitor is a platform for collecting data on your resources, analyzing that data, visualizing the information, and even acting on the results. Azure resources, on-prem resources and some multi-cloud resources.
  + Azure Log Analytics - Azure Log Analytics is the tool in the Azure portal where you’ll write and run log queries on the data gathered by Azure Monitor. supports both simple, complex queries, and data analysis. 
  + Azure Monitor Alerts - You set the alert conditions, the notification actions, and then Azure Monitor Alerts notifies when an alert is triggered. Depending on your configuration, Azure Monitor Alerts can also attempt corrective action.
    ++ Azure Monitor Alerts use action groups to configure who to notify and what action to take. An action group is simply a collection of notification and action preferences that you associate with one or multiple alerts. Azure Monitor, Service Health, and Azure Advisor all use actions groups to notify you when an alert has been triggered.
  + Application insights - monitors your web applications. 
    + You can either install an SDK in your application, or you can use the Application Insights agent. The Application Insights agent is supported in C#.NET, VB.NET, Java, JavaScript, Node.js, and Python.
    + Once installed: request rates, response times... dependency rates, failure rates.. page views and load performance... AJAX calls from we pages....Performance counter from Win or Linux servers, such CPU, memory, network...
    + It allows configuration to periodically send synthetic requests allowing to check status and monitor even in periods of low activity.

------

## Exam Cram
https://www.youtube.com/watch?v=_WWJJYGF9ts

#### Part 1 (1-10)
- Azure Dev/Test Lab (custom virtual machines on a weekly basis, linux and Win, deleting every week).
- P2S (Point-to-site) VPN : to allow remote workers acess a virtual network on Azure.
- Admin credentials concerns encrypted when automating server seployment to azure > Azure KeyVault
- Azure Information Protection (AIP): Cloud based solution that enables organizations to discover, classify and protect documents and emails by applying labels to them.
- Basic tier plan: 10GB, 3 instances, Standard: 50GB+Autoscale+Virtual Network, 10 instances
- Azure Machine Learning Studio: build, test and deploy predictive analytics (AI)
- Azure Government: US Gov entity and contractors
#### Part 2 (11-25)
- Expenditure models: CapEx vs OpEx (cloud). Elastic expenditure doesn't exist.
- Automatically create resources: ARM templates
- Sync all AD users to Azure AD: best way to migrate seamlessly users from on-prem (shutting down on-prem detacenter)
- Support plans: Basic, Developer (architecture support - general guidance), Standard, Professional Direct. Premier support doesn't exist.
- IaaS (virtual machines) vs PaaS vs SaaS
- Build, test and deploy predictive analytics solution > Azure Machine Learning Studio
- SLAs for Virtual Machines: 99.99% (2+ instances, 2+ Availability Zones), 99.95% (2 instances in same availability set), 99.9% (1 instance, Premium SSD/Ultra Disk), 99.5% (1 instance, standard SSD Disks), 95% (1 instance, HDD disks).
- Azure Dev/Test Lab (custom virtual machines on a weekly basis, linux and Win, deleting every week).
- Microsoft Managed Desktop

#### Part 3 (26-40)
- Support plans that allows to open support requests > All support plans allow it (Basic, Developer, Standard, Professional Direct).
- Az Storage Redundancy (LRS, ZRS, GRS/RA-GRS, GZRS/RA-GZRS)
- Powershell Core can be installed on Windows, Linux and MacOs. Then you can use PowerShell there. On MacOS, Azure Az PowerShell module !! PowerSHell 7.06 LTS and PowerShell 7.1.3 or higher !!
- Classic Subscription - 1 Subscription can have only 1 Account Administrator per Azure account!
- Availability zones CANNOT be implemented in all Azure regions
- Availability zones are designed to provide reliability and resiliency, not to replicate data.

#### Part 4 (41-55)
- Azure AD Identity Protection - when you want to prompt user to change password once they connect from unidentified IP address. Also: Malware linked IP address, leaked credentials, unfamiliar sign-in processes.
- Azure AD Privileged identity Management - service that allows you to manage, control and sometimes even monitor the access to important resources within your organization.
- Network security groups (NSGs) - filters network traffic to and from Azure resources in an Azure virtual network. 
- * Attack >> DDoS, Rules >> Firewall, Allow|Deny >> NSG

#### Part 5 (56-70)
- Scale up (CPU, memory, disk space...) vs scale out (VM instances).

#### Part 6 (71-85)
- Multiple subscriptions can trust the same Azure Active Directory (Azure AD). Each subscription can only trust a single directory.
- You can transfer an Azure subscription to a different Azure AD directory.
- Azure Synapse has high availability built into the platform. This is a PaaS offering, Analytics service with data warehouse and Big Data analytics. For any of the PaaS offerings that statement is correct. Azure Synapse is evolved from Azure SQL Data Warehouse.
- Scale set: Allow you to create and manage n load-balance VMs.

#### Part 7 (86-100)
- Management groups: containers that help you manage access, policy and compliance across multiple subscriptions. It's above subscriptions in hierarchy.
- Storage solutions for Big data: Azure Data Lake and Azure Synapse Analytics (not Azure Cosmos DB).
- Azure backup is PaaS.
- PaaS solution can be provided with additional memory changeing pricing tier.
- PaaS solution can be configured to automatically scale the number of instances based on demand.
- Azure Event Hubs - you can use to collect events from multiple resources into a centralized repository. - A big data streaming platform and event ingestion service.
- Azure Repos / Azure Repositories - provides a set of version control tools to manage code - Get unlimited cloud-hosted private Git repos for your project
- Azure Monitor - view service failure on your VMs.
- Availability Zone has physically separate locations across >> within a single Azure region. ??

#### Part 8 (101-115)
- Azure Service Health - Not about your application, but general Azure health. you can see everything happening in an azure environment. You can create alerts if an Azure service fails.
- https://portal.azure.com is the Azure portal URL.
- site-to-site VPN connection (connectivity between on-prem and azure): You need to setup first a local network gateway (represents on-prem location for routing purposes).
- A virtual network can have multiple ipaddress space and multiple subnet. Azure automatically routes between subnets. If you want to have a separate network segment, you need another virtual network.
- Resource Groups
  + Resources inside DO NOT need to be in same location. 
  + tags - Resources in a RG DO NOT inherit those tags.
- Which tools to use to run the CLI: Command Prompt and Windows PowerShell
- Azure Databricks is an Apache Spark-based analytics service.

#### Part 9 (116-130)
- RBAC - User Access Adminitrator - Manage user access to Azure resoures. Other roles are Owner, Contributor and Reader.
- Which service to store certificates - Azure Key Vault
- Azure Storage - at least 3 copies, not automatically backed up to another datacenter, limits are much higher than 2TB
- Some regions DO NOT support availability zones.
- Minimum to have availability of 99.99% > 2 VMs and 2 Availability Zones 
- Azure Monitor can also monitor on-prem computers
- Azure Monitor CAN NOT send alerts to AD security groups.
- Azure Monitor can trigger alerts based on data in an Azure Log Analytics workspace. 
- Multiple Azure VMs, give access to an on-prem network > You need a virtual network gateway and a gateway subnet. 

#### Part 10 (131-140)
- Azure Resource Manager templates (ARM templates) : common platform for deploying objects to a cloud infrastructure and for implementing consistency across the Azure environment.
- Azure machine Learning designer: train and deploy models in Azure Machine Learning
- Azure HDInsight: Open source framework for the distributed processing and analysis of big data sets in clusters.

#### Part 11 (141-150)
- Azure Sentinel > Microsoft Sentinel: security, detects threats, investigate, respond. Can use playbooks.
- Serverless computing solution to send emails based on a rule > a logic app.
- CDN (Content delivery network): distributed network of servers, efficiently, best video playback experience.
- Composite SLA for a solution: multiply 99.99%*99.95%=9994.00005/100=99.94%
- Azure Reservation - CANNOT be done on a specific datacenter, only at a Region level.

#### Part 12 (151-166)
- https://azurecharts.com/
- Powershell Core can be installed on Windows, Linux and MacOs. Then you can use PowerShell there. On MacOS, Azure Az PowerShell module !! PowerSHell 7.06 LTS and PowerShell 7.1.3 or higher !!
- Collect events from multiple resources in a centralized repository > Azure Event Hubs, it's not Azure Monitor
- Basic tier plan: 10GB, 3 instances, Standard: 50GB+Autoscale+Virtual Network, 10 instances

#### Part 13 (167-191)
- What you use in MS Sentinel to see visualization of an incident with related to alert and entities > investigation graph
- IoT solution high security microcontroller and Linux based application in Azure > Azure Sphere
- Service lifecycle > Development (private preview?) > public preview > GA
- Microsoft Trust Center: NOT part of Azure Security Center. It's open site, you don't need a subscription. Provides information about the Azure compliance offerings.
- Azure Key Vault is used to store app secrets, and NOT user secrets
- Azure Cost Management: you can view costs associated to MGs, also costs associated to RGs, also to view usage of VMs during the last 3 months.
- Trust Center: check Security, Privacy and Compliance for any project, when migrating to cloud and so on...
- Azure Policy helps orgs to > enfore organizational standards and to assess compliance at scale.
- Estimate the cost before making a migration to cloud is > TCO, and not Cost Management.
- You can access Compliance manageer from > Microsoft 365 compliance center.
- You CANNOT merge 2 subscriptions in Azure.
- Can you move a VM from one subscription to another? > Yes
- Manage ports accessing apps > NSG (Network Security Group)


