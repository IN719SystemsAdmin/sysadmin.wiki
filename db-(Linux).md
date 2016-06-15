> https://github.com/IN719SystemsAdmin/sysadmin/tree/master/db/etc/nagios

IP add: 10.25.1.99

usermod -m -d /home/username username  MIGHT NEED TO mkdir /home/username 
   
``` cd /etc ```
   
``` ls ```
   
``` cat passwd ```
   
```cd ~ ``` = home directory
   
``` ls -la ```
   
``` chown username:username or group> . ``` (. = current directory) 
   
``` chown -R username:username or group . ``` (R = recurrent)

### Puppetmaster setup
``` apt-get ``` - to install the puppet package & its dependencies
*  ``` puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose ```  - to connect agent to puppet server manually)
* Ctrl + C (to stop the service)
* Go back to **mgmt server** for more config

### Sample Agent Configuration
* Remove vim: ``` sudo apt-get remove vim ```
* Go back to **mgmt server** for more config


### Download latest compatible version of puppet module (msql)
   - _puppet module install puppetlabs-mysql_

### To get Nagios installed
* apt-get install nagios3
