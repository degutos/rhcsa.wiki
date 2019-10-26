# Basic Linux Commands

###  Print current work directory
`$ pwd`

### Check current user
`$ whoami`

### List files and directories with details
`$ ls -l`


### Show IP address
`$ show addr show`
or
`$ ip a `

### Show memory details
`$ free -m`

#### Show mounted file systems
`$ df -h`

###  print out a file text or config file
`$ cat /etc/hosts`

### Show mounted filesystems like a tree 
`findmnt`


### Check History
`$ history`

### run specific command in the history
`$ !13`
will run the 13th command in the history


### run previously command with sudo before
`$ less /var/log/messages`
and then
`$ sudo !!`
this command will run 
`$ sudo less /var/log/messages`


### Redirect and error
`$ cat adjfkdjf 2> error.log`

#### Ignoring errors but not the correct command (this will print files due to *, error will be sent to /dev/null)
`cat aldkfldkf * 2> /dev/null`

### Variables -show all variables
`$ env`

### Set variable LANG to French 
`$ LANG=fr_FR.utf-9`

### check any manual in French
`$ ls --help`

### Set variable LANG to English
`$ LANG=en_US.UTF-8`



## I/O Redirection

STDIN, STDERR, STDOUT


```
>
>>
2> /dev/null
<
```

Example:

### Search for word user in a directory /etc
`$ grep -R user /etc`

PS: If we run this command with standard user we will see many Permission Denied. To redirect errors use:
`$ grep -R user /etc 2> /dev/null `


### Checking Operation System


`$ cat /etc/os-release`

or

`$ cat /etc/redhat-release`


## Ls command

### List files and directories and order them

#### List ordering by size - bigger first
`$ ls -lhS`

or reverse order
`$ ls -lhSr`

#### List ordering by Date/Time - recent first

`$ ls -lht`

or reverse order

`$ ls -lhtr`

### List directory content - will list what is inside of the directory

`$ ls -lh /etc/yum`

### List directory itself

`$ ls -lhd /etc/yum`


### How to list dir and files with numbers in the name - use option d to list the dir name and not the content on it
`$ ls -ld /etc/*[0-9]*`


### Cockpit - Redhat reports and gui basic management


`$ systemctl enable --now cockpit.socket`


- Then open your browser and access port 9090

`127.0.0.1:9090`




