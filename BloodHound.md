# Downloads
#### Binary Downloads for Various Operating Systems at [Downloads](https://github.com/BloodHoundAD/BloodHound/releases)

# Install
Depending on which operating system you’re using, install Neo4j, then download the BloodHound GUI. You can also build the BloodHound GUI from source.

OS-specific instructions: [Windows](https://bloodhound.readthedocs.io/en/latest/installation/windows.html) | [macOS](https://bloodhound.readthedocs.io/en/latest/installation/osx.html) | [Linux](https://bloodhound.readthedocs.io/en/latest/installation/linux.html)

# Collect Your First Dataset

BloodHound is a data analysis tool and needs data to be useful. There are two officially supported data collection tools for BloodHound: SharpHound and AzureHound. Download AzureHound and/or SharpHound to collect your first data set. From a domain-joined system in your target Active Directory environnment, collecting your first dataset is quite simple:

## Sharphound
C:\> SharpHound.exe


## AzureHound
Collecting your first data set with AzureHound:
PS C:\> Import-Module Az
PS C:\> Import-Module AzureADPreview
PS C:\> Connect-AzureAD
PS C:\> Connect-AzAccount
PS C:\> . .\AzureHound.ps1
PS C:\> Invoke-AzureHound