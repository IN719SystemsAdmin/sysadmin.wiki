* **apt-get update**
* **apt-get install mysql-server**

### To copy files from **training machine** to **db** server
* scp (filename) root@(serverIPAdd):(file destination) 
* eg. scp debian-start root@10.25.1.94:/etc/puppet/modules/mysql/files/debian-start

### To see users
* cat /etc/passwd