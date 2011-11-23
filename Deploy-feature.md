### NOTE: DELAYED UNTIL FUTURE RELEASE

This feature was removed from Cobbler 2.0 and may be present in a
future release. It is not yet implemented in the code as I wanted
to revisit and rewrite much of the core implementation -- Michael

## Deploy Feature

Want to install virtual machines with Cobbler (or the Cobbler API)
and command them all from one central place?

According to best practices, this also assumes you will create a
system record for each virtual machine you deploy. We'll walk you
through it.

## Create some systems

    cobbler system add --name=physical_host --hostname=phys.example.org --profile=foo
    
    cobbler system add --name=virty1 --profile=bar1
    
    cobbler system add --name=virty2 --profile=bar2

## Deploy them on the remote machines

This command makes them install by running koan remotely.

    cobbler deploy --system=virty1 --virt-host=physical_host --operation=install

    cobbler deploy --system=virty2 --virt-host=physical_host --operation=install

## Record keeping

Cobbler will keep track of what hosts are running what guests

    #cobbler system report --name=physical_host | grep "virtual guests"
    virtual host:  physical_host

Cobbler also keeps track of where each guest is running

    cobbler system report --name=virty1 | grep "virtual host"
    virtual guests: ['virty1','virty2']

## Uninstalling

    cobbler deploy --system=virty1 --operation=uninstall

Uninstall will forcibly shut down the guest and then undefine it,
so you can immediately begin reinstalling it (if you want).

Note that the fields on each system record, noted above, are
managed automatically ... the guest will no longer show that it is
hosted by physical\_host and physical\_host no longer shows virty1
in the list of guests running on it.

## Other Basic Commands

Virt power state can also be controlled.

    cobbler deploy --system=virty1 --operation=start
    cobbler deploy --system=virty1 --operation=reboot
    cobbler deploy --system=virty1 --operation=shutdown
    cobbler deploy --system=virty1 --operation=unplug

Note unplug is the not-friendly form of "shutdown". Do this when
you don't care about the data on the other end or can't otherwise
shut it down.

## Transport

The deploy command takes the optional flag "--method" to specify
alternative contact means for speaking with the hosts.

Currently SSH and func are supported

    cobbler deploy --method=ssh
    cobbler deploy --method=func

See [http://fedorahosted.org/func](http://fedorahosted.org/func)
for more about Func. It's even easier than SSH since you don't have
to worry about the keys.

The default\_deployment\_method in /etc/cobbler/settings can be
changed so this flag does not have to be specified.

The default method from a clean install is "ssh".

## Virtual Groups

Instead of deploying onto a specific host, you can ask cobbler to
choose for you.

The algorithms to do this are relatively limited, for SSH, for
instance, it will just deploy to the virtual machine that has the
least number of hosts registered to it, assuming the virtual groups
are homogenous.

    cobbler system add --name=galaga  --hostname=galaga.example.org --virt-group=labA
    cobbler system add --name=gradius --hostname=gradius.example.org --virt-group=labA
    cobbler system add --name=ikaruga --hostname=ikaruga.example.org --virt-group=labB
    cobbler system add --name=x1942   --hostname=x1942.example.org  --virt-group=labB
    
    cobbler deploy --name=guest_record --virt-group=labB

The above would choose the lowest utilized virtual host to install
guest\_record.

For folks looking for more complex implementations, look to
[http://ovirt.org](http://ovirt.org) as we do not intend to make
sophisticated cloud deployment engines as part of cobbler... though
we may do something clever with the ovirt cloud API in the future.

## Limitations

The level of output given by some of these commands is somewhat
limited. In general, we want to make sure that error information is
both logged and available over the XMLRPC APIs.

There is no system for updating the polling guests yet and updating
their power state so they show up in the Cobbler UI as paused or
running, etc. This is probably a job for higher level applications
since it approaches monitoring, so we will not likely add this in
the short term. Further, if you always use the cobbler deploy
module to install and uninstall guests, this lists of what are
running where will be self managed and always accurate. If you do
not, this list may not be, and may require using --virt-host and
--virt-guests edits on the command line (or in the web app) to keep
this list up to date. All the more reason to use cobbler methods to
do this.

WebUI usage is currently not implemented, but is in plan.

This feature still needs to support libvirt-remote and/or possibly
the new libvirt-qmf as additional transports. So for now, just func
and ssh.

Cobbler also currently has some power management features that
treat libvirt like a fence script -- there is a bit of a disconnect
in doing things both ways, but the easiest thing may to be to
configure the power management aspects in the system record when we
deploy the guest, allowing both means to work.

## API usage

The Python API signature for deploy is

    manage_deployment(system, virt_host=None, virt_group=None, method=None, operation=None, token=None)
    
    system = name of cobbler system record we are manipulating
    virt_host = if installing, the name of the new host to deploy to
    virt_group = if installing, and virt host is not provided, the install group to deploy to
    method = the transport method (ssh or func), optional
    operation = what operation to perform on the remote instance.  install, uninstall, start, reboot, shutdown, pullplug
    token = login token, if using the XMLRPC version

This works over both the Python and XMLRPC APIs.

Exceptions are raised on failure events, whether local (bad input)
or remote (connectivity, missing domain, libvirt error, etc)

