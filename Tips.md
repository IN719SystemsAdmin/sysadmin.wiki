### Security updates
* sudo apt-get update        # Fetches the list of available updates
* sudo apt-get upgrade       # Strictly upgrades the current packages
* sudo apt-get dist-upgrade  # Installs updates (new ones)

####  Logging in/out
* Login - su username
* Logout - exit

### Adding user
* sudo adduser (username)          # Add user
* sudo usermod -aG sudo (username) # Add user to the particular group
* getent group sudo                # Check who is in the group