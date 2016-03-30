### Security updates
* ``` sudo apt-get update ```        # Fetches the list of available updates
* ``` sudo apt-get upgrade ```      # Strictly upgrades the current packages
* ``` sudo apt-get dist-upgrade ```  # Installs updates (new ones)

### Install ``` sudo ```on console
* ``` apt-get install sudo ```

####  Logging in/out
* Login - ``` su (_username_) ```
* Login - ``` sudo su ``` ---> for ubuntu machines
* Logout - ``` exit ```

### Adding user
* ``` sudo adduser (_username_) ```          # Add user
* ``` sudo usermod -aG sudo (_username_) ``` # Add user to the particular group
* ``` getent group sudo ```               # Check who is in the group

### Giving permissions to sudo users
* Go into ``` su ``` mode # root/@(_servername_:/#)
* Edit /etc/sudoers file
* ``` (_username_) ALL=(ALL) ALL ```
* Save & exit
* Login to individual account & apply updates, etc...
* https://www.cs.colostate.edu/helpdocs/vi.html - basic **vi** commands
