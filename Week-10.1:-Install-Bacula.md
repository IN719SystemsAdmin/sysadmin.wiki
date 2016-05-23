## Installing Bacula

[Lab 10: Bacula Installation](http://rt.micro-agents.net/rt/Ticket/Display.html?id=425)

``` apt-get install bacula-server ``` choose: ``` bacula-client ```

``` bconsole ``` - Bacula Configuration File (prefer - open in a second ssh session)

``` show filesets ``` - to see what files Bacula is configured to to backup.

``` status dir | status client | status storage ``` - see status of services

``` messages ``` - to view status messages

``` restore all ``` - restore missing files --> ( done - to restore everything)