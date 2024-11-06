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