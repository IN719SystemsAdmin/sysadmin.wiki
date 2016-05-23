
## MySQL Module Set-up

[Lab 5.1: Puppet Module for MySQL](http://rt.micro-agents.net/rt/Ticket/Display.html?id=254)

**On Mgmt Machine:**

``` mysql ```

``` mysql/files/my.cnf ```

``` mysql/files/debian-start ```

``` mysql/manifests/init.pp ```

``` mysql/manifests/install.pp ```

``` mysql/manifests/config.pp ```

``` mysql/manifests/service.pp ```

``` mysql/templates ```


***


*   ``` mysql/manifests/init.pp ``` : Configures mysql, declares services that are running and other config file that are required

``` javascript
class mysql {
include mysql::install, mysql::config, mysql::service 
} 
 ```

*  ``` mysql/manifests/install.pp ``` : Makes sure that mysql is installed and also defines the user and its groups

``` javascript
class mysql::install {
  package { "mysql-server" :
            ensure => present,
            require => User["mysql"],
  }
  user { "mysql":
         ensure => present,
         comment => "MySQL user",
         gid => "mysql",
         shell => "/bin/false",
         require => Group["mysql"],
  }
  group { "mysql" :
          ensure => present,
  }
}
 ```

*  ``` mysql/manifests/config.pp ``` : Directive will notify mysql service ---> to restart mysql daemon whenever its configuration changes

``` javascript
class mysql::config {
  file { "/etc/mysql/my.cnf":
    ensure => present,
    source => "puppet:///modules/mysql/my.cnf",
    mode => 0440,
    owner => "mysql",
    group => "mysql",
    require => Class["mysql::install"],
    notify => Class["mysql::service"],
}
file { "/etc/mysql/debian-start":
    ensure => present,
    source => "puppet:///modules/mysql/debian-start",
    owner => "root",
    group => "root",
    mode => 0550,
    require => Class ["mysql::install"],
    notify => Class ["mysql::service"],
    }
}
 ```

*  ``` mysql/manifests/service.pp ``` : Makes sure that mysql services is running

``` javascript
class mysql::service{
  service { "mysql" :
    ensure => running,
    hasstatus => true,
    hasrestart => true,
    enable => true,
    require => Class["mysql::config"],
   }
}
 ```


***

**On Training Machine:**

1. ``` apt-get update ```
2. ``` apt-get install mysql-server ``` - to manually install MySQL on machine
3. ``` scp debian-start root@10.25.1.94:/etc/puppet/modules/mysql/files/debian-start ```

   ``` scp my.cnf root@10.25.1.94:/etc/puppet/modules/mysql/files/my.cnf ```  - copy both these files to Mgmt Server

***
Other MySQL Files:

``` etc/mysql ```

      * debian-start 
     
      * my.cnf 
 
      * conf.d 