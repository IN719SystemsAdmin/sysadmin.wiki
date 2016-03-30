IP add: 10.25.1.98
### Active Directory Set-up
***

**Carry out the following steps:**

1. Log into your ad server and open the server manager.
2. click the little yellow alert triangle and click. "Promote this server to a domain controller". A configuration        wizard will start.
3. Choose to add a new forest. Use directory.micro-agents.net as your domain name. Click next.
4. Set your functional levels to Windows Server 2012 R2. We don't need to maintain compatibility with
   any older servers.
5. Select the DNS server option. (We may not even need it, but just in case.)
6. Choose and note your restore password. Click next.
7. Don't worry about the DNS delegation. Click next.
8. The default NetBIOS name is. Click next.
9. The default paths are ok, but note that this is where your AD DS data will be stored. That's important
   when we plan backups. Click next.
10. Use the "View Script" option to save a script that can be used for an unattended install if you need to
    restore your domain. 
11. Restarted server to run prerequisite check on script.


**View Users in Powershell:**

1. <code></code><code>PowerShell Get-ADUser -Filter * -SearchBase "dc=directory,dc=micro-agents,dc=net" <code></code><code> - Returns all users in directory

2. _Get-ADUser -Filter * -SearchBase "ou=OwnCloud Users,dc=directory,dc=micro-agents,dc=net"_ ----> Returns all users in  'OwnCloud' Organization.

3. _Get-ADUser -Filter * -SearchBase "cn=ongs2,cn=users,dc=directory,dc=micro-agents,dc=net"_  ----> Returns only a particular user