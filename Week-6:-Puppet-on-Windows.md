## Puppet on Windows Machine

[Lab 6.1: Puppet on Windows](http://rt.micro-agents.net/rt/Ticket/Display.html?id=283)

**Preparations:**

* Make sure host file has correct entry for ``` mgmt ``` server
* Copy MSI for puppet ``` version 2.7.23 ``` to server
* Create and empty ``` lib ``` subdirectory of ``` hosts_file ``` module
* Install the ``` dos2unix package ``` --> ``` 
* ``` Run: unix2dos /etc/puppet/modules/hosts file/templates/winhosts.erb ```

**Install/Run Agent on Windows**

* Run the agent installer on windows server executing the ``` MSI ``` file
* Specify Puppetmaster: ``` mgmt.micro-agents.net ``` during installation
* Run Puppet agent manually
* Sign key from your Puppetmaster server