[AZ-104 - MS Azure Administrator Associate](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/?practice-assessment-type=certification)

# AZ-104: Prerequisites for Azure administrators

## Introduction to Azure Cloud Shell - 6.11.2024

* Browser based: shell.azure.com
* Cloud Shell (PowerShell / Bash)
* CloudDrive
* Azure Storage File Share
* Cloud Shell Editor:  `code temp.txt` (only on Classic mode). You have also vim, emacs and others
* Packages by default: Linux tools, Azure tools, Text Editors, Source Control (git), Build tools, Containers (docker...), Databases (MySQL, Postgres...), Others (iPython, Cloud Foundry, Ansible, Chef...)
* Sessions expiring after 20 minutes

## Introduction to Bash - 6.11.2024
* Bash - Bourne Again Shell / sh - Bourne Shell
* ls *.[jpJP]* - ls [a-z]* - ls [a-zA-Z]* / ls *\**
* ps -ef == ps aux
* w (who)
* sort < file.txt > sorted_file.txt
* kill -l
* you might want to kill it and immediately restart it. To do that, you could use a SIGHUP signal. >> kill -1 XXX

## Introduction to PowerShell - 6.11.2024
- It operates on objects over text / It has cmdlets / It has many types of commands
- `$PSVersionTable` - `$PSVersionTable.PSVersion`
- cmdlets
  - `Get-Verb` - `Get-Command` - `Get-Help` -`Get-Member`
  - `Get-Command -Noun alias*` - `Get-Command -Verb Get -Noun alias*`