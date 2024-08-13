# BloodHound Security Tool

## Overview
**BloodHound** is a powerful security tool used for mapping and analyzing Active Directory (AD) relationships and permissions. It is widely used by penetration testers and red teams to discover attack paths within a Windows domain environment. BloodHound helps security professionals understand how an attacker could escalate privileges and move laterally through a network by exploiting trust relationships, misconfigurations, and inherited permissions.

## Key Features
- **Graph-Based Analysis**: BloodHound uses graph theory to map out relationships within an Active Directory environment. The tool can visualize complex trust relationships, which are often difficult to identify using traditional methods.
- **Attack Path Discovery**: BloodHound identifies potential attack paths by analyzing user and group memberships, session data, ACLs (Access Control Lists), and other AD attributes.
- **Query Capabilities**: Users can write and execute custom queries in BloodHound’s Neo4j database to search for specific security issues or to analyze specific relationships.
- **Cross-Platform Compatibility**: BloodHound runs on multiple platforms, including Windows, Linux, and macOS.

## Components
- **Neo4j Database**: BloodHound stores all its data in a Neo4j graph database, allowing users to query and visualize the AD data effectively.
- **Ingestors**: Data collection in BloodHound is performed by ingestors like SharpHound. These tools collect data from the domain and upload it to the Neo4j database for analysis.
- **BloodHound Interface**: The graphical interface that allows users to interact with the data, visualize graphs, and run queries.

## Common Use Cases
- **Privilege Escalation**: Identifying paths that allow low-privileged users to escalate their privileges.
- **Lateral Movement**: Discovering how an attacker can move from one compromised machine to another within a network.
- **Security Posture Assessment**: Assessing the overall security posture of an Active Directory environment by identifying weak configurations and high-risk relationships.
- **Blue Teaming**: Defenders can use BloodHound to understand and mitigate potential attack paths in their networks.

## Installation and Usage
BloodHound can be installed on any system that supports Node.js and Neo4j. Here’s a basic overview of the installation process:

1. **Install Neo4j**: Download and install the Neo4j Community Edition.
2. **Install BloodHound**: Clone the BloodHound repository from GitHub and install its dependencies.
3. **Run SharpHound**: Use SharpHound to collect data from your Active Directory environment.
4. **Analyze Data**: Import the collected data into BloodHound and start analyzing.

