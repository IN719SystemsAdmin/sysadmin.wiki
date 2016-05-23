## Remote Nagios Checks with NRPE

[Lab 8.2: Nagios Checks NRPE](http://rt.micro-agents.net/rt/Ticket/Display.html?id=321)

**NRPE Server Configuration**

1. Use the ``` df ``` command to find the device id of hard disk
2. ``` apt-get install nagios-nrpe-server ``` (in db server)
3. Edit file ``` /etc/nagios/nrpe.cfg ``` (in db server)
4. Find line ``` allowed_hosts ``` change it to allow requests from ``` mgmt.micro-agents.net ```
5. Find ``` Command definition ``` change command name to ``` check_hd ``` then add your hard disk id.


**Nagios Server Configuration**

On ``` mgmt ``` server:

1. Create new hostgroup: ``` Remote Disks ```, place ``` db.micro-agents.net ```
2. Create new services to perform disk checks
3. Edit file ``` /etc/nagios-plugins/congif/check_nrpe.cfg ``` Add - ``` check_nrpe_1arg!check_hd ```
    