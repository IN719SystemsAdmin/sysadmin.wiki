IP add: 10.25.1.94

### Puppetmaster setup
* apt-get (to install the puppermaster package & its dependencies)
* Edit /etc/puppet/puppet.conf
1. [master]
1. certname=mgmt.micro-agents.net
* puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose
* Ctrl + C (to stop the service)

### To
* cd /etc
* cd default
* ls
* vi puppet
* START=yes (then save)

