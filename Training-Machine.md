* ``` apt-get update ```
* ``` apt-get install mysql-server ```

### To copy files from **training machine** to **mgmt** server:
* scp (filename) root@(serverIPAdd):(file destination) 
* eg. ``` scp debian-start root@10.25.1.94:/etc/puppet/modules/mysql/files/debian-start ```
* eg. ``` scp nagios.cfg root@10.25.1.94:/etc/puppet/modules/nagios/files/nagios.cfg ```

### To see users:
* ``` cat /etc/passwd ```