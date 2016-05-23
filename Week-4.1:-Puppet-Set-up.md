## Preparing Puppet Set-up

[Lab 4.1: Preparing Puppet](http://rt.micro-agents.net/rt/Ticket/Display.html?id=189)

*On All Linux Servers: *

* Check file ``` /etc/hostname ``` make sure hostname is correct
* Edit file ``` /etc/resolv.conf ``` remove all ``` search.op.ac.nz ```
* Edit ``` /etc/hosts ``` and add:
    
``` 
10.25.1.98 ad ad.micro-agents.net 
10.25.1.95 app app.micro-agents.net 
10.25.1.99 db db.micro-agents.net
10.25.1.94 mgmt mgmt.micro-agents.net 
10.25.1.96 storage storage.micro-agents.net 
 ```


**On Windows Server:**

* Find Hosts files in ``` C:\Windows\System32\drivers\etc ```

