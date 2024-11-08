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