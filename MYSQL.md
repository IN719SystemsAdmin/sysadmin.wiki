## MySQL Module Set-up

**On Mgmt Machine:**

``` mysql ```

``` mysql/files/my.cnf ```

``` mysql/files/debian-start ```

``` mysql/manifests/init.pp ```

``` mysql/manifests/install.pp ```

``` mysql/manifests/config.pp ```

``` mysql/manifests/service.pp ```

``` mysql/templates ```


In ``` mysql/manifests/init.pp ``` insert: 

``` javascript
class mysql {
include mysql::install, mysql::config, mysql::service 
} 
 ```






***

**On Training Machine:**

1. ``` apt-get update ```
2. ``` apt-get install mysql-server ``` - to manually install MySQL on machine
3. ``` scp debian-start root@10.25.1.94:/etc/puppet/modules/mysql/files/debian-start ```
``` scp debian-start root@10.25.1.94:/etc/puppet/modules/mysql/files/my.cnf ```  - to copy both these files to Mgmt Server