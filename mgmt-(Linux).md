IP add: 10.25.1.94

### Puppetmaster setup
* apt-get (to install the puppermaster package & its dependencies)
* Edit /etc/puppet/puppet.conf
* Add the lines: [master]
* AND certname=mgmt.micro-agents.net
* Next, create the file /etc/puppet/manifests/site.pp (Should be empty atm)
* Restart puppetmaster with the command sudo /etc/init.d/puppetmaster restart
* Go to **Step 2** (db server)
* After **Step 2 (db)**, run command: puppet cert --list (you should see the signing request for your agent)
* Sign the key with the command: cert --sign db.micro-agents.net


### To
* cd /etc
* cd default
* ls
* vi puppet
* START=yes (then save)

