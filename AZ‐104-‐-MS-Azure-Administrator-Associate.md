[AZ-104 - MS Azure Administrator Associate](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/?practice-assessment-type=certification)

## Prerequisites for Azure administrators

#### Introduction to Azure Cloud Shell - 6.11.2024

* Browser based: shell.azure.com
* Cloud Shell (PowerShell / Bash)
* CloudDrive
* Azure Storage File Share
* Cloud Shell Editor:  `code temp.txt` (only on Classic mode). You have also vim, emacs and others
* Packages by default: Linux tools, Azure tools, Text Editors, Source Control (git), Build tools, Containers (docker...), Databases (MySQL, Postgres...), Others (iPython, Cloud Foundry, Ansible, Chef...)
* Sessions expiring after 20 minutes

#### Introduction to Bash - 6.11.2024
* Bash - Bourne Again Shell / sh - Bourne Shell
* ls *.[jpJP]* - ls [a-z]* - ls [a-zA-Z]* / ls *\**
* ps -ef == ps aux
* w (who)
* sort < file.txt > sorted_file.txt
* kill -l
* you might want to kill it and immediately restart it. To do that, you could use a SIGHUP signal. >> kill -1 XXX

#### Introduction to PowerShell - 6.11.2024
- It operates on objects over text / It has cmdlets / It has many types of commands
- `$PSVersionTable` - `$PSVersionTable.PSVersion`
- cmdlets
  - `Get-Verb` - `Get-Command` - `Get-Help` -`Get-Member`
  - `Get-Command -Noun alias*` - `Get-Command -Verb Get -Noun alias*`

## Manage identities and governance in Azure

#### Understand Microsoft Entra ID - 6.11.2024
- By default, when you create a new Azure subscription by using a Microsoft account, the subscription automatically includes a new Microsoft Entra tenant named Default Directory.
- The term tenant in this context typically represents a company or organization that signed up for a subscription to a Microsoft cloud-based service. However, from a technical standpoint, the term tenant represents an individual Microsoft Entra instance. Within an Azure subscription, you can create multiple Microsoft Entra tenants.
- An Azure subscription must be associated with one, and only one, Microsoft Entra tenant. You can associate the same Microsoft Entra tenant with multiple Azure subscriptions.
- Microsoft Entra users and groups are created in a flat structure, and there are no OUs or GPOs.
- Microsoft Entra ID doesn't use Kerberos authentication; instead, it uses HTTP and HTTPS protocols such as SAML, WS-Federation, and OpenID Connect for authentication, and uses OAuth for authorization.
- Active Directory provides the core service of identity management. AD DS is the traditional on-premises solution, whereas Microsoft Entra ID is the cloud-based solution.

----

# AZ-104 Blended Learning Experience

## Intro - 7.1.25
- https://aka.ms/pathways
- Applied Skills: https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RW1bY3w
- There is also a AZ-104 4 days training (9am-5pm). This blended experience spans across 4 weeks.
- Teams and channels - I should see 6 channels
  - https://aka.ms/teamswebapp - I have my personal email configured as preferred in esi.microsoft.com. So I should use that email. It works now, connect with gmail address to see channels. To meetings I can connect with work address
- Meetings
  - Chalk talks - most important - lecture, demos... - recorded
  - Office hours - not recorded, reviews, quizes
  - Lab or Case Study - 
  - General tab - see schedule
    - Tuesday-Thursday 9-11, 15-17 
    - Friday 9-11
- https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/?practice-assessment-type=certification

# Chat Talk #1 Identity - 7.1.25
- Authentication (prove what/who you are) vs Authorization (what permissions I do have).
- Audit - To report what has done
- Microsoft Entra ID - Cloud-based identity provider - Repository of user identities
  + Devices, Other cloud, on-prem (AD DS), Azure
- Identity types: 
  + human(user) identities, 
  + Machine identities
    ++ Workload identities (container, VM)
