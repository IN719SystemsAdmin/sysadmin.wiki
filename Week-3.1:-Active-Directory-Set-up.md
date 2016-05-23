## Set-Up Active Directory

[Lab 3: Active DIrectory](http://rt.micro-agents.net/rt/Ticket/Display.html?id=152)

**Ad Machine:**

* IP Address:

* Domain Name: ``` directory.micro-agents.net ```
* Admin Users: ``` vakalik1, ongs2, thomjs1, cfrantz ```
* Organisation Unit: ``` OwnCloud Users ``` - holds users information for web-app.

**Configure AD DS**:

* Click ``` Manage --> Add Roles and Features ``` (follow on screen prompts) - Install Role-Based installation
* Server Roles: ``` Active Directory Domain Services ``` confirm selections to start installation.
* ``` Promote Server to Domain Controller ```
* ``` Add New Forest: directory.micro-agents.net ```
* ``` View Script ``` - save script for to restore domain (if needed)


**View Users with Powershell**:

* ``` Get-ADUser -Filter * -SearchBase "dc=directory, dc=micro-agents, dc=net" ```
     * List all user account in your domain

*  ``` Get-ADUser -Filter * -SearchBase "ou=Application Users,dc=directory,dc=micro-agents,dc=net" ```
     * Lists users and organisation in your domain




