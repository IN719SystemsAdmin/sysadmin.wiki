IP add: 10.25.1.94

### Puppetmaster Setup
* apt-get (to install the puppermaster package & its dependencies)
* Edit /etc/puppet/puppet.conf
* Add the lines: [master]
* AND certname=mgmt.micro-agents.net
* Next, create the file /etc/puppet/manifests/site.pp (Should be empty atm)
* Restart puppetmaster with the command sudo /etc/init.d/puppetmaster restart
* Go to **Step 2** (db server)
* After **Step 2 (db)**, run command: puppet cert --list (you should see the signing request for your agent)
* Sign the key with the command: cert --sign db.micro-agents.net

###Sample Agent Config
* Create file: /etc/puppet/manifests/nodes.pp
* Add: node 'db.micro-agents.net' { package { 'vim': ensure => present } }
* Add: node 'db.micro-agents.net' { package { 'mc': ensure => present } }
* (This directs Puppet to be sure that those packages are installed on our agent - or at least will, when you add the following line to: /etc/puppet/manifests/site.pp
* Add: import 'nodes.pp'
* Go back to **db server** and restart it to speed the process along (Ctrl + c, up-arrow, enter)
* Login to **db server** in another session & check to see if vim & mc were installed

###Creating a Puppet Module
* Create sudo module in: **/etc/puppet/modules**
* Create following directories, all under: **/etc/puppet/modules**
* **sudo**
* **sudo/files**
* **sudo/templates**
* **sudo/manifests**
* Also, create the file: **sudo/manifests/init.pp** (Every modules must have this basic structure)
* Edit the **init.pp** file & add the following
* class sudo { package { 'sudo':ensure => present, } file { '/etc/sudoers':owner => "root", group => "root", mode => 0440, source => "puppet:///modules/sudo/etc/sudoers", require => Package['sudo'], } }
* We defined a class, "sudo" with 2 resources in it. 1st makes sure that the sudo package is installed. 2nd directs Puppet to copy the config file we'll place in the module & it also sets the various properties on the copied file.
* We need to place a copy of a sudoers file in the module. Take a good copy of your sudoers file & copy it to **/etc/puppet/modules/sudo/files/etc/sudoers**.

### To
* cd /etc
* cd default
* ls
* vi puppet
* START=yes (then save)

