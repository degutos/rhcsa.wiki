


#### How to check file's inode
`$ ls -li /etc/hosts`


#### Creating a hard link
`$ ln /etc/hosts /root/hardhosts`


#### Checking that they have same inode
`$ ls -li /etc/hosts /root/hardhosts`

- If we change anything in the hard link it will also change in the original file
- They have the same content, same inode and same size


#### How to create a symbolic link
`$ ln -s /etc/hosts /root/symhosts`

- Symbolic link needs the full path to be created. Eg. /etc/hosts /root/symhosts


