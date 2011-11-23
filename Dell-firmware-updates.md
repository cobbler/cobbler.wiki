Dell firmware update images are based on Fedora's livecd-creator
(part of the livecd-tools package), so you can download the
firmware update image, follow the instructions at
[HowToPxeAnyLiveCd](/cobbler/wiki/HowToPxeAnyLiveCd) and use
Cobbler to deploy the image using PXE after converting it with
livecd-iso-to-pxeboot (see instructions). This avoids having to
take media around to the various machines.

Here is an example of updating an entire network of machines. You
may wish to be more or less fine grained:

    cobbler system add --name=updateme --ip=192.168.0.0/24 --profile=LIVE_UPDATE_MY_DELLS
    # cycle power on above systems, reboot, and then restore the default PXE booting behavior
    cobbler system remove --name=updateme

Adding to this because Dell has a set of repos designed to allow
yum to inventory and update it's firmware:

    # set up repos
    wget -q -O - http://linux.dell.com/repo/software/bootstrap.cgi | bash
    wget -q -O - http://linux.dell.com/repo/firmware/bootstrap.cgi | bash
    # install firmware tools
    yum -y install firmware-addon-dell
    # install BIOS update
    yum -y install $(bootstrap_firmware)
    update_firmware
    # Reboot to flash the new firmware
    reboot

See here for the full set of instructions:

[http://linux.dell.com/wiki/index.php/Repository/firmware](http://linux.dell.com/wiki/index.php/Repository/firmware)

