> https://github.com/IN719SystemsAdmin/sysadmin/tree/master/app/etc/resolvconf/resolv.conf.d

IP add: 10.25.1.95

To login to supersuer: ``` sudo su ```

```
/etc/resolvconf/resolv.conf.d
```

sudo vi base
* nameserver 10. . . 
* nameserver 10. . .

``` puppet agent --enable ``` - sets puppet to run on startup on ubuntu installations

``` killall puppet ``` - ends all puppet processes


``` tail /var/log/syslog ``` - view last 10 lines of system log, good for making sure things are working.