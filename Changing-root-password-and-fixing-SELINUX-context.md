# Changing root password

1. Interrupt the boot on Grub
2. Edit the /linuz line
3. add rd.break at the end of the line and type ctrl + x to continue the boot
4. type mount to check /sysroot is in mode ro (read only)
5. mount -o remount,rw /sysroot
6. chroot /sysroot
7. passwd to change the password 
8. ls -Z /etc/shadow to check the file selinux context
9. load_policy -i to load the selinux module
10. restorecon -v /etc/shadow 
11. touch /.autorelabel
12. exit exit to reboot


