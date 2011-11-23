Often an environment cannot support PXE because of either (A) an
unfortunate lack of control over DHCP configurations (i.e. another
group owns DHCP and won't give you a next-server entry), or (B) you
are using static IPs only.

This is easily solved:

    # cobbler buildiso

What this command does is to copy all distro kernel/initrds onto a
boot CD image and generate a menu for the ISO that is essentially
equivalent to the PXE menu provided to net-installing machines via
Cobbler.

By default, the boot CD menu will include all profiles and systems,
you can force it to display a list of profiles/systems in concern
with the following:

    # cobbler buildiso --systems="system1,system2,system3"
    # cobbler buildiso --profles="profile1,profile2,profile3"

If you need to remotely install Cobbler to specific system records
based on mac addresses, you will likely want the
[CobblerLiveCd](/cobbler/wiki/CobblerLiveCd) instead (which is in
the process of (or in queue for) being resurrected, having been
unsupported for some time), though this solution is easier to
build, takes up less space, and is more likely to support a wider
variety of storage hardware.