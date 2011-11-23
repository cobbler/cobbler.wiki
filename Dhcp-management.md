## Cobbler's DHCP Features

### About

Cobbler can optionally help configure a DHCP setup, to make sure
that specific systems (specified by MAC address) get assigned to
specific IP addresses. This is also very useful when paired with
[ManageDns](/cobbler/wiki/ManageDns) as a second step. This feature
is a good fit if you are controlling DHCP for a lab/datacenter and
do not require outside DHCP, and want to run DHCP from the same
server where you are running Cobbler.

### What's Supported

Currently cobbler can help generate a ISC DHCP configuration
(package name: dhcpd) it can also alternatively use dnsmasq.
DNSmasq is a bit confusing because it does DHCP and DNS at the same
time. You can choose to use the DHCP management features with ISC
and not use Cobbler to manage DNS at all. That's ok ... using both
in conjunction, however, is fairly powerful.

/etc/cobbler/modules.conf needs to look like this to select that we
want to use BIND for DNS and ISC dhcpd for DHCP.

    [dns]
    module = manage_bind
    
    [dhcp]
    module = manage_isc
    

OR, to use dnsmasq:

    [dns]
    module = manage_dnsmasq
    
    [dhcp]
    module = manage_dnsmasq

Don't mix and match the two.

This doesn't turn them on, this just selects your management module
choices. To enable DHCP management, go into /etc/cobbler/settings
and set the following:

    manage_dhcp: 1

### When To Enable DHCP Management

If you are running on a larger network, most likely DHCP already
exists. Cobbler managing DHCP, though, may be very appropriate for
labs or other situations where admins can already control their
DHCP. For all of this to work, cobbler must be running on the DHCP
server. If you have an existing configuration of things that
cobbler shouldn't be managing, you can copy them into your
/etc/cobbler/dhcp.template

### What If I Don't Want This?

It's fine to not have Cobbler manage your DHCP infrastructure. In
fact, it's the default behavior. If you want PXE to work in this
case, just make sure that the next-server entry in your dhcp.conf,
as well as the filename information is correct to serve up
pxelinux.0 to the machines that want it (if you care about bare
metal installations over PXE).

The idea in having cobbler manage DHCP is that it's closely related
to PXE installation, and if we're maintaing a database about what
systems we have and what they run, it makes sense to keep track of
(and control) hostnames and IP's as well. Controlling DHCP from
Cobbler makes this possible -- and it's one less thing the
administrator has to configure.

### Enabling DHCP Management

Change /etc/cobbler/settings so that manage\_dhcp has the value of
1.

Edit /etc/cobbler/dhcp.template to taste -- mainly just making sure
that the DHCP information is correct. You can add whatever else you
want to that file, including anything you may have had from an
existing setup.

If using dnsmasq, the template file is different, it's
/etc/cobbler/dnsmasq.template -- but basically works in the same
way. Remember, dnsmasq also provides DNS at the same time.

### How It Works

Suppose the following command is given:

    cobbler system add --name=AA:BB:CC:DD:EE:FF --ip=192.168.1.1

That will take the template file in /etc/cobbler/dhcp.template,
fill in the appropriate fields, and generate a configuration that
ensures that when AA:BB:CC:DD:EE:FF asks for an IP, it gets
192.168.1.1. The part to specify the address is not required, DHCP
knows how to assign something within the configured range as well.

### Itaniums

These are complicated and special -- more so than the other arches,
because their bootloader is not as intelligent. In order to PXE an
Itanium correctly, one has to provide a "filename" value that
references elilo, not pxelinux. Thankfully cobbler knows how to do
this. When creating the distro object, make sure that --arch=ia64
is specified, and the right thing will be done here. Also note that
to PXE Itaniums, the --mac-address parameter is mandatory. This is
due to a deficiency in LILO where it will ask for an encoded IP
address, but will not ask for a PXE configuration file based on the
MAC address. This is covered some in the cobbler manpage but bears
repeating here.

Also, sometimes Itaniums tend to hang during net installs... we're
not sure why this is :)

## ISC and OMAPI for dynamic DHCP updates

OMAPI support for updating ISC DHCPd is actually not supported.
This was a buggy feature (we think OMAPI itself is buggy) and
apparently OMAPI is slated for removal in a future version of ISC
dhcpd.

## Static IPs

Lots of users will deploy with DHCP for PXE purposes and then use
the Anaconda installer to configure static networking. For this,
you do not have to use the [ManageDhcp](/cobbler/wiki/ManageDhcp)
feature, all you need to do is make sure your DHCP network config
provides a dynamic range, and then configure the interfaces on each
system object appropriately, making sure the MACs are all entered
in and the interfaces are flagged as static. Cobbler's default
[KickstartSnippets](/cobbler/wiki/KickstartSnippets) will handle
the rest.

## If You Don't Have Any DHCP

If you don't have any DHCP at all, you can't PXE, and you can
ignore this feature, but you can still take advantage of
[BuildIso](/cobbler/wiki/BuildIso) for bare metal installations.
This is also good for installing machines on different networks
that might not have a next-server configured.

