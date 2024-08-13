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


# Import and Explore the Data
By default, SharpHound and AzureHound will generate several JSON files and place them into one zip. Drag and drop that zip into the BloodHound GUI, and BloodHound will import that data.

Once complete, you’re ready to explore the data. Search for the Domain Users group using the search bar in the upper left. See if the Domain Users group has local admin rights anywhere, or control of any objects in Active Directory.

Click the Pathfinding button (looks like a road) and search for Domain Admins in the box that drops below. See if there are any attack paths from Domain Users to Domain Admins.

# The BloodHound GUI
The BloodHound GUI is where the vast majority of your data analysis will happen. Our primary objectives in designing the BloodHound GUI are intuitive design and operational focus. In other words, we want you to get access to the data you need as easily and quickly as possible.

# Authentication
When you open the BloodHound GUI for the first time, you will see an authentication prompt:
![BloodHound Auth](https://bloodhound.readthedocs.io/en/latest/_images/bloodhound-logon.png)

# Example Dataset
If you don't have access to an environment where you can get the data you can connect to the example hosted database:

* DBurl: bolt://206.189.85.93:7687
* DBusername: neo4j
* DBpassword: BloodHound


# Under normal circumstances:
The “Database URL” is the IP address and port where your neo4j database is running, and should be formatted as bolt://ip:7687/

The DB Username is the username for the neo4j database. The default username for a neo4j database is neo4j.

The DB Password is the password for the neo4j database. The default password for a neo4j database is neo4j. The password for the example database is BloodHound.

Click “Login”, and the GUI will attempt to authenticate to neo4j with the information you provided.

You can optionally click “Save Password” to automatically log in next time with the same info.

# After successful authentication
the BloodHound GUI will do three things:

First, the GUI will perform a cypher query to ensure the graph schema has the appropriate indices and constraints. These operations prevent duplicate node creation and greatly speed up node lookup
Second, the GUI will collect stats about the database and display those stats in the “Database Info” tab.
Finally, the GUI will query for all users that belong to any Domain Admins group, then display those users and show how they belong to the Domain Admins group.