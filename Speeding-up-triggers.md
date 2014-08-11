When creating triggers to say run a 'cobbler replicate' via ssh, etc, to remote cobbler servers, the cobbler web page waits for the ssh at the remote end to complete. This produced quite a delay. The reason for this is it waits for the ssh to complete, even if you background it or nohup/at/etc it. If you have just added a new distro, the web page would most likely timeout and throw an error. Horrible!

I found a way to daemonize the remote command. Using daemon from [here](http://libslack.org/daemon/). This daemonizes the ssh command, thus giving an instant response. On centos/rhel 6, just install the rpm from the download page.

The other nice thing about daemon is the --name=<name> switch; daemon will only allow the command to run if there is not another daemon running with the same name. Thus you could put the same 'cobbler replicate' command in cron to run every so often on the slave, to ensure its kept up to date. This means the cron and trigger runs would never clash, or subsequent cron runs would not clash with an earlier run. For example if you add a new distro, the replicate command can take a while to run and the next cron run may run into it.

From our setup we have one master and three cobbler slaves. In effect one cobbler server per site/data center. This means no installs across wan links and our server builds are setup with their yum repos pointing at the local site cobbler (make full use of your cobbler servers and use the distros as yum repos). However we have simple admin; only one cobbler web and a standard config across all servers. You only have to remember to set the server override for systems at remote sites. We do a mix of pxe and generated.iso builds and cobbler allows lots of flexibility in this respect (pxe boot where you have dhcp/tftp; otherwise use the generated.iso and map it in under vmware/ilo/etc).

`
# mkdir /usr/local/cobbler
# cd /var/lib/cobbler/triggers/add/system/post/
# cat sync-slaves.sh
#!/bin/bash

# A Munro 6 Aug 2014: sync slaves
# make sure you set up ssh keys for this...

# space delimited list of slaves
SLAVES="gb-wat-svv-0600 us-ham-svv-0600 us-lou-svv-0600"
MASTER=cobbler
SSH="ssh -oConnectTimeout=2 -oStrictHostKeyChecking=no -oUserKnownHostsFile=/dev/null -oBatchMode=yes -oLogLevel=quiet"
LOG=/var/log/cobbler/triggers.log

[ -f $LOG ] && rm -f $LOG

for h in $SLAVES
do
#   slow way:background so they are done in parallel
#   however ssh still waits for all the commands to complete
#    $SSH $h "cobbler replicate --master=$MASTER --systems=* --profiles=* --prune" 2>&1 >> $LOG  &
#   using daemon from http://libslack.org/daemon is fast and instantaneous. The run gets daemonized remotely and returns instantly
    $SSH $h "daemon --name=cob /usr/local/cobbler/sync-master.sh" 2>&1 >> $LOG  &
done

# chmod u+x sync-slaves.sh

On the slave:

# cat /usr/local/cobbler/sync-master.sh
cobbler replicate --master=cobbler --systems=* --profiles=* --prune

# chmod u+x /usr/local/cobbler/sync-master.sh
`