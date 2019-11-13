# Sudo


### Main configuration file

- `/etc/sudoers`

and directory

`/etc/sudoers.d/* `


### Main command to configure sudo

`# visudo`

### To add some specific rule to specific user


`linda    ALL=/usr/sbin/useradd, /usr/bin/passwd`


- After changing the file, we need connected again and login again 


### To allow user full sudo access

`# usermod -aG wheel user_student`

- After changing the file, we need connected again and login again 


#### To check user groups. Run this command with the user added to the wheel group

`# id` 


