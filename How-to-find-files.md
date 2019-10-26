
### To locate files
`# updatedb` - (to update database files)
`# locate passwd`
`# locate file1`

#### To find executable
`# which passwd`

#### To search manual documentation in description column
`# whatis passwd`

#### To show binary, configuration file, and manual files
`# whereis passwd`

e.g.

```
[root@andregonzaga1 examples]# whereis passwd
passwd: /usr/bin/passwd /etc/passwd /usr/share/man/man1/passwd.1.gz /usr/share/man/man5/passwd.5.gz
```

#### To search a package name
`# rpm  -qa | grep packet_name or supposed name`

#### To know all package documentation
`# rpm -qd package_name`

#### To list all files of a package
`# rpm -ql package_name`





## FIND Command


#### Search by name
`#find /etc -name passwd`

#### Search by type File
`#find /etc -type f` 

#### Search by user owner
`#find /etc/ -user root`

#### Search by type file | send result to grep and search for “port 22” inside the file
`#find /etc -type f | xargs grep —n -i “port 22”`

#### Search files modified in the last 3 days
`#find / -mtime -3`

#### To check the details of the file
`#stat file_name`

#### Search files of uid 1002
`# find / -uid 1002`

#### Search files of user andre
`# find / -user andre`

#### Search for files within /home/andre/dir1 and execute copy of all files to tmp.
The \; in the end is to close the sentence
`# find /home/andre/dir1 -type f -exec cp {} /tmp/ \;`

#### Search all files in /etc/ and list with details
`# find /etc -type f -exec ls -l {} \;`

#### Search all files in /etc and show the content
`# find /etc -type f -exec cat {} \;`