- AD Domain Services - Hierarchical structure, query domain using LDAP, OU, GPO
- Entra ID - Flat structure (can't query using LDAP, instead SAML, OpenID).
- SAML - communicating Autht and Authz
- Tenant/Directory
- Licenses: MS Entra P1, MS Entra P2, M365, Free / E3, E5... - https://learn.microsoft.com/en-us/entra/fundamentals/licensing
- Types of identities: Cloud identities, Directory-Synchronized (on-prem), Guest/External identities
- Invite external users with email: B2B Collaboration
- The more information you have from a user, the better you can group, monitor....
- Groups (roles added there, instead of adding roles to individual users)
  - Security Groups (Assigned, Dynamic User, Dynamic Device)
  - Microsoft 365 Group (Assigned, Dynamic User)
  - We can add licenses to groups
- Membership types
  - Assigned (static)
  - Dynamic (rules, ie if country is Sweden, then assigned to this group)
- entra.microsoft.com // portal.azure.com
- Compliance access in Intune - i.e. checking if the device from where user is connecting is secure enough
- Types of devices (STUDY THIS PART)
  - Entra Joined device. MS Intune can be used to manage this device.
    - Organizational device, Win10/11(not home), account: org account
  - Registered device.
    - BYOD (Bring your own device), account: local, win10/11-macOS/android, intune, sso...
  - Hybrid Joined device - AD Domain Service
    - Win 8.1,10/11, Win server, group policy, org policies, account: AD work/school. Intune managed from Win10
- Self service password reset
- MS Entra Domain Services



- Azure roles vs Entra ID roles

## Labs - 8.1.25
- Cloudslice is a type of susbscription but with a lot of policies (name, location...)
- Lab 01 - not working - Create a new tenant: Name "First AAD"
  + Licenses skip
  + user pwd: az104-01a-aaduser1 / U*XSu@FM8E$ye8Yh
- Start with Lab 02 - RBAC. Check username/password specific for labs.
  + Skip steps 7,8
- It creates a new tenant (Umbrella)

- https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/

## Chalk talk Identities - 9.1.25
- Region (East-US): Usually 3 datacenters
- Power, cooling and network -> Independent datacenter.
- Latency within region datacenters must be less than 2ms
- Distance between any two regions needs to be greater than 300 miles. Natural disasters
- Zone = 1 or more datacenters
- Physical Datacenter Rack (CPU, Mem, Storage). Entry point is a Distributed Operating System. You communicate with it with ARM, JSON
- Subscription > Resource Group > Resource --- these can't be nested
  - Management Group on top to solve this. You can have Root Management Group+6 levels = 7 levels.
- RBAC:  Owner = Contributor + User Administrator. Also others like Reader, VM Reader...
  - Global Administrator applies to Tenant scope, while other roles appliy to MG, Subs, RG or Resources. Global Admin can elevate his own privileges to make himself User Access Administrator (toggle button on Entra ID). Then he can add Owner role over anything.
- Access Reviews (P2 feature of Entra ID): Review Roles and Permissions.
- Tenant is independent from MG, Subs and so on. Tenant has the identities of users and devices.
- Subscriptions: Free-tier, Student, Pay-as-you-go, Enterprise, CSP (Cloud Solution Provider)
- Tagging: describe at any level (MG, Sub, RG, Res).
  - Policy based Tags: 
- Policies: SKU Limit, Compliance, Location, Backup, (Locks)
  - Initiative: Group of multiple policies
    - Initiative can be scoped at all levels. Beware that once you define as Subs for example, then you can't go above (MG) later.
- Cost management 
  - Reducing costs:
    - BYOL (Bring-your-own-license)
    - Spot: reduced cost for spare capacity, but can dumped - 2nd class ticket
    - Reserved: Time commitment
  - Track costs:
    - Budget targets - set based on subscription, MG...
    - Monitoring alerts - like 50%, 80% of budget spent...
  - Pricing calculator (estimate for resource pricing) vs TCO (Total Cost of ownership - full project, migration..)
- You are not expected to write a script out of your head for the exam, but you may see an example of PowerShell script or a JSON fragment. Recognizing what wrong and right looks like.
- ARM templates: You can call ARM templates from another ARM template.

# Configure and manage virtual networks
https://learn.microsoft.com/en-gb/training/paths/az-104-manage-virtual-networks/

## Configure virtual networks - 13.1.25
- Virtual network > Subnets
- Each VN has its own CIDR blocks - Classless Inter-domain Routing
- The IP address space for a subnet must be specified by using CIDR notation.
- For each subnet, Azure reserves five IP addresses (usually 251 available). The first four addresses and the last address are reserved. i.e. 192.168.1.0 (subnet addr), 192.168.1.1 (gateway), 192.168.1.2/3 (DNS), 192.168.1.255 (broadcast). 
- Azure routes network traffic between all subnets in a virtual network, by default. You can also override the default to route traffic between subnets through a network **virtual appliance**. 
- You can limit access to Azure resources like an Azure storage account or Azure SQL database to specific subnets with a **virtual network service endpoint**.
- Each **network security group** contains rules that allow or deny traffic to and from sources and destinations.
- **Azure Private Link** provides private connectivity from a virtual network to Azure platform as a service (PaaS)
- Resources have public and private IP addresses
- IP address assignment
  - Dynamic -  addresses are assigned after a public IP address is associated to an Azure resource and is started for the first time.  Dynamic addresses can change if a resource such as a virtual machine is stopped (deallocated) and then restarted through Azure. The address remains the same if a virtual machine is rebooted or stopped from within the guest OS. When a public IP address resource is removed from a resource, the dynamic address is released.
  - addresses are assigned when a public IP address is created. Static addresses aren't released until a public IP address resource is deleted.
- SKU: Basic/Standard?

## Configure network security groups (NSGs) - 13.1.25
- You can assign a network security group to a subnet or a network interface
- A network security group can be associated multiple times.
- You can assign network security groups to a subnet and create a protected screened subnet (also referred to as a demilitarized zone or DMZ)
- Each subnet can have a maximum of one associated network security group.
- You can assign network security groups to a network interface card (NIC). Each network interface that exists in a subnet can have zero, or one, associated network security groups.
- Azure creates several default security rules within each network security group, including inbound traffic and outbound traffic. Examples of default rules include DenyAllInbound traffic and AllowInternetOutbound traffic.
- Priorities - When a rule has a low Priority value, the rule has a higher priority or precedence in terms of order processing.
- You can't remove the default security rules. You can override a default security rule by creating another security rule that has a higher Priority setting for your network security group.
- Azure defines three default inbound security rules for your network security group. These rules deny all inbound traffic except traffic from your virtual network and Azure load balancers.
- Azure defines three default outbound security rules for your network security group. These rules only allow outbound traffic to the internet and your virtual network.
- For inbound traffic, Azure first processes network security group security rules for any associated subnets and then any associated network interfaces. For outbound traffic, the process is reversed. Azure first evaluates network security group security rules for any associated network interfaces followed by any associated subnets.
- Effective Security Rules - If you have several network security groups and aren't sure which security rules are being applied, you can use the Effective security rules link in the Azure portal
- Application Security Groups - Application security groups work in the same way as network security groups, but they provide an application-centric way of looking at your infrastructure. You join your virtual machines to an application security group. Then you use the application security group as a source or destination in the network security group rules.

## Host your domain on Azure DNS - 13.1.25
- IPv6 is a relatively new standard and is intended to eventually replace IPv4. It consists of eight groups of hexadecimal numbers, each separated by a colon; for example: fe80:11a1:ac15:e9gf:e884:edb0:ddee:fea3. Many network devices are now provisioned with both an IPv4 and an IPv6 address. The DNS name server can resolve domain names to both IPv4 and IPv6 addresses.
- Azure DNS. In this instance, the DNS server acts as a start of authority (SOA) for your domain.
- The SOA (start of authority) and NS (Name server) records are created automatically when you create a DNS zone by using Azure DNS.
- Common record types:
  - A is the host record, and is the most common type of DNS record. It maps the domain or host name to the IP address.
  - CNAME is a Canonical Name record that's used to create an alias from one domain name to another domain name. If you had different domain names that all accessed the same website, you'd use CNAME.
  - MX is the mail exchange record. It maps mail requests to your mail server, whether hosted on-premises or in the cloud.
  - TXT is the text record. It's used to associate text strings with a domain name. Azure and Microsoft 365 use TXT records to verify domain ownership.
- Record sets - A record set allows for multiple resources to be defined in a single record.
- Azure DNS acts as the SOA for the domain.
- You can't use Azure DNS to register a domain name; you need to register it by using a third-party domain registrar.
- Private domains - Azure DNS lets you create private zones. These zones provide name resolution for virtual machines (VMs) within a virtual network and between virtual networks without having to create a custom DNS solution. Private zones allow you to use your own custom domain names rather than the Azure-provided names.
- Alias records sets can point to an Azure resource.
- As the domain owner, you need to sign in to the domain-management application provided by your domain registrar. In the management application, edit the NS record and change the NS details to match your Azure DNS name server details. Changing the NS details is called domain delegation. When you delegate the domain, you must use all four name servers provided by Azure DNS.
- As the domain owner, you need to sign in to the domain-management application provided by your domain registrar. In the management application, edit the NS record and change the NS details to match your Azure DNS name server details. Changing the NS details is called domain delegation. When you delegate the domain, you must use all four name servers provided by Azure DNS. > `nslookup -type=SOA wideworldimports.com`
- TTL: Represents the "time-to-live" as a whole unit, where 1 is one second. This value indicates how long the A record lives in a DNS cache before it expires.
- The apex domain is your domain's highest level. In our case, that's wideworldimports.com. The apex domain is also sometimes referred to as the zone apex or root apex. The @ symbol often represents the apex domain in your DNS zone records.
- An alias record allows you to link the zone apex (wideworldimports.com) to a load balancer. It creates a link to the Azure resource rather than a direct IP-based connection. So, if the IP address of your load balancer changes, the zone apex record continues to work.

## Chalk talk #3 Networking - 14.1.25
- Vnet must be in the same region as the resource you want to deploy
- Recommended to have first your Vnet and later the resource.
- 10.0.0.0/8 - means 8 bits allocated to vnet adress (10.x.x.x)
- Azure Bastion?
- Gateway subnet - only 1 per vnet - connects to on-prem devices, setting up what we call VPN Gateway
- Public IP (used by internet resources for inbound communication) / Private IP (comm between Azure resources)
  - SKU - Stock Keeping Unit
    - Basic (Dynamic or Static assignment)
      - Basic SKU is gonna be retired on Sept 20, 2025
      - If you stop a VM from Azure with Dynamic Public IP, when it's started again it will get a new IP.
    - Standard (Only Static assignment) - recommended always
      - You can deploy on Availability zones
- Highest priority for a NSG rule is 100. You can define from 100-4096???
  - Default rules are about 65000 priority 
- Initial domain name: onmicrosoft.com
- Verify domain contoso.com with txt record on Azure DNS and also on registrar

## Configure Azure Virtual Network Peering - 15.1.25
- After the networks are peered, the two virtual networks operate as a single network, for connectivity purposes.
  - Regional vs Global
  - You can create a global peering of virtual networks in any Azure public cloud region, or in any China cloud region.
  - Global peering of virtual networks in different Azure Government cloud regions isn't permitted.
  - After you create a peering between virtual networks, the individual virtual networks are still managed as separate resources.
  - Private network connections - Traffic between the virtual networks is kept on the Microsoft Azure backbone network.
  - When virtual networks are peered, you can configure Azure VPN Gateway in the peered virtual network as a transit point.
  - A virtual network can have only one VPN gateway.
  - To implement virtual network peering, your Azure account must be assigned to the Network Contributor or Classic Network Contributor role.
  - The second virtual network in the peering is referred to as the remote network.
  - Bidirectional
  - Your peering isn't successfully established until both virtual networks in the peering have a status of Connected.
  - For deployment with the Azure Resource Manager, the two primary status conditions are Initiated and Connected. For the classic deployment model, the Updating status condition is also used.. When you create the initial peering to the second (remote) virtual network from the first virtual network, the peering status for the first virtual network is Initiated.
  - Suppose you have three virtual networks: A, B, and C. You establish virtual network peering between networks A and B, and also between networks B and C. You don't set up peering between networks A and C. The virtual network peering capabilities that you set up between networks B and C don't automatically enable peering communication capabilities between networks A and C.
  - Hub and spoke network - When you deploy a hub-and-spoke network, the hub virtual network can host infrastructure components like a network virtual appliance (NVA) or Azure VPN gateway. All the spoke virtual networks can then peer with the hub virtual network. Traffic can flow through NVAs or VPN gateways in the hub virtual network.

## Manage and control traffic flow in your Azure deployment with routes - 15.1.25, 24.1.25
- Network virtual appliances (NVAs) are virtual machines that control the flow of network traffic by controlling routing. You'll typically use them to manage traffic flowing from a perimeter-network environment to other networks or subnets.
- Every subnet has the following default system routes: Unique to the virtual network, 0.0.0.0/0 (Internet), 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10 (None).
- Service chaining lets you override these routes by creating user-defined routes between peered networks.
- Virtual network gateway - Use a virtual network gateway to send encrypted traffic between Azure and on-premises over the internet and to send encrypted traffic between Azure networks.
- Virtual network service endpoint - Virtual network endpoints extend your private address space in Azure by providing a direct connection to your Azure resources.
- You have two options for implementing custom routes: create a user-defined route, or use Border Gateway Protocol (BGP) to exchange routes between Azure and on-premises networks.
  - User-defined routes - overriding default system routes, so traffic can be routed through firewalls or NVAs.
    - Service tags for user-defined routes:  A service tag represents a group of IP address prefixes from a given Azure service.
  - Border gateway protocol: A network gateway in your on-premises network can exchange routes with a virtual network gateway in Azure by using BGP. BGP is the standard routing protocol that's normally used to exchange routing information among two or more networks.
    - BGP offers network stability, because routers can quickly change connections to send packets if a connection path goes down.

- If multiple routes are available in a route table, Azure uses the route with the longest prefix match. For example, a message is sent to the IP address 10.0.0.2, but two routes are available with the 10.0.0.0/16 and 10.0.0.0/24 prefixes. Azure selects the route with the 10.0.0.0/24 prefix because it's more specific.
- If there are multiple routes with the same address prefix, Azure selects the route based on the type in the following order of priority: 1. User-defined routes, 2. BGP routes, 3. System routes

## Introduction to Azure Load Balancer - 24.1.25
- Public vs Internal (Private). An internal load balancer directs traffic to resources that are inside a virtual network or that use a VPN to access Azure infrastructure.
- Types: within vnet, cross-premises vnet, multi-tier applications, LOB applications.
- Each Load Balancer type can be used for inbound and outbound scenarios and scale up to millions of TCP and UDP application flows.
- Transport Layer OSI Model (layer 4)
- Load Balancer can't apply different rules based on internal traffic content because it operates at Layer 4 (transport layer) of the OSI model. If you need to manage traffic based on its Layer 7 (application layer) properties, you need to deploy a solution like Azure Application Gateway.
- Back-end pool - Load Balancer implements automatic reconfiguration to redistribute load across the altered number of instances when you scale instances up or down. For example, if you added two more VMs instances to the back-end pool, Load Balancer would reconfigure itself to start balancing traffic to those instances based on the already configured load balancing rules.
- Session persistance: allows you to ensure that traffic from a client computer interacting with Azure Load Balancer is always forwarded to the same server in the back-end pool.
- Health probe - determine the health status of the instances in the back-end pool.
  - TCP custom probe: This probe relies on establishing a successful TCP session to a defined probe port. 
  - HTTP or HTTPS custom probe: The load balancer regularly probes your endpoint (every 15 seconds, by default). The instance is healthy if it responds with an HTTP 200 within the timeout period (default of 31 seconds).
- High availability ports - A load balancer rule configured with protocol - all and port - 0 is called a high availability (HA) port rule. This rule enables a single rule to load balance all TCP and UDP flows that arrive on all ports of an internal standard load balancer.
- NAT rules 
  - Inbound: You can use load balancing rules in combination with Network Address Translation (NAT) rules. For example, you could use NAT from the load balancer's public address to TCP 3389 on a specific VM. This rule combination allows remote desktop access from outside of Azure
  - Outbound: An outbound rule configures Source Network Address Translation (SNAT) for all VMs or instances identified by the back-end pool. This rule enables instances in the back end to communicate (outbound) to the internet or other public endpoints.
- Azure Load Balancer is best suited for applications that require ultra-low latency and high performance.
- Azure provides other load-balancing solutions as alternatives to Azure Load Balancer, including Azure Front Door (site acceleration, layer 7), Azure Traffic Manager (DNS-based traffic load balancer, and Azure Application Gateway:
- If Adatum had applications that required web application firewall functionality, Azure Load Balancer wouldn't be an appropriate solution for the company.

## Introduction to Azure Application Gateway - 29.1.25
- Application Gateway provides features such as load balancing HTTP traffic and web application firewall. It provides support for TLS/SSL encryption of traffic between users and an application gateway and between application servers and an application gateway.
- Application Gateway provides features such as load balancing HTTP traffic and web application firewall. It provides support for TLS/SSL encryption of traffic between users and an application gateway and between application servers and an application gateway.
- Components: Front-end IP adress, listeners, routing rules
  - Application Gateway can't have more than one public IP address and one private IP address.
  - Listeners: A listener can be Basic or Multi-site. A Basic listener only routes a request based on the path in the URL. A Multi-site listener can also route requests using the hostname element of the URL.
- Load-balancing works with the OSI Layer 7 routing implemented by Application Gateway routing, which means that it load balances requests based on the routing parameters (host names and paths) used by the Application Gateway rules. In comparison, other load balancers, such as Azure Load Balancer, function at the OSI Layer 4 level and distribute traffic based on the IP address of the target of a request.
- Web application firewall: The web application firewall (WAF) is an optional component that handles incoming requests before they reach a listener. The web application firewall checks each request for many common threats based on the Open Web Application Security Project (OWASP). 
- Back-end pools: A back-end pool is a collection of web servers that can be made up of: a fixed set of virtual machines, a virtual machine scale-set, an app hosted by Azure App Services, or a collection of on-premises servers. Each back-end pool has an associated load balancer that distributes work across the pool. All the servers in the back-end pool should be configured in the same way, including their security settings.
  - If you're using Azure App Service to host the back-end application, you don't need to install any certificates in Application Gateway to connect to the back-end pool. All communications are automatically encrypted. Application Gateway trusts the servers because Azure manages them.
- Application Gateway Routing
  - There are two primary methods of routing this client request traffic: path-based routing and multiple-site routing.
    - Path-based routing sends requests with different URL paths to different pools of back-end servers. For example, you could direct requests with the path /video/* to a back-end pool containing servers that are optimized to handle video streaming, and direct /images/* requests to a pool of servers that handle image retrieval.
    - Multiple-site routing configures more than one web application on the same Application Gateway instance. In a multi-site configuration, you register multiple DNS names. Multi-site configurations are useful for supporting multitenant applications, where each tenant has its own set of virtual machines or other resources hosting a web application.
- TLS/SSL Termination: When you terminate the TLS/SSL connection at the application gateway, it offloads the CPU-intensive TLS/SSL termination workload from your servers. Also, you don’t need to install certificates and configure TLS/SSL on your servers.
  - If you need end-to-end encryption, Application Gateway can decrypt the traffic on the gateway by using your private key, then re-encrypt again with the public key of the service running in the back-end pool.
- Health probes - Health probes determine which servers are available for load-balancing in a back-end pool. 
- Connection draining allows you to deregister an instance in a back-end pool so that it doesn't receive any new traffic. Connection draining is useful in maintenance scenarios during which you want to gracefully remove traffic from a node.
- Autoscaling: Application Gateway supports autoscaling, and can scale up or down based on changing traffic load patterns. Autoscaling also removes the requirement to choose a deployment size or instance count during provisioning.
- Web sockets and HTTP/2 traffic: Application Gateway provides native support for the WebSocket and HTTP/2 protocols. The WebSocket and HTTP/2 protocols enable full duplex communication between a server and a client over a long-running TCP connection.
  -  These protocols have low overhead (unlike HTTP) and can reuse the same TCP connection for multiple request/responses resulting in a more efficient resource utilization.
- Other balancing solutions: Front Door (site acceleartion for web services; Layer 7), Traffic Manager (DNS-based traffic load balancer to distribute traffic across regions), Azure Load Balancer (high-performance, ultra low-latency, Layer 4, zone-redundant, works within a region rather than globally).
- 

## Chalk talk #4 Networking - 16.1.25
- Hub / Spoke vnets
  - Each vnet has at least 1 subnet
  - One VM in one subnet and another in another subnet (Same vnets) can communicate by default NSG 65xxx.
  - I can't peer vnets which share same address space. Plan networking to not to have conflicting address spaces
  - Peering is not transitive. hub<>spoke1 + spoke1<>spoke2 not equal to hub<>spoke2
  - Gateway subnet > Virtual network Gateway to enable communication to onprem, internet, etc. Centralizing Gateway settings.
  - Firewall
  - Bastion
- Load balancers
  - health probe just pings your resources regularly and checks if they respond
  - Sits on Layer 4 - Transport (OSI model)
  - Application Gateway sits on layer 7 - Application
- Network Virtual Appliance (NVA)

# AZ-104: Implement and manage storage in Azure
https://learn.microsoft.com/en-gb/training/paths/az-104-manage-storage/

## Configure Storage accounts - 20.1.25
- Storage account types:
  - Standard storage accounts are backed by magnetic hard disk drives (HDD). A standard storage account provides the lowest cost per GB. You can use Standard storage for applications that require bulk storage or where data is infrequently accessed.
  - Premium storage accounts are backed by solid-state drives (SSD) and offer consistent low-latency performance. You can use Premium storage for Azure virtual machine disks with I/O-intensive applications like databases.
  - Note: You can't convert a Standard storage account to a Premium storage account or vice versa. You must create a new storage account with the desired type and copy data, if applicable, to a new storage account.
- Azure Storage encrypts all data.
- Azure Storage Services:
  - Azure Blob Storage - You can access data from Azure Blob Storage by using the NFS protocol.
  - Azure Files - Shares can be accessed by using the Server Message Block (SMB) protocol and the Network File System (NFS) protocol. Multiple virtual machines can share the same files with both read and write access. You can also read the files by using the REST interface or the storage client libraries
  - Azure Queue Storage - Asynchronous loads. Queue messages can be up to 64 KB in size, and a queue can contain millions of messages.
  - Azure Table Storage: A service that stores nonrelational structured data (also known as structured NoSQL data). Schemaless design. In addition to the existing Azure Table Storage service, there's a new Azure Cosmos DB Table API offering that provides throughput-optimized tables, global distribution, and automatic secondary indexes.
- Storage account types:
  - Standard general-purpose v2 (all)
  - Premium block blobs (Blob storage) - smaller objects or requires low storage latency
  - Premium file shares - Enterprise/high performance applications. If you require support for both SMB and NFS.
  - Premium page blobs - Page blobs are ideal for storing index-based and sparse data structures, such as operating systems, data disks for virtual machines, and databases.
  - All storage account types are encrypted by using Storage Service Encryption (SSE) for data at rest.
- Replication Strategies
  - Locally redundant storage - 3 copies in same datacenter
  - Zone redundant storage - 3 copies in 3 availability zones (same region). Not available in all regions.
  - Geo redundant storage - 3 copies replicated to second datacenter in other region (6 copies) (LRS x 2). 16 9's durability. RA-GRS provides you with the option to read in second datacenter without need of failover.
  - Geo-zone redundant storage - ZRS replicated to LRS in second datacenter. 16 9's durability. You can do RA-GZRS.
- Access storage 
  - Your storage account name forms the subdomain portion of the URL address. The combination of the subdomain and the domain name, which is specific to each service, forms an endpoint for your storage account.
    - mystorageaccount.blob.core.windows.net/mycontainer/myblob
    - mystorageaccount.table.core.windows.net
    - mystorageaccount.queue.core.windows.net
    - mystorageaccount.file.core.windows.net
  - Custom domains: Direct mapping (CNAME) vs Intermediary domain mapping (minor downtime - asverify: recognize without modifying DNS record, then modify DNS record with no downtime.)
- Secure storage endpoints
  - In the Azure portal, each Azure service requires certain steps to configure the service endpoints and restrict network access. To access these settings for your storage account, you use the Firewalls and virtual networks settings.
  - The service endpoints for a storage account provide the base URL for any blob, queue, table, or file object in Azure Storage. Use this base URL to construct the address for any given resource.
  - Be sure to test the service endpoint and verify the endpoint limits access as expected.

## Configure Azure Blob Storage - 20.1.25
- All blobs must be in a container. A container can store an unlimited number of blobs. An Azure storage account can contain an unlimited number of containers.
- Public access level: The access level specifies whether the container and its blobs can be accessed publicly. By default, container data is private and visible only to the account owner. 
- Access tiers: 
  - Hot: highest storage costs, but the lowest access costs. Availability 99.9%, on RA-GRS 99.99%. Latency access milliseconds.
  - Cool: data that remains in the Cool tier for at least 30 days. This content shouldn't be viewed frequently, but it needs to be immediately available. Storing data in the Cool tier is more cost-effective. Availability 99%, on RA-GRS 99.9%. Latency access milliseconds.
  - Cold: intended for data that can remain in the tier for at least 90 days. Availability 99%, on RA-GRS 99.9%. Latency access milliseconds.
  - Archive: offline tier that's optimized for data that can tolerate several hours of retrieval latency. Data must remain in the Archive tier for at least 180 days or be subject to an early deletion charge. Availability 99%, on RA-GRS 99.9%. Latency access hours.
- Add blob lifecycle management rules
  - Transition blobs to a cooler storage tier (Hot to Cool, Hot to Archive, Cool to Archive) to optimize for performance and cost.
- Determine blob object replication - Object replication copies blobs in a container asynchronously according to policy rules that you configure.
  - For each rule, you create If - Then block conditions to transition or expire data based on your specifications
  - Object replication requires that blob versioning is enabled on both the source and destination accounts.
  - Blob object replication doesn't support blob snapshots.
- Upload blobs
  - Block blobs. A block blob consists of blocks of data that are assembled to make a blob. Most Blob Storage scenarios use block blobs. Block blobs are ideal for storing text and binary data in the cloud, like files, images, and videos.
  - Append blobs. An append blob is similar to a block blob because the append blob also consists of blocks of data. The blocks of data in an append blob are optimized for append operations. Append blobs are useful for logging scenarios, where the amount of data can increase as the logging operation continues.
  - Page blobs. A page blob can be up to 8 TB in size. Page blobs are more efficient for frequent read/write operations. Azure Virtual Machines uses page blobs for operating system disks and data disks.
  - Tools: 
    - Azure Storage Explorer
    - AzCopy: An easy-to-use command-line tool for Windows and Linux. 
    - Azure Data Box Disk: A service for transferring on-premises data to Blob Storage when large datasets or network constraints make uploading data over the wire unrealistic.
    - Azure Import/Export: A service that helps you export large amounts of data from your storage account to hard drives that you provide and that Microsoft then ships back to you with your data.
- Determine Blob Storage pricing: performance, data access, transaction, geo-replication data transfer, outbound data transfer, changes to storage tier. transaction: per-gigabyte basis.

## Configure Azure Storage Security - 20.1.25
- Encryption at rest. Storage Service Encryption (SSE) with a 256-bit Advanced Encryption Standard (AES) cipher encrypts all data written to Azure Storage. 
- Encryption in transit. Keep your data secure by enabling transport-level security between Azure and the client. Always use HTTPS to secure communication over the public internet. 
- Disk encryption. For virtual machines (VMs), Azure lets you encrypt virtual hard disks (VHDs) by using Azure Disk Encryption. This encryption uses BitLocker for Windows images, and uses dm-crypt for Linux. Azure Key Vault stores the keys automatically to help you control and manage the disk-encryption keys and secrets.
- Shared access signatures. Delegated access to the data objects in Azure Storage can be granted by using a shared access signature (SAS).
- Create shared access signatures
  - A shared access signature (SAS) is a uniform resource identifier (URI) that grants restricted access rights to Azure Storage resources. SAS is a secure way to share your storage resources without compromising your account keys. You grant them access to a resource for a specified period of time.
  - A SAS for a blob might grant read and write permissions to that blob, but not delete permissions.
- Azure Storage Encryption
  - In the Azure portal, you configure Azure Storage encryption by specifying the encryption type. You can manage the keys yourself, or you can have the keys managed by Microsoft.
  - Infrastructure encryption. Infrastructure encryption can be enabled for the entire storage account, or for an encryption scope within an account. When infrastructure encryption is enabled for a storage account or an encryption scope, data is encrypted twice—once at the service level and once at the infrastructure level—with two different encryption algorithms and two different keys.
  - Platform-managed keys. Platform-managed keys (PMKs) are encryption keys generated, stored, and managed entirely by Azure. Customers don't interact with PMKs. The keys used for Azure Data Encryption-at-Rest, for instance, are PMKs by default.
  - Customer-managed keys. Customer managed keys (CMK), on the other hand, are keys read, created, deleted, updated, and/or administered by one or more customers. Keys stored in a customer-owned key vault or hardware security module (HSM) are CMKs. Bring Your Own Key (BYOK) is a CMK scenario in which a customer imports (brings) keys from an outside storage location.
    - For your Azure Storage security solution, you can use Azure Key Vault to manage your encryption keys. The Azure Key Vault APIs can be used to generate encryption keys. You can also create your own encryption keys and store them in a key vault.
    - Customer-managed keys can be used with Azure Storage encryption. You can use a new key or an existing key vault and key. The Azure storage account and the key vault must be in the same region, but they can be in different subscriptions.

## Configure Azure Files - 20.1.25
- Almost unlimited storage. A single Azure file share can store up to 100 tebibytes (TiB) of files, and a file can be up to 4 TiB in size. The files are organized in a hierarchical folder structure in the same way as on on-premises file servers.
- Previous versions and backups. You can create Azure file share snapshots that integrate with the Previous Versions feature in File Explorer. You can also use Azure Backup to back up Azure file shares.
- Azure file shares don't support both the SMB and NFS protocols on the same file share, although you can create SMB and NFS Azure file shares within the same storage account.
- Tiers: Standard (HDD, deploys on General purpose Storage Account / LRS,ZRS,GRS,GZRS in all Azure regions) vs Premium (SSD, only in File Storage Account kind, LRS, ZRS, not available in all regions).
- Authentication: Identity-based over SMB, Access key (older), SAS token
- SMB 
  - Open port TCP/445. If you can't, you need VPN or ExpressRoute connection and expose private endpoints.
  - Enable secure transfer (https enforced).
- File Share snapshots
  - The Azure Files share snapshot capability is provided at the file share level.
  - Incremental
  - If you delete a file share that has share snapshots, all of its snapshots are deleted along with the share.
- Soft delete for Azure Files
  - Soft delete for file shares is enabled at the file share level.
  - Soft delete provides a retention period between 1 and 365 days.
- Azure Storage Explorer
  - Azure Storage Explorer is a standalone application that makes it easy to work with Azure Storage data on Windows, macOS, and Linux. 
  - Manage local storage by using the Azure Storage Emulator.
- Access keys provide access to the entire storage account. You're provided two access keys so you can maintain connections by using one key while regenerating the other. When you regenerate your access keys, you must update any Azure resources and applications that access this storage account to use the new keys. This action doesn't interrupt access to disks from your virtual machines.
- Azure File Sync
  - Azure File Sync enables you to cache several Azure Files shares on an on-premises Windows Server or cloud virtual machine.
  - Cloud tiering is an optional feature of Azure File Sync. Frequently accessed files are cached locally on the server while all other files are tiered to Azure Files based on policy settings.

# AZ-104: Deploy and manage Azure Compute Resources
https://learn.microsoft.com/en-us/training/paths/az-104-manage-compute-resources/

## Introduction to Azure virtual machines - 21.1.25
- Availability is the percentage of time a service is available for use.
- An Availability Zone is a physically separate zone, within an Azure region. There are three Availability Zones per supported Azure region. Each Availability Zone has a distinct power source, network, and cooling.
- Azure Site Recovery replicates workloads from a primary site to a secondary location.
- Azure Backup uses several components that you download and deploy to each computer you want to back up.
- Azure Backup uses a Recovery Services vault for storing the backup data.

## Configure virtual machine availability - 21.1.25
- Microsoft doesn't automatically update your virtual machine operating system or other software. You have complete control and responsibility for those updates. However, the underlying software host and hardware are periodically patched to ensure reliability and high performance
- Availability sets
  - A virtual machine can only be added to an availability set when the virtual machine is created. To change the availability set for a virtual machine, you need to delete and then recreate the virtual machine.
  - Update domains
    - By default, there are five (non-user-configurable) update domains.
    - You can configure up to 20 update domains.
  - Fault domains
- Availability Zones
  - An availability zone in an Azure region is a combination of a fault domain and an update domain.
- Vertical Scaling (up/down) vs Horizontal Scaling (out/in)
  - Vertical scaling also usually requires a virtual machine to stop and restart, which can temporarily limit access to applications or data.
  - When operating in the cloud, horizontal scaling is more flexible. A horizontal scaling implementation allows you to run potentially thousands of virtual machines to manage changes in workload and throughput.
- Scale Sets
  - Azure Virtual Machine Scale Sets are an Azure Compute resource that you can use to deploy and manage a set of identical virtual machines.
  - When you implement Virtual Machine Scale Sets and configure all your virtual machines in the same way, you gain true autoscaling.
  - The process of adding and removing machines can be manual or automated, or a combination of both.
  - Virtual Machine Scale Sets support up to 1,000 virtual machine instances. If you create and upload your own custom virtual machine images, the limit is 600 virtual machine instances.
  - Orchestration mode: Choose how the scale set manages the virtual machines. In flexible orchestration mode, you manually create and add a virtual machine of any configuration to the scale set. In uniform orchestration mode, you define a virtual machine model and Azure generates identical instances based on that model.
  - VM Architecture. Arm64-based VMs provide up to 50% better price-performance than comparable x64 VMs.
  - Spreading algorithm: The spreading algorithm determines how VMs in the scale set are balanced across fault domains. With max spreading, VMs are spread across as many fault domains as possible in each zone. With fixed spreading, VMs are always spread across exactly five fault domains. In the case where fewer than five fault domains are available, a scale set using "Max spreading" completes, while a scale set using "Fixed spreading" fails. For this reason, Microsoft recommends using Max spreading for your implementation.
  - Autoscaling
    - Consider automatic adjusted capacity. You can create autoscaling rules to define the acceptable performance for a positive customer experience. When the defined thresholds are met, the autoscale rules act to adjust the capacity of your Virtual Machine Scale Sets implementation.
    - Consider scale out, scale in, scheduled events, overhead.
    - When you create an Azure Virtual Machine Scale Sets implementation in the Azure portal, you can enable manual or autoscaling. For optimal performance, you should define a minimum, maximum, and default number of virtual machine instances to use.

## Chalk talk #4 - 21.1.25
- VM Sizes
  - Family          / CPU:Mem / Name
  - General Purpose / 1:4 / A-D
  - Memory optimized / 1:8 / E
  - Computing optimized / 1:2 / F
  - GPU optimized /      / N
  - Features: s - premium storage capable
- Availability
  - Single VM: 99.9%
  - Availability Set: 99.95%
  - Availability Zone: 99.99%

- Some numbers:
  - < 2ms,, 300 miles away
- Usage patterns:
  - Steady/predicatable: Scale vertically based on demand (there is downtime/restart)
  - Variable: vmss (Scale Sets). Works on automated triggers (i.e. CPU higher than x during 10 minutes). Platform only allows % CPU, but you could do from I/o throughput from monitoring tools.
    - Min 1, max 1000 vms.
    
- Cost savings:
  - Save $ : Spot instances on scale sets. These are spare  resources which AZ can pull at any time. On SS is a good option
  - Hybrid benefits - BYOD / (licensing)
  - Reserved instances
  - Enterprise Agreement
  - Auto shutdown
  - Disks

- Extensions + applications: install or run script on boot
- Disks
  - Standard HDD, Standard SSD, Premium SSD.... Premium SSD v2.... Ultra Disk
  - Maximize number of disks of a VM increase IOPS. ie. pool of P30s together, rather than one P70. Striping.
  - Issues on networking: common that the real problem are disks or VM sizes. Usually storage.
  - Pxx SSDs, Sxx HDDs
  - You can't shrin disks, you need to create a new one smaller and copy content there.
  - HDD 500IOPS, 50mb/second : not in prod usually
  - Prod usually premium SDDs

## Configure Azure App Service plans - 22.1.25
- Number of VM instances: Currently ranges from three to 30.
- App Service Plans: Shared (free and shared), dedicated (Basic, Standard, Premium, PremiumV2, PremiumV3), isolated (Isolated, IsolatedV2)

## Configure Azure App Service - 22.1.25
- Name: The name for your app must be unique. The name identifies and locates your app in Azure. An example name is webappces1.azurewebsites.net. You can map a custom domain name, if you prefer to use that option instead.
- Publish: App Service hosts (publishes) your app as code or as a Docker Container.
- Deployment Slots: When you deploy your web app, web app on Linux, mobile backend, or API app to Azure App Service, you can use a separate deployment slot instead of the default production slot.
  - Deployment slots are available in the Standard, Premium, and Isolated App Service pricing tiers. Your app needs to be running in one of these tiers to use deployment slots.
  - Consider validation. You can validate changes to your app in a staging deployment slot before swapping the app changes with the content in the production slot.
- Security
  - Allow only authenticated requests. Redirect all anonymous requests to /.auth/login/<provider> for the provider you choose.
  - Logging and tracing.
- Custom domain names - by default xxx.azurewebsites.net
- Backup and Restore (Standard or Premium tier App Service plan)
- Azure Application Insights: feature of Azure Monitor

## Configure Azure Container Instances - 22.1.25
- Container-based virtualization allows you to virtualize the operating system. This approach lets you run multiple applications within the same instance of an operating system, while maintaining isolation between the applications. The containers within a virtual machine provide functionality similar to that of virtual machines within a physical server.
- Containers run the user mode portion of an operating system and can be tailored to contain just the needed services for your app. This approach helps you use fewer system resources.
- If a cluster node fails, the orchestrator on another cluster node rapidly recreates any containers running on the node.
- Azure Container Instances offers the fastest and simplest way to run a container in Azure, without having to manage any virtual machines and without having to adopt a higher-level service. 
- All containers are created from container images. A container image is a lightweight, standalone, executable package of software that encapsulates everything needed to run an application. When you create a container image, it becomes a portable unit that can run consistently across different computing environments. 
- Fast startup times. Containers can start in seconds without the need to provision and manage virtual machines.
- The top-level resource in Azure Container Instances is the container group. A container group is a collection of containers that get scheduled on the same host machine. The containers share a lifecycle, resources, local network, and storage volumes.
- A container group is similar to a pod in Kubernetes. A pod typically has a 1:1 mapping with a container, but a pod can contain multiple containers. The containers in a multi-container pod can share related resources.
- There are two common ways to deploy a multi-container group: Azure Resource Manager (ARM) templates and YAML files (recommended when deployment contains only container instances).
- Azure Container Apps is a serverless platform that allows you to maintain less infrastructure and save costs while running containerized applications. 
- Azure Container Apps doesn't provide direct access to the underlying Kubernetes APIs. If you would like to build Kubernetes-style applications and don't require direct access to all the native Kubernetes APIs and cluster management, Container Apps provides a fully managed experience based on best-practices
- Azure Container Instances (ACI) can be managed in several ways. Azure Container Apps (ACA) is one way, and Azure Kubernetes Service (AKS) is another

## Chalk talk #5 - Storage
- Mirroring doesn't make sense on Azure, because Azure manage disks already mirror data in 3 places.
- Striping is interesting because you increase IOPS (3 disks striping @500 IOPS = 1500 IOPS)
- LRS (Locally redundant replication) - minimum price. Protects you from disk failure. Synchronous.
- ZRS (3 copies on 3 zones, same region). Protects you at a datacenter level. Synchronous.
- GRS (3 copies on local zone), then async replication to other 3 copies in other datacenter more than 300 miles away
  - Up to 15 minutes to perform a failover to restore your data from target datacenter.
  - If you have RA-GRS you have possibility to trigger the failover yourself.
- GZRS (3 copies on 3 zones, same region, then async replication to other region/only 1 datacenter)
- Storage accounts are global/unique names.
- Blob structure relies on containers (Flat namespace) - https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/data-storage#azure-storage-blobs, vs Data Lake(Hierarchical namespace, Access Control Lists) - https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/data-storage#data-lake-storage-gen2
- GPv2 standard
- Premium block blobs - low latency 
- Premium page blobs - 
- Primium file shares
* Premium usually means low latency
- Data protection:
  - Locks: Read only (can't modify, can't delete) / Delete (can't delete)
  - Encryption
    - By default (MSFT Managed) vs Customer Managed (Key Vault). MSFT managed allows a MS engineer to actually decrypt data in case of need. Not happening with Customer Managed.
  - Soft delete - snapshot 14 days (1-365). Snapshots do take space, so you don't see cost reduction until soft delete is completed. You can change policy to force deletion.
  - Account keys - Godlike access
  - SAS - Granular access
- You can't change the account kind (standard, premium..) but you can change a lot of other things after creation.
- Files > transaction optimized
- Access tiers (capacity and Transaction rate)
  - Hot: Cap $$$ / Tx $. Default and makes sense due to Tx in Cold. retention (minimum viable increment) 0 days
  - Cool: Cap $$ / Tx $$. Retention 30 days
  - Cold: Cap $ / Tx $$$. retention 90 days
  - Archive: Cap c / Tx $$$$$. If you want to expedite, start paying $500. needs rehydrated before making use of it. Waiting time. Not live. Retention 180 days
  - Retentions: if I change from cold to cool after 30 days, I can do it, but I'll still pay 60 days for cold tier.
  - Lifecycle management rules: Created/modified (date) then hot>cool

- Transaction cost is for moving blobs between access tiers. Cold-> Hot etc. Also deleting a blob in Cool (as example) before the 90 days have expired will incur a cost. If a blob is explicitly moved to the cool or cold tier and then moved to the archive tier, the early deletion charge applies. All info on this link: Access tiers for blob data - https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview
has context menu
- Takes up to 15 hours for a blob in archive to be rehydrated

# Monitor and Backup Azure resources

## Introduction to Azure backup - 27.1.25
- Recovery Time Objective (RTO) is the target time within which a business process must be restored after a disaster occurs to avoid unacceptable consequences. 
- Recovery Point Objective (RPO) is the maximum amount of data loss, measured in time, that your organization can sustain during an event.
- Your organization has an RPO of one hour for your customer database, which means you perform backups every hour. If a data-loss incident occurs, you lose not more than one hour of data. When you set RTO to three hours, then if a system failure occurs, you aim to restore access to the database within three hours to minimize the impact on operations.
- Data Plane - Access Tiers: There are three access tiers where the backups could be stored: Snapshot tier, Standard tier, Archive tier
- Data Plane - Availability and Security: The backup data is replicated across zones or regions, based on the redundancy the user specifies. LRS,GRS,ZRS.
- Management Plane – Recovery Services vault/Backup vault and Backup center: The vault provides an interface for the user to interact with the backup service.
- For on-premises Windows machines, you can back up directly to Azure with the Azure Backup Microsoft Azure Recovery Services (MARS) agent. Alternatively, you can back up these Windows machines to a backup server, perhaps a System Center Data Protection Manager (DPM) or Microsoft Azure Backup Server (MABS). You can then back that server up to a Recovery Services vault in Azure.
- If you're using Azure VMs, you can back them up directly. Azure Backup installs a backup extension to the Azure VM agent that's running on the VM, which allows you to back up the entire VM. If you only want to back up the files and folders on the VM, you can do so by running the MARS agent.
- Azure Backup stores backed-up data in vaults: Recovery Services vaults and Backup vaults. A vault is an online-storage entity in Azure that's used to hold data such as backup copies, recovery points, and backup policies.
- Azure Backup supports full backups and incremental backups. Azure Backup also supports SQL Server backup types. 
- Azure Backup doesn’t support cross-region backup for most workloads. However, it does support cross-region restore in a paired secondary region.
- Backup center simplifies data protection management at-scale by allowing you to discover, govern, monitor, operate, and optimize backup management, all from one unified console.

## Protect your virtual machines by using Azure Backup
- Both Azure Backup and Azure Site Recovery aim to make the system more resilient to faults and failures, but they use two different approaches. The primary goal of Backup is to maintain copies of stateful data that allow you to go back in time. Site Recovery, however, replicates the data in almost real time and allows for a failover.
- If there are issues like network or power outages, you can use availability zones. For a region-wide disaster (such as natural disasters), Site Recovery is used. Backups are used in cases of accidental data loss, data corruption, or ransomware attacks.
- No internet connectivity required: When you use Azure VMs, all the data transfer happens only on the Azure backbone network without needing to access your virtual network. So no access to any IPs or fully qualified domain names (FQDNs) is required.
- Soft delete: With soft delete, the backup data is retained for 14 more days even after the deletion of the backup item. This retention protects against accidental deletion or malicious deletion scenarios, allowing the recovery of those backups with no data loss
- Depending on how the snapshot is taken and what it includes, you can achieve different levels of consistency:
  - Application consistent: You can get complete consistency for the VM and all running applications.
  - File system consistent: If VSS fails on Windows, or the pre and post scripts fail on Linux, Azure Backup still creates a file-system-consistent snapshot. During a recovery, no corruption occurs within the machine. But installed applications need to do their own cleanup during startup to become consistent.
  - Crash consistent: This level of consistency typically occurs if the VM is shut down at the time of the backup. No I/O operations or memory contents are captured during this type of backup. This method doesn't guarantee data consistency for the OS or app.
- Currently, the VM backup can be triggered daily or weekly, and can be stored for multiple years. The backup policy supports two access tiers: snapshot tier and the vault tier. By using the Enhanced policy, you can trigger hourly backups.
- Selective disk backup: Azure Backup provides Selective Disk backup and restore capability using Enhanced policy. 
- Instant restore: Snapshot tier: All the snapshots are stored locally for a maximum period of five days, in what is called the snapshot tier.
- Vault tier: All snapshots are additionally transferred to the vault for more security and longer retention. At this point, the recovery point type changes to "snapshot and vault."
- Backup extensions: VM Snapshot (Windows), VM SnapshotLinux (Linux) 
- Snapshot data might not be immediately copied to the vault. It might take several hours at peak times. Total backup time for a VM is less than 24 hours for daily backup policies.
- You can additionally enable vault encryption with customer-managed keys (CMK). By using Enhanced soft delete for a Recovery Services vault, you can protect backups from deletion. You can also keep Enhanced soft delete always on to prevent turning it off, thus protecting your backups from accidental deletion or from malware attacks.
- Restore a enrypted Virtual Machine. Limitations:
  - Azure Backup supports only standalone key encryption. Any key that's part of a certificate isn't currently supported.
  - File-level or folder-level restores aren't supported with encrypted VMs. To restore to that level of granularity, the entire VM has to be restored. You can then manually copy the file or folders.
  - The Replace existing VM option isn't available for encrypted VMs.

## Introduction to Azure Monitor - 27.1.25
- Kusto Query Language (KQL), a powerful query language that's optimized for ad-hoc queries, data exploration, and near-real time analysis of large volumes of data streamed from multiple sources.
- You can add the visualizations you create in Azure Monitor to Azure dashboards, which let you combine different kinds of data into a single pane in the Azure portal.
- Azure Monitor metrics, Azure MOnitor logs
  - You can send custom metrics to Azure Monitor via the Azure Monitor Agent, other agents and extensions, or directly to the Azure Monitor REST API.
  - Prometheus metrics: Azure Monitor managed service for Prometheus collects metrics from Azure Kubernetes Service (AKS) or other Kubernetes clusters. Prometheus metrics share some characteristics with platform and custom metrics, but have different features to support open-source analysis and alerting tools like PromQL and Grafana.
- Azure Monitor Insights, visualizations and actions
  - Application insights, Container insights, VM insights, Network insights
  - Visualizations
    - Power BI and Grafana aren't officially part of Azure Monitor, but are core integrations to tell the monitoring story.
    - Workbooks, Dashboards, Power BI, Grafana
  - Actions: AIOps, Alerts and actions, Autoscale.

## Improve incident reponse with Azure Monitor alerts - 27.1.25
- Azure Monitor receives data from target resources like applications, operating systems, Azure resources, Azure subscriptions, and Azure tenants.
- The nature of the resource defines which data types are available. A data type can be a metric, a log, or both a metric and a log.
- 3 signal types to monitor your environment: Metric, Activity log (Azure resources change state), log
- Alert rules: Resource (target), Condition (signal type and logic), Actions, Alert details(name, description + severity[5 levels])
- Alert condition: Fired, Resolved (after fixed on underlying resource).
- For metric alerts, there's another factor to define: the condition type. It can be static or dynamic (look-back period, number of violations)
- Dimensions: Azure Monitor supports dimensions, which enable monitoring data to be supplied from multiple target instances.
- Azure Monitor supports creating metric alerts that, like dimensions, monitor multiple resources. Scaling is currently limited to Azure virtual machines. However, a single metric alert can monitor resources in one Azure region.
- Log search alert: Log query, time period, frequency, threshold.
- Log search results are one of two types: number of records or metric measurement.
- Azure Monitor, Azure Service Health, and Azure Advisor use action groups to notify users about the alert, and to take an action when an alert is fired. An action group is a collection of notification preferences and actions that are executed when the alert is fired. You can run one or more actions for each triggered alert.
  - Once you create an action group, you can reuse that action group as often as you want. For example, after you create an action to email your company's operations team, you can add that action group to all service-health events.
- Use alert processing rules to override the normal behavior of a fired alert by adding or suppressing an action group. You can use alert processing rules to add action groups or remove (suppress) action groups from your fired alerts. Alert processing rules are different from alert rules. Alert rules trigger alerts when a condition is met in your monitored resources. Alert processing rules modify the alerts as they're being fired.

## Chalk talk #7 - Compute - Containers - 28.1.25
- App Service
  - App Service Plan: compute, SKU (billing), Domain, Region.
    https://learn.microsoft.com/en-gb/training/paths/az-104-manage-compute-resources/
    - VM Size, Features, cost
    - Shared options(Free, Shared) - Dedicated compute (Basic, Standard, Premium) - Isolated (Isolated) 
      - Staging slots (none on shared, 5 on std, 20 on premium): things that are not in production
  - Can have different apps.
  - You can buy a custom domain directly within Azure App Service! (through godaddy)
    - But Not from DNS Domain Service!

- Container Instances
  - Storage - can have File Shares (shared by multiple servers) and Azure Disks (local storage)

- Containers Apps
  - For microservices: independent development and deployment.
  - Scaling, event-driven

- AKS (Azure Kubernetes Service) - K8S

- Dapr vs KEDA:
  - Dapr (Distributed Application Runtime) simplifies building and managing microservices
  - KEDA (Kubernetes Event-Driven Autoschaling) ensures app scales on demand

## Analyze your Azure infrastructure by using Azure Monitor logs - 29.1.25
- Enabling diagnostics: For some resources, such as Azure SQL Databases, you'll receive full information about a resource only after you've enabled diagnostic logging for it. You can use the Azure portal, the Azure CLI, or PowerShell to enable diagnostics.
- Adding an agent: For virtual machines, you can install the Log Analytics agent and configure it to send data to a Log Analytics workspace. This agent increases the amount of information that's sent to Azure Monitor.
- Data Collector API: Your developers might also want to send data to Azure Monitor from custom code such as a web app, an Azure function, or a mobile app.
- Azure provides an analysis engine and a rich query language. You can write a log query with the Kusto query language, which Azure Data Explorer also uses.
- Azure Monitor provides tiles that you can add to dashboards; for example, you might use a tile to display a Kusto query's results in a dashboard.
- Kusto lang
  - The data then flows through a set of data-transformation operators that are bound together with the pipe (|) delimiter.
  - The Kusto query language that Azure Monitor uses is case-sensitive. Language keywords are typically written in lowercase. When you're using names of tables or columns in a query, make sure to use the correct case.
  - Data sources: Events, Heartbeat, SecurityEvent, AppEvents...
  - In addition to writing queries from scratch, the operations team can also take advantage of predefined queries in Azure Logs that answer common questions related to their resources' health, availability, usage, and performance.

## Introduction to Azure Network Watcher - 29.1.25
- Performance of infrastructure as a service (IaaS) resources in Microsoft Azure. Network Watcher isn't designed or intended for PaaS monitoring or Web analytics.
- 3 major sets of tools and capabilities: 
  - Monitoring: Topology, Connection monitor (hybrid)
  - Network diagnostic: IP flow verify, NSG diagnostics, Next hop, Effective security rules, Connection troubleshoot, Packet capture, VPN troubleshoot
  - Traffic: Flow logs, traffic analytics
- To use Connection Monitor for monitoring, you need to install monitoring agents on the hosts that you monitor.
- Network Watcher tools provide intermediate levels of network diagnostic functionality. These tools don't provide some of the advanced features available in some third-party tools. If your organization needs access to this advanced functionality, you might need to deploy a third-party tool that includes this advanced functionality to accomplish your diagnostic goals.

## Chalk talk #8 Backup and Monitoring - 30.1.25
- Recovery Services Vault (VMs...) vs Backup Vault(Share Files, blobs, SQL...)
- Maximum of 99 years retention period in Recovery Service vault.
- Tiers: snapshot, vault-standard tier, archive tier.
- In reality there is NO tape technology in azure infrastructure. it is just highly compressed.
- Soft delete. Can be ranging from 14 to 180 days (6 monthys). Undelete operation available in meanwhile.
- Redundanty: LRS, ZRS, GRS
- Agents: MARS (Win/Linux, VMWare, Hyper-V..) vs MABS (SQL and all, more advanced, you need a server, you need Azure subscription, more granularity, no support for Oracle, no support for Tape backups).
- Site Recovery: replications to other regions (i.e. to save from outage in a full region). It needs to be in different RG and different Region (source region and target region). Same private IP as the source. Test failover. 
- Azure Monitor
  - Metric, Activity Log, Log
  - Alert rule: Resource, Condition, Action, Alert details

## Wrap up session - 31.1.25
- Labs overview: https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/
- Jaspar touched Azure a lot, didn't study much but passed barely. If you don't have experience, get hands-on labs
- On demand instructor-led Training Series  >> https://learn.microsoft.com/en-us/shows/on-demand-instructor-led-training-series/
- Videos on Microsoft Learn Shows (John Savill) >> https://www.youtube.com/channel/UCpIn7ox7j7bH_OFj7tYouOQ
- AZ-305 (Azure Architect) is the natural path. Jaspar mentioned AI-102: Azure AI Engineer Associate. as very interesting certificate for bradening skillset. For career development
- Take exams blindly without studying to see... as they are for free
- https://esi.microsoft.com/
- Couple days before certification - https://learn.microsoft.com/en-us/shows/exam-readiness-zone
- Book exam and if you need, you can reschedule 24 hours in advance.
- 40-60 questions in exam. The more they appear, the easiest they are.
- Scenario questions: Jaspar skip to the last two sentences or to the question directly. Then check in scenario what is relevant. Those scenarios are recycled, so they contain a lot of irrelevant information!!
- Breaks are allowed during proctored exams, but time continues.