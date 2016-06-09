## Bacula Configuration

[Lab 11.2: Bacula Job Configuration](http://rt.micro-agents.net/rt/Ticket/Display.html?id=455)

### Configuring a Backup Job

A backup job contains a few core components:

   - **Client**: the client data whose data is to be backed up
   - **FileSet**: sets of files and directories on the client machine to be backed up
   - **Schedule**: when to perform backups
   - **Storage**: the storage daemon that will hold the backed up data
   - **Name**: each backup needs a distinct name
   - **Type**: either Backup or Restore
   - **Level**: either Full or Incremental


***


### Important to remember

In ``` etc/puppet/bacula-director/files/bacula-dir.conf ```
   - Director: 
        - Name: ``` mgmt.micro-agents.net-dir ``` must match Director name in ``` bconsole.conf, bacula-sd.conf, bacula-fd.conf ```
   - Password: ``` xxx ``` should match ``` Password ``` under ``` Director ``` in ``` bconsole.conf ```



***



**Job Example:**

``` javascript
Job {
  Name = "dbRestore"
  Type = Restore
  Client=db.micro-agents.net-fd
  FileSet="Full Set"
  Storage = File
  Pool = Default
  Messages = Standard
  Where = /home/restores
}
 ```


**FileSet Example:**

``` javascript
FileSet {
  Name = "Full Set"
  Include {
    Options {
      signature = MD5
    }

    File = /usr/sbin
    File = /etc
}

  Exclude {
    File = /var/lib/bacula
    File = /nonexistant/path/to/file/archive/dir
    File = /proc
    File = /tmp
    File = /.journal
    File = /.fsck
    File = /home
  }
}

 ```



                  
