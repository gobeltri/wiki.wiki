https://learn.microsoft.com/en-us/training/paths/power-plat-fundamentals/

## Describe the business value of the Microsoft Power Platform - 26.11.24
- GPT: Generative Pretrained Transformers
- Managed Environments are selected, secure, and isolated environments within Power Platform. Managed Environments allow organizations to build, test, and deploy applications while maintaining control over data and resources.
- Dynamics 365: set of intelligent business applications that help organizations run their entire business and deliver greater results through predictive, AI-driven insights. 
  - ERP: Enterprise Resource Planning
  - Customer Service.

## Identify foundational concepts of Microsoft Power Platform - 26.11.24
- Each environment allows you to providsion one MS Dataverse database. Each env is created under a MS Azure Active Directory (Azure AD) tenant. Env is also bound to geographic location. DB and any items are created in that geo location.
  - Env: dev, test, prod.
- Power Platform Admin Center
  - Https://admin.powerplatform.microsoft.com
- Maker portals - Power Apps, Power BI, Power Pages, Copilot Studio.
- Managed environments - suite of premium level capabilities admins can use to manage Power Platform at scale.
  - Limit sharing, weekly usage insights to your mailbox, data policies, pipelines in Power Platform, solution checker.
- PP Security and Governance
  - Microsoft Online Services Terms, Microsoft Enterprise Privacy Statetement.
  - Microsoft Trus Center.
  - Security Development Lifecycle (SDL).
- Data Loss Prevention (DLP) Policies to help prevent users from unintentionally exposing organizational data. DLP Policies can be defined at the environment or tenant level.
  - Connectors: Busciness, Non-Business, Blocked. By default they are configured as Non-Business.
  - Configuratble in MPP admin center.
- Data protection - TLS (Transport Security Layer)
- Accesibility - vision, hearing...
- MS Dataverse
  - Different from traditional databases - besides tables, it incorporates security, logic, data and storage into a central point.
  - Behind the scenes, it powers many MS Dynamics 365 solutions.
  - Categories: Security (authentication...), Logic, Data (report on your data), Storage (physical data in Azure cloud), Integration
  - Scalability: tables can hold millions of items and you can extend storage in each instance to 4 TB. Amount of data available in your instance is based on the number and type of licenses. Incremental storage can be purchased above standard licensing.
  - Common Data Model is the baseis of MS Dataverse database and uses a Common Data Model schema. Standard tables of the solution are the same.
  - Types of tables: Standard (out-of-the-box, customizable), Managed (non-customizable and imported as part of a managed solution), Custom (unmanaged tables imported from unmanaged solution or new tables created in Dataverse environment).
  - Columns: have data types.
  - Relationships: relational databases. Two more common: One-to-many, many-to-many. https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-edit-entity-relationships
  - Business logic: business rules (defined at data layer). i.e. required field.
  - Dataflows: ingest, transform and load data into MS Dataverse enironments, Power BI workspaces or your org's Azure Data Lake Storage account. created using Power Query (i.e. Excel and Power BI). Trigger dataflows to run either on demand or automatically on a schedule.
  - Common Data Model: Microsoft's Common Data Model, extensive metadata system. Instead of building a new data model for your app, you can use the table definitions available to you. Common Data Model definitions are open and available. MS continues to extend the Common Data Model in collaboration with many partners and SMEs > Industry accelerators (Automotive, Banking, Healthcare, Higher education, Non-profit).
- Power Platform connectors
  - Data Sources: tabular data (structured table format - Dataverse, Sharepoint, SQL server) vs Function-based data (uses functions to interact with data source).
  - Connectors are bridges from data source to your app, workflow or dashboard.
  - Power Platform has more than 1000 connectors available to common data sources.
  - Standard connectors (Sharepoint, Outlook, Youtoube, Github, Google Drive...) 
  - Premium connectors (require licensing - SQL Server, Survey Monkey, Mailchimp). Standard comes with your M365 subscription. Premium when you have the appropliate standalone plans (Power Apps per user plan or Power Automate per user plan)
  - Custom connectors - you can build custom connectors. Sending information back and forth acrosss APIs. Connectors are function-based. Required Power Apps per app or per user plan.
    - Using a blank custom connector
    - Using an OpenAPI definition.
  - Triggers (in Power Automate only and prompt a flow to begin, time based, action based).
  - Actions - in Power Automate and Power Apps. Allows interaction with data source by some function.

## Describe how to build applications with Microsoft Power Apps - 26.11.24
- Canvas applications
  - Task or screen focused
  - Custom UI, Device integration, easily embeddable
- Model driven apps
  - Always built from data in Dataverse.
  - Back office / process focused
  - Responsive / consistent UI, user personalization, data relationship navigation, security trimming of UI.
- Play creating a Canvas App with data source an excel file stored in OneDrive for Business.
  - Power Apps components: Power apps studio, App format (tablet/mobile), Connectors, Galleries, Forms, Input controls, Intelligent Controls, Functions, Responsive Containers, Copilot in Power Apps, App Creation. 
- Model-driven apps
  - Data components: Table, Column, Relationship and Choice.
  - User inteface components: App, Site Map, Form, View.
  - Logic components: Business Process Flow, Business rule, Flows
  - Visualization: Chart, Dashboard, Embedded Power BI
  - App designer: Building model-driven apps
  - New content in application: Dataverse table, Dashboard, Navigation link, Web resource (developers), Custom page (canvas).
  - Testing application: Play
  - Coauthoring: collaborate in real time when building model-driven apps
  - Copilot in model-driven apps: ask questions about their data, provide suggestions to help filling out forms.