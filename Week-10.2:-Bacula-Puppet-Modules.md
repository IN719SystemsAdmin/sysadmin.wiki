## Bacula Modularisation

[Lab 10.2: Bacula Puppet Modules ](http://rt.micro-agents.net/rt/Ticket/Display.html?id=435)

``` Mgmt Server: ```

### Install three modules packages:

``` 
bacula-director 
    files
      bacula-dir.conf
      bconsole.conf
                  
bacula-file 
  files
    bacula-fd.conf

bacula-storage 
  files
    bacula-sd.conf
 ```


***


### For each modules:

Located in: ``` etc/puppet/modules/bacula-director ```

``` 
bacula-director/files/bacula-dir.conf
bacula-director/files/bconsole.conf
bacula-director/manifests/init.pp
bacula-director/manifests/install.pp
bacula-director/manifests/config.pp
bacula-director/manifests/service.pp
bacula-director/templates
 ```

Located in: ``` etc/puppet/modules/bacula-files ```

``` 
bacula-file/files/bacula-fd.conf
bacula-files/manifests/init.pp
bacula-files/manifests/install.pp
bacula-files/manifests/config.pp
bacula-files/manifests/service.pp
bacula-files/templates
 ```

Located in: ``` etc/puppet/modules/bacula-storage ```

``` 
bacula-storage/files/bacula-sd.conf
bacula-storage/manifests/init.pp
bacula-storage/manifests/install.pp
bacula-storage/manifests/config.pp
bacula-storage/manifests/service.pp
bacula-storage/templates
 ```

***

### Configuration

Every bacula component has its own configuration files that need managing:

``` bacula-director ``` needs to manage files in ``` etc/bacula/bacula-dir.conf ``` & ``` etc/bacula/bconsole.conf ```

``` bacula-files ``` will manage files in ``` etc/bacula/bacula-fd.onf ```

``` bacula-storage ``` will manage files in ``` etc/bacula/bacula-sd.conf ```


***

### Services

Once installation and configuration have been incorporated into your Puppet Modules - add service resources:

  - ``` bacula-director ``` module will ensure that ``` bacula-director service ``` is running on ``` mgmt ```

  - ``` bacula-storage ``` module will ensure that ``` bacula-sd ``` is running on ``` storage ```

  - ``` bacula-file ``` module will ensure that ``` bacula-fd service ``` is running on every Linux server