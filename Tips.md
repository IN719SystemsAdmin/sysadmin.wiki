### Security updates
* ``` sudo apt-get update ``` - Fetches the list of available updates
* ``` sudo apt-get upgrade ``` - Strictly upgrades the current packages
* ``` sudo apt-get dist-upgrade ``` - Installs updates (new ones)

### Install ``` (servicename) ```on console
* Eg. ``` apt-get install sudo ```

####  Logging in/out
* Login - ``` su (username) ```
* Login - ``` sudo su ``` -  for ubuntu machines
* Logout - ``` exit ```

### Adding user
* ``` sudo adduser (username) ``` -  Add user
* ``` sudo usermod -aG sudo (username) ``` - Add user to the particular group
* ``` getent group sudo ```               - Check who is in the group

### Giving permissions to sudo users
* Go into ``` su ``` mode # root/@(_servername_:/#)
* Edit /etc/sudoers file
* ``` (username) ALL=(ALL) ALL ```
* Save & exit
* Login to individual account & apply updates, etc...
* https://www.cs.colostate.edu/helpdocs/vi.html - basic **vi** commands

### Services
* ``` service (servicename) start ```
* ``` service (servicename) stop ```
* ``` service (servicename) restart ```
* ``` service (servicename) status ```

### To view log file
* ``` tail -n 200 /var/log/syslog ``` OR 
* ``` tail -f /var/log/syslog ```

### To switch between terminals
* Alt + F1 (Terminal 1)
* Alt + F2 (Terminal 2)
* And so on...

### To view running status
* ``` top ```



###To do:
*my.cnf - comment the BIND statement
* create user