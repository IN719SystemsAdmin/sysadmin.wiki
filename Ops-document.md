### Overview
* Availability: Weekdays 9am - 5pm
* Contacts: Jacob, Ili, Joshua
* Method of contact : Ticketing system

### OP Systems Admin Slack account:
* username: ``` team7@rt.micro-agents.net ``` or ``` t7 ```
* password: (our normal password)
* Website: op-sysadmin.slack.com


### Deploy
Servers:
* ad (MS Windows Server 2012) - IP add: 10.25.100.3 (new)   10.25.1.98 (old)
* app (Ubuntu) - IP add: 10.25.1.95
* db (Linux) - IP add: 10.25.1.99
* mgmt (Linux) - IP add: 10.25.1.94
* storage (Linux) - IP add: 10.25.1.96

/etc/hosts file:
* 10.25.1.98 ad ad.micro-agents.net
* 10.25.1.95 app app.micro-agents.net
* 10.25.1.99 db db.micro-agents.net
* 10.25.1.94 mgmt mgmt.micro-agents.net
* 10.25.1.96 storage storage.micro-agents.net

Port numbers:
* SSH: 22
* DNS: 53
* SQL Server: 156

### Disaster Recovery Plans & Procedures
* Backups/Restores are tested periodically (by simulating a total failure & doing a "full restore")
* Keep at least 2-4 backups

### Service Level Agreement
* Up-time goal:
* Recovery Point Objective:
* Recovery Time Objective:

### Common Procedures