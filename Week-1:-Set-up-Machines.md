## Adding Users to server:

[Lab 1: Add Users](http://rt.micro-agents.net/rt/Ticket/Display.html?id=92)

**Adder User:**

``` sudo adduser ongs2 sudo ```

``` sudo adduser thomjr5 sudo ```

``` sudo adduser vakalik1 sudo ```

``` sudo adduser cfrantz sudo ```

**Add Users to ``` etc/Sudoers ``` file**:

``` 
ongs2 ALL=(ALL) ALL
vakalik1 ALL=(ALL) ALL
thomjr5 ALL=(ALL) ALL
cfrantz ALL=(ALL) ALL
root ALL=(ALL) ALL
 ```

**Add Users to Ad Machine (Windows):** 

* Administrative Tool/Active Directory Users and Computers/(right-click) User --> New User
      * Add Members: ``` vakalik1, ongs2, thomjs1, cfrantz ```