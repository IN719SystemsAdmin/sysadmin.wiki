## Bacula Modularisation

[Lab 10.2: Bacula Puppet Modules ](http://rt.micro-agents.net/rt/Ticket/Display.html?id=435)

``` Mgmt Server: ```

``` 
bacula-director 
    files
      bacula-dir.conf
      bconsole.conf
                  
bacula-file 
  files
    bacula-fd.conf

bacula-storage 
  files
    bacula-sd.conf
 ```
