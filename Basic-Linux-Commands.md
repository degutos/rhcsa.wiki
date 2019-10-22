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



