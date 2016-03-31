### Security updates
* ``` sudo apt-get update ``` - Fetches the list of available updates
* ``` sudo apt-get upgrade ``` - Strictly upgrades the current packages
* ``` sudo apt-get dist-upgrade ``` - Installs updates (new ones)

### Install ``` _(servicename)_ ```on console
* Eg. ``` apt-get install sudo ```

####  Logging in/out
* Login - ``` su _(username)_ ```
* Login - ``` sudo su ``` -  for ubuntu machines
* Logout - ``` exit ```

### Adding user
* ``` sudo adduser (_username_) ``` -  Add user
* ``` sudo usermod -aG sudo (_username_) ``` - Add user to the particular group
* ``` getent group sudo ```               - Check who is in the group

### Giving permissions to sudo users
* Go into ``` su ``` mode # root/@(_servername_:/#)
* Edit /etc/sudoers file
* ``` (_username_) ALL=(ALL) ALL ```
* Save & exit
* Login to individual account & apply updates, etc...
* https://www.cs.colostate.edu/helpdocs/vi.html - basic **vi** commands

### Services
* ``` service _(servicename)_ start ```
* ``` service _(servicename)_ stop ```
* ``` service _(servicename)_ restart ```
* ``` service _(servicename)_ status ```

### To view log file
* ``` tail -n 200 /var/log/syslog ```

### To switch between terminals
* Alt + F1 (Terminal 1)
* Alt + F2 (Terminal 2)
* And so on...

### To view running status
* ``` top ```