OS-specific instructions: [Windows](https://bloodhound.readthedocs.io/en/latest/installation/windows.html) | [macOS](https://bloodhound.readthedocs.io/en/latest/installation/osx.html) | [Linux](https://bloodhound.readthedocs.io/en/latest/installation/linux.html)

## Example Query
One of the common queries used in BloodHound is finding all users that have administrative rights over computers:

MATCH (u:User)-[:AdminTo]->(c:Computer) RETURN u.name, c.name


# Downloads
#### Binary Downloads for Various Operating Systems at [Downloads](https://github.com/BloodHoundAD/BloodHound/releases)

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
The BloodHound GUI will do three things:

First, the GUI will perform a cypher query to ensure the graph schema has the appropriate indices and constraints. These operations prevent duplicate node creation and greatly speed up node lookup

Second, the GUI will collect stats about the database and display those stats in the “Database Info” tab.

Finally, the GUI will query for all users that belong to any Domain Admins group, then display those users and show how they belong to the Domain Admins group.

# The Graph
As much of the screen real estate as possible is dedicated to the graph rendering area - where BloodHound displays nodes and the relationships between them. You can move nodes around, highlight paths by mousing over a node involved in a path, and click on nodes to see more information about those nodes. You can also right click nodes and perform several actions against those nodes:

* **Set as Starting Node:** Set this node as the starting point in the pathfinding tool. Click this and you will see this node’s name in the search bar, then you can select another node to target after clicking the pathfinding button.
* **Set as Ending Node:** Set this node as the target node in the pathfinding tool.
* **Shortest Paths to Here:** This will perform a query to find all shortest paths from any arbitrary node in the database to this node. This may cause a very long query time in neo4j and an even longer render time in the BloodHound GUI.
* **Shortest Paths to Here from Owned:** Find attack paths to this node from any node you have marked as owned.
* **Edit Node:** This brings up the node editing modal, where you can edit current properties on the node or even add your own custom properties to the node.
* **Mark Group as Owned:** This will internally set the node as owned in the neo4j database, which you can then use in conjunction with other queries such as “Shortest paths to here from Owned”
* **Mark/Unmark Group as High Value:** Some nodes are marked as “high value” by default, such as the domain admins group and enterprise admin group. This can then be used with other queries such as “shortest paths to high value assets”
* **Delete Node:** Deletes the node from the neo4j database

You can also right click edges, then click “help” to see information about any particular attack primitive

# Search Bar
In the top left of the GUI is the search bar. Start typing the name of a node, and the GUI will automatically recommend nodes that match what you’ve typed so far. Click one of the suggestions, and the GUI will render that node

You can also constrain your search to particular node types by prepending your search with the appropriate node label. For example, you can search for just groups with the word “Admin” in them with this search

#Pathfinding
One of the most powerful features of BloodHound is its ability to find attack paths between two given nodes, if an attack path exists. Within the search bar is the “pathfinding” button, which brings down a second text box where you can type in the name of a node you want to target.

For example, if we wanted to find a path from the “Domain Users” group to the “Domain Admins” group, we can have Domain Users as the starting node and set the Target Node to Domain Admins

# Upper Right Menu
In the upper right are several menu items for you to interact with. From the top going down:

* **Refresh:** Re-run the last query and display the results
* **Export Graph:** Export the currently rendered graph in JSON format
* **Import Graph:** Select a JSON formatted graph for the GUI to render
* **Upload Data:** Select your SharpHound or AzureHound data to upload to neo4j
* **Change Layout Type:** Switch between hierarchial or force directed layout
* **Settings:** Configure node and edge display settings, as well as query debug mode, low detail mode, and dark mode here.
* **About:** Displays author and version information

# Edges
Edges are part of the graph construct, and are represented as links that connect one node to another. “Domain Admins” and “Domain Users”, via the “MemberOf” edge, indicating this user belongs to both of those groups:

The direction of the edge always indicates the direct of attack, or the direction of escalating privileges.

## AdminTo
This edge indicates that principal is a local administrator on the target computer. By default, administrators have several ways to perform remote code execution on Windows systems, including via RDP, WMI, WinRM, the Service Control Manager, and remote DCOM execution.

Further, administrators have several options for impersonating other users logged onto the system, including plaintext password extraction, token impersonation, and injecting into processes running as another user.

Finally, administrators can often disable host-based security controls that would otherwise prevent the aforementioned techniques.

## Abuse Info
There are several ways to pivot to a Windows system. If using Cobalt Strike’s beacon, check the help info for the commands “psexec”, “psexec_psh”, “wmi”, and “winrm”. With Empire, consider the modules for Invoke-PsExec, Invoke-DCOM, and Invoke-SMBExec.

With Metasploit, consider the modules “exploit/windows/smb/psexec”, “exploit/windows/winrm/winrm_script_exec”, and “exploit/windows/local/ps_wmi_exec”.

Additionally, there are several manual methods for remotely executing code on the machine, including via RDP, with the service control binary and interaction with the remote machine’s service control manager, and remotely instantiating DCOM objects. For more information about these lateral movement techniques, see the References section below.

## Gathering credentials

The most well-known tool for gathering credentials from a Windows system is mimikatz. mimikatz is built into several agents and toolsets, including Cobalt Strike’s beacon, Empire, and Meterpreter. While running in a high integrity process with SeDebugPrivilege, execute one or more of mimikatz’s credential gathering techniques (e.g.: sekurlsa::wdigest, sekurlsa::logonpasswords, etc.), then parse or investigate the output to find clear-text credentials for other users logged onto the system.

You may also gather credentials when a user types them or copies them to their clipboard! Several keylogging capabilities exist, several agents and toolsets have them built-in. For instance, you may use meterpreter’s “keyscan_start” command to start keylogging a user, then “keyscan_dump” to return the captured keystrokes. Or, you may use PowerSploit’s Invoke-ClipboardMonitor to periodically gather the contents of the user’s clipboard.

## Token Impersonation

You may run into a situation where a user is logged onto the system, but you can’t gather that user’s credential. This may be caused by a host-based security product, lsass protection, etc. In those circumstances, you may abuse Windows’ token model in several ways. First, you may inject your agent into that user’s process, which will give you a process token as that user, which you can then use to authenticate to other systems on the network. Or, you may steal a process token from a remote process and start a thread in your agent’s process with that user’s token. For more information about token abuses, see the References tab.

## Disabling host-based security controls

Several host-based controls may affect your ability to execute certain techniques, such as credential theft, process injection, command line execution, and writing files to disk. Administrators can often disable these host-based controls in various ways, such as stopping or otherwise disabling a service, unloading a driver, or making registry key changes. For more information, see the References section below.

## Opsec Considerations
There are several forensic artifacts generated by the techniques described above. For instance, lateral movement via PsExec will generate 4697 events on the target system. If the target organization is collecting and analyzing those events, they may very easily detect lateral movement via PsExec.

Additionally, an EDR product may detect your attempt to inject into lsass and alert a SOC analyst. There are many more opsec considerations to keep in mind when abusing administrator privileges. For more information, see the References section below.
