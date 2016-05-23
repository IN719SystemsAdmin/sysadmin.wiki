## Puppet Templates for Hosts Files

[Lab 4.3: Puppet Templates](http://rt.micro-agents.net/rt/Ticket/Display.html?id=233)

**Module Set-up:** ``` /etc/puppet/modules ```

```
hosts_file
hosts_file/manifests
hosts_file/files
hosts_file/templates
hosts_file/manifests/init.pp
 ``` 

**Module Manifests** 

* Add in ``` init.pp ``` file

```javascript 
class hosts_file {
    if $osfamily == ’Debian’ {
         include deb_hosts
    }
elsif $osfamily == ’windows’ {
include win_hosts
    }
}
class hosts_file::deb_hosts {
    file { "/etc/hosts" :
          ensure => present,
          owner => ’root’,
          group => ’root’,
          mode => 0444,
          content => template(’hosts_file/debhosts.erb’),
     }
}
class hosts_file::win_hosts {
       file {"C:/windows/System32/drivers/etc/hosts" :
             ensure => present,
             content => template(’hosts_file/winhosts.erb’),
    }
}
 ```


**Template Files:**

``` 
debhosts.erb
127.0.0.1 localhost <%= hostname %>
10.26.1.50 ad ad.micro-agents.net
10.26.1.51 app app.micro-agents.net
10.26.1.52 db db.micro-agents.net
10.26.1.53 mgmt mgmt.micro-agents.net
10.26.1.54 backup backup.micro-agents.net
# The following lines are desirable for IPv6 capable hosts
::1 localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
winhosts.erb
127.0.0.1 localhost <%= hostname %>
10.26.1.50 ad ad.micro-agents.net
10.26.1.51 app app.micro-agents.net
10.26.1.52 db db.micro-agents.net
10.26.1.53 mgmt mgmt.micro-agents.net
10.26.1.54 backup backup.micro-agents.net
 ```


