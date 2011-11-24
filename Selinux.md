### SElinux specific settings for F14 to keep in mind

While many users with SELinux distributions opt to turn SELinux off (as does mdehaan because it's a huge pain), you may wish to keep it on.  For Fedora 14 you might want to amend the selinux policy settings:

       /usr/sbin/semanage fcontext -a -t public_content_rw_t "/var/lib/tftpboot/.*"
       /usr/sbin/semanage fcontext -a -t public_content_rw_t "/var/www/cobbler/images/.*"
       restorecon -R -v "/var/lib/tftpboot/"
       restorecon -R -v "/var/www/cobbler/images.*"
       # Enables cobbler to read/write public_content_rw_t
       setsebool cobbler_anon_write on
       # Enable httpd to connect to cobblerd (optional, depending on if web interface is installed)
       # Notice: If you enable httpd_can_network_connect_cobbler and you should switch httpd_can_network_connect off
       setsebool httpd_can_network_connect off
       setsebool httpd_can_network_connect_cobbler on
       #Enabled cobbler to use rsync etc.. (optional)
       setsebool cobbler_can_network_connect on
       #Enable cobbler to use CIFS based filesystems (optional)
       setsebool cobbler_use_cifs on
       # Enable cobbler to use NFS based filesystems (optional)
       setsebool cobbler_use_nfs on
       # Double check your choices
       getsebool -a|grep cobbler

For older distributions, the information suggested by "Cobbler check" should be sufficient.   This is just a few fcontext commands and setting httpd_can_network_connect.
