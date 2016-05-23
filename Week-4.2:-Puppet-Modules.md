## Creating Puppet Modules

[Lab 4.2: Puppet Modules](http://rt.micro-agents.net/rt/Ticket/Display.html?id=226)

**Creating Modules:** ``` /etc/puppet/modules ```

``` 
*sudo
* sudo/files
* sudo/templates
* sudo/manifests
* sudo/manifests/init.pp
 ```

* Edit ``` init.pp ``` file: 

``` javascript 
class sudo {
    package { ’sudo’:
              ensure => present,
   }
file { ’/etc/sudoers’:
        owner => "root",
        group => "root",
        mode => 0440,
        source => "puppet:///modules/sudo/etc/sudoers",
        require => Package[’sudo’],
    }
}
 ```

* Copy ``` Sudoers ``` file from ``` /etc/Sudoers ``` and place in ``` /etc/puppet/modules/sudo/files/etc/sudoers ```


**Apply Module to Node:**

* Edit ``` node.pp ``` file in db server
    * Add: ``` include sudo ```

**Apply Configuration Manually:**

* ``` sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose --onetime ```
