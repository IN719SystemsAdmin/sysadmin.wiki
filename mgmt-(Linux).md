> https://github.com/IN719SystemsAdmin/sysadmin/tree/master/mgmt/etc


### Management Server
``` mgmt.micro-agents.net / 10.25.1.94 ```

***

##Puppetmaster Setup:
* apt-get install <package>(to install the puppermaster package & its dependencies)
* Edit ```/etc/puppet/puppet.conf ```
* Add: **[master]
       certname=mgmt.micro-agents.net**
* Next, create the file **/etc/puppet/manifests/site.pp** (Should be empty atm)
* Restart puppetmaster with the command: **sudo /etc/init.d/puppetmaster restart**
* Go to **Step 2** (db server)
* After **Step 2 (db)**, run command: **puppet cert --list** (you should see the signing request for your agent)
* Sign the key with the command: **cert --sign db.micro-agents.net** (For Ubuntu, **cert --sign app**)

##Sample Agent Config:
* Create file: ```/etc/puppet/manifests/nodes.pp```
* (This directs Puppet to be sure that those packages are installed on our agent - or at least will, when you add the following lines to: ```/etc/puppet/manifests/site.pp**) **import 'nodes.pp'**```

```javascript
node base { 
{ 
package { 
      'vim': ensure => present 
        } 
} 
{ package { 
      'mc': ensure => present } 
          } 
include sudo 
}
```
* node ```db.micro-agents.net' inherits base { include mysql }```
* node ```mgmt.micro-agents.net' inherits base { include nagios3 }```
* node ```app.micro-agents.net', storage.micro-agents.net' inherits base{ } ```
* node ```ad.directory.micro-agents.net' { }```
* Go back to **db server** and restart it to speed the process along (reboot)
* Login to **db server** in another session & check to see if vim & mc were installed


***


##Creating a Puppet Module:
* Create sudo module in: **/etc/puppet/modules**
* Create following directories, all under: ```**/etc/puppet/modules**```
* ```sudo```
* ```sudo/files```
* ```sudo/templates```
* ```sudo/manifests```
* Also, create the file: ```sudo/manifests/init.pp``` (Every modules must have this basic structure)
* Edit the ```init.pp``` file & add the following:
```javascript
class sudo {
 package { 'sudo':ensure => present, 
} 

file { 
'/etc/sudoers':owner => "root", 
               group => "root", 
               mode => 0440, 
               source => "puppet:///modules/sudo/etc/sudoers", 
               require => Package['sudo'], 
     } 
}
```
* We defined a class, "sudo" with 2 resources in it. 1st makes sure that the sudo package is installed. 2nd directs Puppet to copy the config file we'll place in the module & it also sets the various properties on the copied file.
* We need to place a copy of a sudoers file in the module. Take a good copy of your sudoers file & copy it to ```/etc/puppet/modules/sudo/files/etc/sudoers``` Must be a file (NOT a directory).
* Change permissions for the **sudoers** file: **chmod 775**
* Once the module is ready, we can apply to a node. To do this, you only need to add 1 line to the **nodes.pp** file
* In the node resource you created for the **db server**, add the line: **include sudo**
* You can watch the agent apply the config by starting it manually:     ```sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose --onetime```
* Create node resources for the remaining Linux hosts, and start creating modules for the resources that they have in common. **Don't forget that the mgmt server should also be an agent**

***

##To
* cd /etc
* cd default
* ls
* START=yes (then save)

***

##Module Setup:
* Create a standard module structure in ```/etc/puppet/modules``` directory of puppetmaster.
* ```hosts_file```
* ```hosts_file/manifests```
* ```hosts_file/files```
* ```hosts_file/templates```

***

##Module Manifest:
```javascript
class hosts_file {
  if $osfamily == 'Debian' {
    include deb_hosts
  }
  elsif $osfamily == 'windows' {
     include win_hosts
   }
}
class host_file::deb_hosts {
  file { "/etc/hosts" : 
    ensure => present,
    owner => 'root',
    group => 'root',
    mode => 0444,
    content => template('hosts_file/debhosts.erb'),
   }
}
class hosts_file::win_hosts {
  file {"C:/windows/System32/drivers/etc/hosts" : 
    ensure => present,
    content => template('hosts_file/winhosts.erb'),
   }
}
```

***

##Template Files:

Go to : ```/etc/puppet/modules/hosts_file/templates```

```
debhosts.erb

127.0.0.1       localhost <%= hostname %>

10.26.1.50      ad ad.directory.micro-agents.net

10.26.1.51      app app.micro-agents.net

10.26.1.52      db db.micro-agents.net

10.26.1.53      mgmt mgmt.micro-agents.net

10.26.1.54      backup backup.micro-agents.net

The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

winhosts.erb

127.0.0.1       localhost <%= hostname %>

10.26.1.50      ad ad.directory.micro-agents.net

10.26.1.51      app app.micro-agents.net

10.26.1.52      db db.micro-agents.net

10.26.1.53      mgmt mgmt.micro-agents.net

10.26.1.54      backup backup.micro-agents.net
```


***


##Install NRPE Daemon:

On remote server you want to monitor:
  - install nagios-nrpe-server
  - edit ``` /etc/nagios/nrpe.cfg ``` file
  - Add ``` mgmt ``` to allow_hosts values
  - Add to command section:
        ``` command[check_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% ```
  - Restart NRPE server


***


### To create host groups
* In /etc/nagios3/conf.d
* ppt_(hostgroup name).cfg

** To edit the hostgroups**
* /etc/nagios3/conf.d/ppt_hostgroups.cfg

***

##MySQL Steps:

* Adjust Bind (Allow all others to connect to it) ```my.cnf ```
* Create users in mysql
```shell> mysql --user=root mysql```
```mysql> CREATE USER 'finley'@'localhost' IDENTIFIED BY 'some_pass';```
* $USER3$, $USER4$ ``` /etc/nagios3/resource.cfg ```
```javascript
#check that mysql services are running
define service {
    check_command   check_mysql_cmdlinecred!$USER3$!$USER4$
}
in /etc/puppet/modules/nagios/manifests/config.pp 
```

***

### Command to test mail
* echo "<*Message*>" | mail -s "<*Subject*>" <*email address*>

***

###To edit host files (if there is any change of IP add):
Go to : ```/etc/nagios3/conf.d/ppt_hosts.cfg```

***

### Slack
Go to: ```/etc/nagios3/slack_nagios.cfg```
```