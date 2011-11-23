### Wiki File: ClonezillaIntegration | Mon Nov 21 19:20:22 EST 2011 | DReagan auto-convert via 'pandoc'


## Clonezilla live integration

Since many of us need to support non-linux systems in addition to
Linux systems, some facility for support of these systems is
helpful - especially if your dhcp server is pointing pxe boots to
your cobbler server. PXE booting a clonezilla live CD as an option
under cobbler provides a unified starting point for all system
installation tasks.

## Step-by-step

\1. Download clonezilla experimental here:
 [http://clonezilla.org/download/sourceforge/experimental/iso-zip-files.php](http://clonezilla.org/download/sourceforge/experimental/iso-zip-files.php)
 . I used the ubuntu based "experimental" version because the Debian
 based clonezilla's don't have necessary network drivers for many
 Dell servers.

\2. mkdir -p /mnt/isoimage ; mount -o loop
 \~/clonezilla-live-20090610-jaunty.iso /mnt/isoimage

\3. mkdir /tftpboot/profiles/clonezilla ; cp -a
 /mnt/isoimage/live/initrd1.img /mnt/isoimage/live/vmlinuz1
 /mnt/isoimage/live/filesystem.squashfs
 /tftpboot/profiles/clonezilla/

\4. And now for the real magic, add the following section to
 /etc/cobbler/pxe/pxedefault.template immediately after
 $pxe\_menu\_items (substituting your host IP address for
 $ServerIP):

    LABEL Clonezilla
            kernel /profiles/clonezilla/vmlinuz1
            MENU LABEL Clonezilla
            append initrd=profiles/clonezilla/initrd1.img boot=live union=aufs hostname=jaunty edd=on nolocales ocs_live_run="ocs-live-general" ocs_live_extra_param="" ocs_live_keymap="" ocs_live_batch="no" ocs_lang="" noprompt mode_option=1024x768 fetch=tftp://$ServerIP/profiles/clonezilla/filesystem.squashfs 
            ipappend 2

\5. Run "cobbler sync"

## Limitations and work needed

\1. I've seen the download of the squashfs skipped on more than one
 occaision, resulting in a kernel panic. Not sure why this happens,
 but trying again fixes the problem (or could just be because I'm
 still experimenting too much).

\2. Would be nice if clonezilla UI was integrated into cobbler
 somewhat (i.e. it knew the IP of the server saving the images and
 maybe had an ssh key so it could get access without a password).

\3. **Still very experimental.**

