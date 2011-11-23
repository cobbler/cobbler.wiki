## Using DBAN with Cobbler to automate system retirement

### Introduction

The following method details using
[DBAN](http://dban.sourceforge.net/) with Cobbler to create a PXE
boot image that will securely wipe the disk of the system being
retired. This could also be used if you are shipping a disk back to
the manufacturer and wanted to ensure all data is "securely"
wiped.

### Notes

You can setup DBAN to autowipe the system in question by supplying
the kernel option of nuke="dwipe --autonuke". I'm not doing it in
this example b/c people sometimes only half-read things and it
would suck to find out too late that you'd wiped a system you
didn't mean to.

It should go without saying that, while it might be a mildly fun
prank, you shouldn't set this to be your default pxe boot menu
choice. You'll most likely get fired and/or beat up by your fellow
employees.

### Steps

\1. Download the latest [
 [http://prdownloads.sourceforge.net/dban/dban-1.0.7\_i386.iso?download](http://prdownloads.sourceforge.net/dban/dban-1.0.7_i386.iso?download)
 iso image] of DBAN.

\2. mount the ISO image as a loopback and copy the image file off.

> 2.1 mount -o loop /tmp/dban-1.0.7\_i386.iso /mnt/cdrom

> 2.2 cp /mnt/cdrom/dban\_1\_0\_7\_i386.ima /tmp/

\3. Umount the iso and mount the image file

> 3.1 cd / && umount /mnt/cdrom

> 3.2 mount -o loop /tmp/dban\_1\_0\_7\_i386.ima /mnt/cdrom

\4. Make a directory for the distro files to live. DBAN doesn't
 need a full install tree so we won't have to mirror anything.

> 4.1 mkdir -p /opt/cobbler/dban

\5. Copy the kernel and initrd to the images directory created
 above

> 5.1 cp /mnt/cdrom/initrd.gz /opt/cobbler/dban/initrd.img

> 5.2 cp /mnt/cdrom/kernel.bzi /opt/cobbler/dban/vmlinuz

\6. Umount the image file

> 6.1 cd / && umount /mnt/cdrom

\7. Tell cobbler to add a new distro

> 7.1 cobbler distro add --name=DBAN-1.0.7-i386
> --kernel=/opt/cobbler/dban/vmlinuz
> --initrd=/opt/cobbler/dban/initrd.img --kopts="root=/dev/ram0
> init=/rc nuke=dwipe floppy=0,16,cmos"

\8. Tell cobbler to add a new profile for this distro (we don't
 need a kickstart file)

> 8.1 cobbler profile add --name=DBAN-1.0.7-i386
> --distro=DBAN-1.0.7-i386

\9. Add a system to be destroyed

> 9.1 cobbler system add --name=00:15:c5:c0:05:58
> --profile=DBAN-1.0.7-i386

\10. Sync cobbler

> 10.1 cobbler sync

\11. Boot the system via PXE, DBAN menu will pop up, select the
 drives and hit F10 to start the wipe.

\12. Remove the system from this profile so that you don't
 accidentally boot and wipe in the future

> 12.1 cobbler system remove --name=00:15:c5:c0:05:58

## Notes

If you do set this profile, it will show up as an option in the PXE
menus. If this concerns you, set up a syslinux password by editing
the templates in /etc/cobbler to ensure no one walks up to a system
and blitzes it involuntarily. An option to keep a profile out of
the PXE menu is doable if enough people request it or someone wants
to submit a patch...

