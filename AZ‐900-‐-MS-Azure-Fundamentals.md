https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/?practice-assessment-type=certification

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