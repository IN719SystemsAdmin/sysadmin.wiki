## Nagios Checks

** Local Services:**

* in ``` /etc/nagios3/conf.d/localhost_nagios2.cfg ```

     * Add in ``` 'define services ``` : ``` check_command   check_all_disks!20%!10% ```


* in ``` /etc/nagios-plugins/config/disk.cfg ```

     * Add in ``` define command ``` : ``` command_line  /usr/lib/nagios/plugins/check_disk -w '$ARG1$' -c '$ARG2$' -e ```


**Network Services:**


* in ``` /etc/nagios3/con.f/ppt_mysql_service.cfg ```
    
     * Add in ``` define service ``` : ``` check_command    check_mysql ```


* in ``` /etc/nagios-plugins/config/mysql.cfg ```

     * Add in ``` define command ``` : ``` command_name   check_mysql ```
         
                                      ``` command_line  /usr/lib/nagios/plugins/check_mysql -H '$HOSTADDRESS$' ```

     