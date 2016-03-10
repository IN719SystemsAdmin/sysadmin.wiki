IP add: 10.25.1.94

### Puppetmaster setup
* apt-get (to install the puppermaster package & its dependencies)
* Edit /etc/puppet/puppet.conf
* Add the lines: [master]
* AND certname=mgmt.micro-agents.net
* Next, create the file /etc/puppet/manifests/site.pp (Should be empty atm)
* Restart puppetmaster with the command sudo /etc/init.d/puppetmaster restart


### To
* cd /etc
* cd default
* ls
* vi puppet
* START=yes (then save)

