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


**Important to remember**

![Bacula Config](https://www.google.co.nz/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwjhy_qww5rNAhWGoZQKHT6kBRMQjRwIBw&url=http%3A%2F%2Fwww.bacula.org%2F2.4.x-manuals%2Fen%2Fmain%2FCustomizin_Configurat_Files.html&psig=AFQjCNFcH4AjzwNrnM00k7KLLL74htcVTA&ust=1465547326343699)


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



                  
