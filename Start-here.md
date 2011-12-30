_This document has been created from the original cobbler man page and is in the process of being split into a few subtopics.  If you do not find here the information you want, check the 'Pages' index of the Wiki, or the [User Documentation](User Documentation) pages._

Cobbler enables and manages the provisioning of operating systems (OSes) from a central server onto multiple client machines. A significant advantage is that it glues together many disjoint technologies and concepts. So the user, typically a systems administrator, is freed to concentrate more on what needs to be done, and less on how it is done.

Cobbler has support for Red Hat based operating systems (including Fedora, CentOS and Scientific Linux), SuSE, and Debian (including Ubuntu).   Some minor features are more fleshed out for the Red Hat based platforms, particularly in terms of provided [Kickstart snippets](Kickstart snippets).  See the [Distribution support](Distribution support) document.

Cobbler uses a tiered concept of Distributions, Profiles, Systems, and (optionally) Images and Repositories:

* Distributions contain information about what kernel and initrd are used, plus metadata (required kernel parameters, etc).

* Profiles associate a Distribution with a kickstart file and optionally customize the metadata further.

* Systems associate a MAC, IP, and other networking details with a profile and optionally customize the metadata further.

* Repositories contain yum mirror information.  Using cobbler to mirror repositories is an optional feature, though provisioning and package management share a lot in common.

* Images are a catch-all concept for things that do not play nicely in the "distribution" category.  Most users will not need these records initially and these are described later in the document.

## Command-line, web interface and API

The `cobbler` command is run on the cobbler server and looks like either:

    cobbler object command [--arg1=value1] [--arg2=value2]
    # for example
    cobbler system edit --name=workstation1 --kickstart=/path/to/kick.ks

or:

    cobbler command [--arg1=value1] [--arg2=value2]
    # for example
    cobbler check
    cobbler import --name=rhel56 --path=/mnt

The command line is required for initial configuration, in particular "cobbler check" and "cobbler import", and for the repo mirroring features.

There is also a [Cobbler web interface](Cobbler web interface) which can be used for subsequent day-to-day operation of Cobbler.

For the truly adventurous, there is the [XMLRPC](XMLRPC) API.

## Getting started: a simple workflow

Cobbler is very flexible, with many options.  The example below shows perhaps the quickest and easiest way to get from nothing to something.  It is simply an overview sketch; for the details see relevant sections of documentation. It assumes that:

* you have either a DVD or ISO file of your OS's distribution
* if using DVD, your server has a DVD drive
* the server has sufficient local disk space available at `/var/www/cobbler`
* the server and clients share a common IP network
* the server is the only instance of a DHCP server on this network
* the client is capable of PXE network booting on this network

The disk space is to unpack the distribution, and is typically about 4GB per distribution.  Note that some OSes, e.g. RHEL, may bundle an additional similar-sized "xen" version.

On the cobbler server:

    # Review the procedure below.  The command arguments "--foo=bar" will need to vary locally.

    # Install cobbler. The command below assumes a Redhat-like OS.
    yum install cobbler

    # Show what aspects might need attention
    cobbler check

    # Act on the 'check' above, then re-check until satisfactory.
    # (Details beyond the scope of this particular example.)

    # Import a client OS from a DVD.  This automatically sets up a "distro" and names it.
    # (See below ISO file variant.)
    cobbler import --path=/mnt --name=rhel5 --arch=x86_64

    # Create a profile (e.g. "rhel5_workstation") and associate it with that distro
    cobbler profile add --name=rhel5_workstation --distro=rhel5

    # Set up a kickstart file.
    # (Details beyond the scope of this particular example.)

    # Associate a kickstart file with this profile
    cobbler profile edit --name=rhel5_workstation --kickstart=/path/to/kick.ks
 
    # Register a client machine (e.g. "workstation1") and its network details
    # and associate it with a profile
    cobbler system add --name=workstation1 \
      --mac=AA:BB:CC:DD:EE:FF --ip=III.JJJ.KKK.LLL \
      --profile=rhel5_workstation \
      --netboot-enabled=true 

    # Get a detailed report of everything in cobbler
    cobbler report

    # Get cobbler to act on all the above (set up DHCP, etc.)
    cobbler sync

If your source is an ISO file rather than DVD, then you would need to mount it before the "import" (and remember to unmount later):

    mount -o loop /path/to/image.iso /mnt

Try it.  Go to "workstation1" and attempt to boot it over the network.

## Some general points

* While the commands may appear to have an alarming number of options, only a few are compulsory.  The default values for the remainder are usually sensible for getting started.

* With the main set-up commands (for instance, `cobbler system ...`) it is almost always possible to issue it in a simple form, then later fine-tune it with a `cobbler edit ...` command.

* The set-up commands use inheritance.  If, for instance, most of your systems share a common kickstart file, then specify that in the profile rather than with the systems themselves; the systems will inherit from the profile.  If, further, a particular system requires a different kickstart, that can be specified in the system itself, overriding any such inheritance.

* Get into the habit of using `cobbler sync`.  This needs to be issued following any changes which would affect underlying services such as DHCP.  Such changes would include: system additions, deletions or edits; adjustments to `/etc/cobbler/settings`; adjustments involving kickstart; etc.

## Adding Distributions

This first step is to add a distribution record, a "distro", to the cobbler configuration on the server in preparation for potential clients of that distribution.  There are two options: import one from a DVD, an rsync mirror, NFS or filesystem tree, or explicitly add one.  The "import" option is much easier; imported mirrors also save time during install since they don't have to hit external install sources.

### cobbler import

To import a distro from a DVD, mount the DVD to some mountpoint, say `/mnt`; your server's OS may do this automatically for you.  To import from an iso file image, do a loopback mount from the file onto a mountpoint, such as `mount -o loop /path/to/image.iso /mnt`. Then choose a name for the distro and ask cobbler to import it:

    cobbler import --name=string --path=/mnt \
      [--arch={x86|x86_64|ia64}] [--available-as=server:resource]

`--name`: A string naming the distribution; this should be something like "rhel4".

`--path`: The mounted DVD, mirror, ISO, etc. for the OS that is to be installed.

`--arch`:  See description under "cobbler distro". Although import knows how to autodetect the architecture of what is being imported, explicitly specifying the architecture is recommended.

`--available-as`: ???

See also the [Using cobbler import](Using cobbler import) document.

### cobbler distro

To be explicit about a distro use the command:

    cobbler distro add --name=string --kernel=path --initrd=path \
      [--kopts=string] [--kopts-post=string] [--ksmeta=string] \
      [--arch={x86|x86_64|ia64|...}] [--breed={redhat|debian|suse}] \
      [--template-files=string]

`--name`: A string naming the distribution; this should be something like "rhel4".
    
`--kernel`: An absolute filesystem path to a kernel image.
    
`--initrd`: An absolute filesystem path to a initrd image.
   
`--kopts`: Sets kernel command-line arguments that the distro, and profiles/systems dependent on it, will use on the client during its installation.  To ensure the absence of a value that would otherwise be inherited from a higher-level cobbler object or the global settings you can prefix it with a "!".  The example below passes the arguments "foo=bar baz=3 asdf" but will make sure that a potentially inherited "gulp" not included. Note the use of single, not double, quotes to prevent a shell such as bash from itself attempting its own interpretation of the "!".

    Example: --kopts='foo=bar baz=3 asdf !gulp'

`--kopts-post`: Like --kopts, but governs kernel options on the OS that is ultimately installed.  The syntax is exactly the same.  This requires some special snippets to be found in your [Kickstart
template](kickstart templating) in order for this to work.

    Example: --kopts-post="noapic"

`--ksmeta`: This is an advanced feature that sets kickstart variables to substitute, thus enabling kickstart files to be treated as templates.  See also [Kickstart template](kickstart templating).

    Example: --ksmeta="foo=bar baz=3 asdf"

`--arch`: Sets the architecture for the PXE bootloader. It also controls how koan's --replace-self
option operates. The default setting, 'standard', will use pxelinux.  'x86' and 'x86_64' effectively do the same thing as standard. 'ia64' will use elilo; 'ppc' and 'ppc64' will use yaboot.  's390x' is not PXEable, but koan supports it for reinstalls.

`--breed`: Controls how various physical and virtual parameters, including kernel arguments for automatic installation, are to be treated.  Defaults to "redhat", which is a suitable value for Redhat-based OSes such as CentOS and Scientific Linux. There is reasonable support for specifying "debian", "ubuntu", or "suse".  See the [Distribution support](Distribution support) document.

The file used for the answer file, regardless of the breed setting, is the value used for --kickstart when creating the profile.  In other words, if another distro calls their answer file something other than a "kickstart", the kickstart parameter still governs where that answer file is. 

`--os-version`: Generally this field can be ignored, or set to "other".  It is intended to alter some hardware set-up for virtualized instances when provisioning guests with koan, chiefly with older distributions, such as "rhel2.1" (one of the OS choices if the breed is set to "redhat"). The valid values depend on `--breed`.  If you specify an invalid value, the error message will contain a list of valid values.

`--owners`: Users with small sites and a limited number of admins can probably ignore this option.  All cobbler objects (distros, profiles, systems, and repos) can take a --owners parameter to specify what cobbler users can edit particular objects.  This only applies to the Cobbler WebUI and XMLRPC interface, not the "cobbler" command line tool run from the shell.  Furthermore, this is only respected by the "authz_ownership" module which must be enabled in `/etc/cobbler/modules.conf`.  The value for `--owners` is a space seperated list of users and groups as specified in `/etc/cobbler/users.conf`.  For more information see the users.conf file as well as the Cobbler Wiki.  In the default Cobbler configuration, this value is completely ignored, as is users.conf. 

`--template-files`: This feature allows cobbler to be used as a lightweight templated [configuration management system](Built in Configuration Management).  The argument is a space delimited string of key=value pairs. Each key is the path to a template file, each value is the path to install the file on the system. Koan also can retrieve these files from a cobbler server on demand, enabling ongoing configuration management.

`--redhat-management-key`: If you're using Red Hat Network, Red Hat Satellite Server, or Spacewalk, you can store your authentication keys here and Cobbler can add the necessary authentication code to your kickstart where the snippet named "redhat_register" is included.  Read more about setup in `/etc/cobbler/settings`.

## Adding Profiles

A profile associates a distribution to additional specialized options, such as a kickstart automation file.  Profiles are the core unit of provisioning and at least one profile must exist for every distribution to be provisioned.  A profile might represent, for instance, a web server or desktop configuration.  In this way, profiles define a role to be performed.  

    cobbler profile add --name=string --distro=string \
      [... distro-like options ...] \
      [--kickstart=path] \
      [--nameservers="string1 string2 ..."] [--repos="string1 string2 ..."] \
      [--server-override] [--parent=profile] \
      [--virt-file-size=gigabytes] [--virt-ram=megabytes] [--virt-type=string] \
      [--virt-cpus=integer] [--virt-path=string] [--virt-bridge=string] \

`--name`: A string naming this profile; this could be something like "rhel5webservers" or "f9desktops".

`--distro`: The name of a previously defined cobbler distribution.

### Options common with "distro"

Most of the "cobbler distro" options, except `--arch` and `--breed`, are also valid here.

### Further options

`--kickstart`: Local filesystem path to a kickstart file.  http:// URLs (even CGI's) are also accepted, but a local file path is recommended, so that the [Kickstart template](kickstart templating) engine can be taken advantage of.

If this parameter is not provided, the kickstart file will default to `/var/lib/cobbler/kickstarts/default.ks`.  This file is initially blank, meaning default kickstarts are not automated "out of the box".  Admins can change the `default.ks` if they desire.

The recommended directory for kickstart files is `/var/lib/cobbler/kickstarts`.  This is also where the [Cobbler web interface](Cobbler web interface) will put them.

`--nameservers`: If your nameservers are not supplied by DHCP, you can specify a space-separated list of addresses to configure installed clients to use them (provided the kickstarts used are installed on a per-system basis).   Users with DHCP setups should not need to use this option.

`--repos`: This is a space-separated list of all the repos (created with "cobbler repo add" and updated with "cobbler reposync") that this profile can make use of during kickstart installation.  An example might be `--repos="fc6i386updates fc6i386extras"` if the profile wants to access these two mirrors that are already mirrored on the cobbler server.  Repo management is described in greater depth later in the manpage.

`--parent`: This is an advanced feature. Profiles may inherit from other profiles in lieu of specifying --distro.  Inherited profiles will override any settings specified in their parent, with the exception of --ksmeta (templating) and --kopts (kernel options), which will be blended together.  

Examples, with profile B inheriting from profile A:

* If profile A has `--kopts="x=7 y=2"` and B has `--kopts="x=9 z=2"`, the actual kernel options that will be used for B are `"x=9 y=2 z=2"`. 

* If profile B has `--virt-ram=256` and A has `--virt-ram of 512`, profile B will use the value 256.
 
* If profile A has a `--virt-file-size=5` and B does not specify a size, B will use the value from A.

`--server-override`: This should be useful only in limited circumstances.  If machines are on a subnet that cannot access the cobbler server using the name/IP as configured in the cobbler settings file, use this option to override that server name.   If you are using cobbler for your [DHCP management](DHCP management), see also `--dhcp-tag` aspect of adding systems.

### Options specific to virtualisation

`--virt-file-size`: How large the disk image should be in Gigabytes.  The default is "5".
This can be a space-separated list (ex: "5 6 7") to allow for multiple disks of different sizes
depending on what is given to `--virt-path`.  This should be input as a integer or decimal value without units.

`--virt-ram`: How many megabytes of RAM to consume.  The default is 512 MB.  This should be input as an integer without units.

`--virt-type`: Koan can install images using either Xen paravirt ("xenpv") or QEMU/KVM ("qemu").  Choose one or the other strings to specify, or values will default to attempting to find a compatible installation type on the client system ("auto").  See the "koan" manpage for more documentation.  The default virt-type can be configured in the cobbler settings file such that this parameter does not have to be provided.  Other virtualization types are supported, for information on those options (such as VMware), see the Cobbler Wiki.

`--virt-cpus`: How many virtual CPUs should koan give the virtual machine?  The default is 1.  This is an integer.

`--virt-path`: Where to store the virtual image on the host system.  Except for advanced cases, this parameter can usually be omitted. For disk images, the value is usually an absolute path to an existing directory with an optional file name component.  There is support for specifying partitions "/dev/sda4" or volume groups "VolGroup00", etc.

For multiple disks, separate the values with commas such as "VolGroup00,VolGroup00" or "/dev/sda4,/dev/sda5".  Both those examples would create two disks for the VM.

`--virt-bridge`: This specifies the default bridge to use for all systems defined under this profile.  If not specified, it will assume the default value in the cobbler settings file, which as shipped in the RPM is 'xenbr0'.  If using KVM, this is most likely not correct.  You may want to override this setting in the system object.  Bridge settings are important as they define how outside networking will reach the guest. See the description of [Koan](Koan).

### Do you know kickstart?

For help in building kickstarts, try using the "system-config-kickstart" tool, or install a new system and look at the /root/anaconda-ks.cfg file left over from the installer.  General kickstart questions can also be asked at kickstart-list@redhat.com.  Cobbler ships some kickstart templates in /etc/cobbler that may also prove helpful.  Cobbler does not aim to support all your questions about kickstarts.  Debian/Ubuntu actually use preseeds, and SuSE useds AutoYaST XML files.  Cobbler supports all of these equally and just views them as templates, but currently the kickstart support is more evolved, as some command line features (like network configuration) rely on kickstart templating.

## Adding Systems

System records associate a particular client machine or virtual machine with a particular cobbler profile that defines that type of machine.  If your profiles are role-based, this may be thought of as assigning a role for the client system being installed.

Note that if provisioning via koan and PXE menus alone, creating system records is not required although it is useful when system-specific customizations are required, such as defining the MAC address.  If there is a specific role intended for a given machine, a system record should be created for it.

The 'system' subcommand offers a wide variety of control of network details.  To use these to the fullest possible extent, the kickstart template used by cobbler must contain certain kickstart snippets.  If you have recently upgraded cobbler, then ensure the latest kickstart templates exist in `/var/lib/cobbler/kickstarts` so you can take full advantage of all options.  If you are a new cobbler user, base your kickstarts on these templates.  Although kickstart supports many OS types, those not based on kickstart may not be able to use all of these features.  See also [Advanced Networking](Advanced Networking).

    cobbler system add --name=string --profile=string \
      [... profile-like options ...] \
      [--mac=macaddress] [--ip=ipaddress] [--hostname=hostname] \
      [--netboot-enabled=Y/N] [--server-override=string] \
      [--gateway=string] [--dns-name=string] [--static-routes=string] \
      [--power-address=string] [--power-type=string] [--power-user=string] \
      [--power-password=string] [--power-id=string]

`--name`: Assign a name to this system.  Usually this will be the simple, unqualified hostname. If the name looks like a MAC address or an IP, the value will also implicitly be used for either `--mac` or `--ip` of the first interface, respectively.   However, iti s usually better not to rely on this behaviour, but rather to give a descriptive name.

A system created with name "default" has special semantics.  If a default system object exists, it sets all undefined systems to PXE to a specific profile.  Without a "default" system name created, PXE will fall through to local boot for unconfigured systems. When using "default" name, don't specify any options other than `--profile`; they won't be used.

`--profile`: The profile with which this client system is to be associated.

### Options common with "profile"

Many of the "cobbler profile" options are inherited and valid here.

### Further options

`--mac`: Specifying an explicit mac address allows the system object to boot directly to a specific profile via PXE, bypassing cobbler's PXE menu.  If the name of the cobbler system already looks like a mac address, this is inferred from the system name and does not need to be specified.  

It is highly recommended to register your MAC-addresses in Cobbler if you are using static addressing with multiple interfaces, or if you are using any of the advanced networking features like bonding, bridges or VLANs.

A feature in `/etc/cobbler/settings` can automatically add new system records when it finds profiles being provisioned on hardware it has seen before.  This may help if you do not have a report of all the MAC addresses in your datacenter/lab configuration.

`--ip`: If you are using cobbler for your [DHCP management](DHCP management), use this setting to define a specific IP for this system in DHCP.  Omitting it will result in no DHCP management for this particular system.

Other points:

* Itanium users:  This setting is always required for IA64 regardless of whether DHCP management is enabled.

* If DHCP management is disabled and the interface is labelled `--static=1`, this setting will be used for static IP configuration.

* To control the default PXE behavior for an entire subnet, this field can also be passed in using CIDR notation.  If --ip is CIDR, do not specify any other arguments other than --name and --profile.  When using such notation don't specify any options other than `--name` and `--profile`;  they won't be used.

`--dns-name`: If using the advanced [DNS management](DNS management) feature, use this to define a fully qualified hostname for the system to receive from DNS. This is a per-interface parameter.  If you have multiple interfaces (for instance multi-homed, or in a DMZ) it may be different for each interface.

`--gateway` and `--subnet`: If you are using static IP configurations and the interface is flagged `--static=1`, these will be applied. While 'gateway' applies across all the interfaces, 'subnet' is applied per-interface.  You may use `--static-routes` for per-interface customizations.

`--hostname`: This field corresponds to the hostname set in the installed system's `/etc/sysconfig/network` file.  It is not per-interface, nor has it any bearing on DNS.

`--static`: This per-interface option indicates that this interface is statically configured.  Many fields (such as gateway/subnet) will not be used unless this field is enabled. 

`--static-routes`: A per-interface, space-delimited list of ip/mask:gateway routing information in that format.

`--virt-bridge`: (Only on virtual clients.) While `--virt-bridge` is present in the profile object, this system specification is on an interface-by-interface basis.   For instance it would be possible to have `--virt-bridge0=xenbr0` and `--virt-bridge1=xenbr1`.  If not specified in cobbler for each interface, koan will use the value as specified in the profile for each interface, which may not always be what is intended, but will be sufficient in most cases.

`--kickstart`: While it is recommended that the --kickstart parameter is only used within for the "profile add" command, there are limited scenarios when an install base switching to cobbler may have legacy kickstarts created on a per-system basis (one kickstart for each system, nothing shared) and may not want to immediately make use of the cobbler templating system.  This allows specifying a kickstart for use on a per-system basis.  Creation of a parent profile is still required.  If the kickstart is a filesystem location, it will still be treated as a cobbler template.

`--netboot-enabled`: If set false, the system will be provisionable through koan but not through
standard PXE.  This will allow the system to fall back to default PXE boot behaviour without deleting the cobbler system object.  The default value allows PXE.   Cobbler contains a PXE boot loop prevention feature (pxe_just_once, can be enabled in `/etc/cobbler/settings`) that can automatically trip off this value after a system has finished installing.  This can prevent installs from appearing in an endless loop when the system is set to PXE first in the BIOS order.

`--ldap-enabled`, `--ldap-type`: Cobbler contains features that enable [LDAP](LDAP) management for easier configuration after system provisioning. If set true, koan will run the ldap command as defined by the systems ldap_type. The default value is false. 

`--monit-enabled`: If set true, koan will reload monit after each configuration run. The default value is false.

`--repos-enabled`: If set true, koan can reconfigure repositories after installation. See [Manage yum repos](Manage yum repos).

`--dhcp-tag`: If you are setting up a PXE environment with multiple subnets/gateways, and are using cobbler for your [DHCP management](DHCP management), you will probably want to use this option.  If not, it can be ignored.

By default, the dhcp tag for all systems is "default" and means that in the DHCP template files the systems will expand out where $insert_cobbler_systems_definitions is found in the DHCP template.  However, you may want certain systems to expand out in other places in the DHCP config file.  Setting --dhcp-tag=subnet2 for instance, will cause that system to expand out where $insert_cobbler_system_definitions_subnet2 is found, allowing you to insert directives to specify different subnets (or other parameters) before the DHCP configuration entries for those particular systems.

### Handling multiple network interfaces

`--interface`: By default, flags such as `--ip`, `--mac`, `--dhcp-tag`, `--dns-name`, `--subnet`, `--static-routes` and `--virt-bridge` operate on the first network interface defined for a system.  But cobbler also supports an arbitrary number of interfaces.  For example, on Redhat systems, for which the default interface is "eth0", specifying `--interface=eth1` makes the relevant subsequent command-line arguments refer to "eth1".

Interface naming notes:

* Additional interfaces can be specified for use with the edit command. You may use any name you wish, for example, "eth1", so long as it does not conflict with any reserved names such as kernel module names. Defining VLANs this way is also supported; for example, to add VLAN 5 on interface eth0 name your interface "eth0:5".

* The process of installing a client system may apply one mapping of physical interfaces to names, but the subsequent booting of that client may apply a different mapping of them. This can significantly complicate the attempted specification of per-interface features. 

Example:  

    cobbler system edit --name=foo --interface=eth0 \
      --ip=192.168.1.50 --mac=AA:BB:CC:DD:EE:00
    cobbler system edit --name=foo --interface=eth1 \
      --ip=192.168.1.51 --mac=AA:BB:CC:DD:EE:01
    cobbler system report foo

Interfaces can be deleted using the --delete-interface option.

Example:

    cobbler system edit --name=foo --interface=eth2 --delete-interface

`--interface-type`, `--interface-master`,  `--bonding-opts`, `--bridge-opts`: Cobbler supports the advanced networking features of NIC bonding and bridging. You can use these options to bond multiple physical network interfaces to one single logical interface to reduce single points of failure in your network, or to create bridged interfaces for things like tunnels and virtual machine networks. Supported values for the --interface-type parameter are "bond", "bond_slave", "bridge" and "bridge_slave". If one of the "_slave" options is specified, you also need to define the master-interface for this bond using --interface-master=INTERFACE. Bonding and bridge options for the master-interface may be specified using --bonding-opts="foo=1 bar=2" or --bridge-opts="foo=1 bar=2", respectively.

Note: The options "master" and "slave" are deprecated, and are assumed to me "bond" and "bond_slave" when 
encountered. When a system object is saved, the deprecated values will be overwritten with the new, correct values.

Example:

    cobbler system edit --name=foo --interface=eth0 --mac=AA:BB:CC:DD:EE:00 \
      --interface-type=bond_slave --interface-master=bond0

    cobbler system edit --name=foo --interface=eth1 --mac=AA:BB:CC:DD:EE:01 \
      --interface-type=bond_slave --interface-master=bond0

    cobbler system edit --name=foo --interface=bond0 \
      --interface-type=bond --bonding-opts="mode=active-backup miimon=100"
      --ip=192.168.0.63 --subnet=255.255.255.0 \
      --gateway=192.168.0.1 --static=1

    cobbler system report foo

### Power management features

`--power-address`, `--power-type`, `--power-user`, `--power-password`, `--power-id`: Cobbler contains features that enable integration with power management arrangements available in a datacenter environment.  See [Power management](Power management).

### Review

To review a system's networking configuration at any time run "cobbler system report":

    cobbler system report --name=foo

## Repositories

Repository mirroring allows cobbler to mirror not only install trees ("cobbler import" does this for you) but also optional packages, 3rd party content, and even updates.   Mirroring all of this content locally
on your network will result in faster, more up-to-date installations and faster updates.  If you
are only provisioning a home setup, this will probably be overkill, though it can be very useful
for larger setups (labs, datacenters, etc).

Bear in mind that, just as with distros, the architectures of the cobbler server and of its clients may be different.  We are setting up the server to supply possible multiple architectures to multiple clients (which may, incidentally, also include 'src').

    cobbler repo add --name=string --mirror=url \
      [--rpmlist=list] [--creatrepo-flags=string] \
      [--keep-updated={Y|N}] [--priority=number] \
      [--arch=string] [--mirror-locally={Y|N}] [--breed={yum|rsync|rhn}]

`--name`: Assign a name to this repository.  If the mirror represented, say, Fedora Core 6 i386 updates, a good name would be "fc6i386updates".

This name corresponds with values given to the --repos parameter of "cobbler profile add".  If a profile has a --repos value that matches the name given here, that repo can be automatically set up during provisioning (when supported) and installed systems will also use the boot server as a mirror (unless "yum_post_install_mirror" is disabled in the settings file).  By default the provisioning server will act as a mirror to systems it installs, which may not be desirable for laptop configurations, etc.

Distros that can make use of yum repositories during kickstart include FC6 and later, RHEL 5 and later, and derivative distributions.

`--mirror`: The address of the yum mirror.  This can be an rsync:// URL, an ssh location, or a http:// or ftp:// mirror location.  Filesystem paths also work. It should specify an exact repository to mirror -- exactly one architecture
and one distribution. For multiple architectures specify multiple mirrors.  

Good URLs would resemble the following examples:

    rsync://yourmirror.example.com/fedora-linux-core/updates/6/i386 (for rsync protocol)
    http://mirrors.kernel.org/fedora/extras/6/i386/ (for http://)
    user@yourmirror.example.com/fedora-linux-core/updates/6/i386  (for SSH)

Experimental support is being developed for mirroring RHN content as `--mirror=rhn://channel-name`. The cobbler server must be RHEL5 or later, and you must have the relevant RHEL licensing entitlements. You will also need a version of yum-utils equal or greater to 1.0.4.

`--rpm-list`: By specifying a space-delimited list of package names for --rpm-list, one can decide to mirror only a part of a repo (the list of packages given, plus dependencies).  This may be helpful in conserving time, space and bandwidth.  For instance, when mirroring FC6 Extras, it may be desired to mirror just cobbler and koan, and skip all of the game packages.  To do this, use `--rpm-list="cobbler koan"`.

This option only works for http:// and ftp:// repositories, because it is powered by yumdownloader.  It will be ignored for other mirror types, such as local paths and rsync:// mirrors.

`--createrepo-flags`: Specifies optional flags to feed into the createrepo tool, which is called when "cobbler reposync" is run for the given repository.  The defaults are '-c cache'.

`--keep-updated`: Specifies whether or not to update the named repository during a normal "cobbler reposync".  The repo may still be updated by name. The repo should be synced at least once before disabling this feature.

`--mirror-locally`: When enabled, cobbler maintains a local mirror of the the external repository's content, and the kickstart files refer to this local mirror; this only applies to http:// and ftp:// URLs.  When disabled, cobbler sets the kickstart files to access the external repo directly.  If you have your own site-local repo on the same server, that would still classify as an external repo; so  disabling this option saves on the space of mirroring the content within that same server.

`--priority`: Specifies the priority of the repository (the lower the number, the higher the priority), which applies to installed machines using the repositories that also have the yum priorities plugin installed. The default priority for the plugin is 99, as is that of all cobbler mirrored repositories.

`--arch`: Specifies what architecture of this client repository.  By default this is the server's architecture, which may be incorrect for the clients.

`--yumopts`: Sets values for additional yum options that the repo should use on installed systems.  For instance if a yum plugin takes a certain parameter "alpha" and "beta", use something like --yumopts="alpha=2 beta=3".

`--breed`: Ordinarily cobbler's repo system will understand what you mean without supplying this parameter, though you can set it explicitly if needed.

## Management Classes and Resources

Cobbler can interface with external configuration management systems (CMS).  This is discussed elsewhere, in [Using cobbler with a configuration management system](Using cobbler with a configuration management system).

But it also has its own internal CMS, supporting two Resource types, packages and files, which are configured in that order. These resources are then grouped together via Management Classes, which are then linked to client profiles or systems. The fuller usage of this is discussed in the document [Built in configuration management](Built in configuration management).  What follows is an outline of setting up the server part of this CMS.

    cobbler mgmtclass add --name=string --comment=string [--packages=list] [--files=list]

`--name`: The name to apply to this mgmtclass. To add a mgmtclass to an existing system use something like (cobbler system edit --name="madhatter" --mgmt-classes="http mysql").

`--comment`: A comment that describes the functions of the management class.

`--packages`: Specifies a list of package resources required by the management class.

`--files`: Specifies a list of file resources required by the management class.

### Package Resources

    cobbler package add --name=string --comment=string \
      [--action={install|uninstall}] --installer={rpm|yum} [--version=string]

`--action`: Whether to install (default) or uninstall the package.

`--installer`: Which package manager to use.

`--version`: Which version of the package to install.

### File Resources

    cobbler file add --name=string --comment=string \
      [--action={create|remove}] --mode=string --group=string --user=string \
      --path=string [--template=string]

`--action`: Whether to create (default) or remove the file.

`--mode`, `--user`, `--group`:  UNIX-like file attributes.

`--path`: The absolute pathname for the file.

`--template`: The template for the file. (???)

## Displaying Configuration Entries

The following commands are usable regardless of how you are using cobbler.
"report" gives detailed configuration info. "list" just lists the names of items in the configuration.
Run these commands to check how you have cobbler configured.

    cobbler {distro|profile|system|repo|image|mgmtclass|package|file} \
      list

    cobbler {distro|profile|system|repo|image|mgmtclass|package|file} \
      report --name=[object-name]

Alternatively, you could look at the configuration files in /var/lib/cobbler to see the same information.  

## Deleting Configuration Entries

To remove a specific object, use the remove command with the object-name that was used to add it.

    cobbler {distro|profile|system|repo|image|mgmtclass|package|file} \
      remove --name=[object-name]

## Checking cobbler settings

After installing, run "cobbler check" to verify that cobbler's ecosystem is configured correctly.   Cobbler check will direct you on how to modify its config files using a text editor.

Any problems detected should be corrected, with the potential exception of DHCP related warnings where you will need to use your judgement as to whether they apply to your environment.  Run "cobbler sync" after making any changes to the configuration files to ensure those changes are applied to the environment.

It is especially important that the server name field be accurate in `/etc/cobbler/settings`, without this field being correct, kickstart trees will not be found, and automated installations will fail.

For PXE, if DHCP is to be run from the cobbler server, the dhcp configuration file should be changed as suggested by "cobbler check".  If DHCP is not run locally, the "next-server" field on the DHCP server should at minimum point to the cobbler server's IP and the filename should be set to "pxelinux.0".  Alternatively, cobbler can also generate your dhcp configuration file if you want to run dhcp locally -- this is covered in a later section.  If you don't already have a DHCP setup managed by some other tool, allowing cobbler to manage your DHCP environment will prove to be useful as it can manage DHCP reservations and other data.  If you already have a DHCP setup, moving an existing setup to be managed from within cobbler is relatively painless, although usage of the [DHCP management](DHCP management) feature is entirely optional.  If you are not interested in network booting via PXE and just want to use [Koan](Koan) to install virtual systems or replace existing ones, DHCP configuration can be totally ignored.  Koan also has a live CD capability that can be used to simulate PXE environments.

## Editing 

If you want to change a particular setting without doing an "add" again, use the "edit" command, using
the same name you gave when you added the item.  Anything supplied in the parameter list will overwrite
the settings in the existing object, preserving settings not mentioned.

    cobbler {distro|profile|system|repo|image|mgmtclass|package|file} \
      edit --name=string [parameterlist]

## Copying

Objects can also be copied:

    cobbler {distro|profile|system|repo|image|mgmtclass|package|file} \
      copy --name=oldname --newname=newname

## Renaming

Objects can also be renamed, as long as other objects don't reference them.

    cobbler {distro|profile|system|repo|image|mgmtclass|package|file} \
      rename --name=oldname --newname=newname

## Replicating

Cobbler can replicate configurations from a master cobbler server.  Each cobbler server is still
expected to have a locally relevant /etc/cobbler/cobbler.conf and modules.conf, as these files are not
synced. 

This feature is intended for load-balancing, disaster-recovery, backup, or multiple geography support.

    cobbler replicate --master=cobbler.example.org \
      [--distros=pattern] [--profiles=pattern] [--systems=pattern] \
      [--repos=pattern] [--images=pattern] [--prune] [--omit-data]

Cobbler can replicate data from a central server.  

Objects that need to be replicated should be specified with a pattern, such as `--profiles="webservers* dbservers*"` or `--systems="*.example.org"`.   All objects matched by the pattern, and all dependencies of those objects matched by the pattern (recursively) will be transferred from the remote server to the central server.  This is to say if you intend to transfer "*.example.org"
and the definition of the systems have not changed, but a profile above them has changed, the
changes to that profile will also be transferred.

In the case where objects are more recent on the local server, those changes will not be overridden locally.  

Common data locations will be rsync'ed from the master server unless `--omit-data` is specified.

To delete objects that are no longer present on the master server, use `--prune`.  Warning:  this will delete all object types not present on the remote server from the local server, and is recursive.   If you use prune, it is best to manage cobbler centrally and not expect changes made on the slave servers to be preserved.   It is not currently possible to just prune objects of a specific type.

## Rebuilding Configurations

    cobbler sync

Cobbler sync is used to repair or rebuild the contents /tftpboot or /var/www/cobbler when something has changed behind the scenes.  It brings the filesystem up to date with the configuration as understood by cobbler.   

Sync should be run whenever files in /var/lib/cobbler are manually edited (which is not recommended except for the settings file) or when making changes to kickstart files.  In practice, this should not happen often, though running sync too many times does not cause any adverse effects.  

If using cobbler for [DHCP management](DHCP management) or [DNS management](DNS management), sync does need to be run after systems are added to regenerate and reload the DHCP/DNS configurations.

The sync process can also be kicked off from the web interface.

## Extended Examples

This should make all of the above make more sense, by showing real world examples:

### Import Examples

Import is a very useful command that makes starting out with cobbler very quick and easy.

This example shows how to create a provisioning infrastructure from a distribution mirror or DVD ISO. Then a default PXE configuration is created, so that by default systems will PXE boot into a fully automated install process for that distribution.

You can use a network rsync mirror, a mounted DVD location, or a tree you have available via a network filesystem.

Import knows how to autodetect the architecture of what is being imported, though to make sure things are named correctly, it's always a good idea to specify --arch.  For instance, if you import a distribution named "fedora8" from an ISO, and it's an x86_64 ISO, specify --arch=x86_64 and the distro will be named "fedora8-x86_64" automatically, and the right architecture field will also be set on the distribution object.  If you are batch importing an entire mirror (containing multiple distributions and arches), you don't have to do this, as cobbler will set the names for things based on the paths it finds.

    cobbler check

    cobbler import --path=rsync://yourfavoritemirror.com/rhel/5/os/x86_64 
      --name=rhel5 --arch=x86_64
    # OR 
    cobbler import --path=/mnt/dvd --name=rhel5 --arch=x86_64
    # OR (using an external NAS box without mirroring)
    cobbler import --path=/path/where/filer/is/mounted --name=anyname \
      --available-as=nfs://nfs.example.org:/where/mounted/

    # wait for mirror to rsync...

    cobbler report

    cobbler system add --name=default --profile=name_of_a_profile1

    cobbler system add --name=AA:BB:CC:DD:EE:FF --profile=name_of_a_profile2

    cobbler sync


### Non-Import Tutorial Workflow

The following example uses a local kernel and initrd file (already downloaded), and 
shows how profiles would be created using two different kickstarts -- one for a web server
configuration and one for a database server.  Then, a machine is assigned to each profile.

    cobbler check

    cobbler distro add --name=rhel4u3 --kernel=/dir1/vmlinuz --initrd=/dir1/initrd.img

    cobbler distro add --name=fc5 --kernel=/dir2/vmlinuz --initrd=/dir2/initrd.img

    cobbler profile add --name=fc5webservers --distro=fc5-i386 --kickstart=/dir4/kick.ks \
      --kopts="something_to_make_my_gfx_card_work=42 some_other_parameter=foo

    cobbler profile add --name=rhel4u3dbservers --distro=rhel4u3 --kickstart=/dir5/kick.ks

    cobbler system add --name=AA:BB:CC:DD:EE:FF --profile=fc5-webservers

    cobbler system add --name=AA:BB:CC:DD:EE:FE --profile=rhel4u3-dbservers>

    cobbler report

### Repository Mirroring Workflow

The following example shows how to set up a repo mirror for two repositories, and create a profile
that will auto install those repository configurations on provisioned systems using that profile.

    cobbler check

    # set up your cobbler distros here.

    cobbler repo add  --name=fc6i386updates
      --mirror=http://mirrors.kernel.org/fedora/core/updates/6/i386/

    cobbler repo add  --name=fc6i386extras
      --mirror=http://mirrors.kernel.org/fedora/extras/6/i386/

    cobbler reposync

    cobbler profile add --name=p1 --distro=existing_distro_name \
      --kickstart=/etc/cobbler/kickstart_fc6.ks --repos="fc6i386updates fc6i386extras

### Virtualization Examples

For Virt, be sure the distro uses the correct kernel (if paravirt) and follow similar steps as above, adding additional parameters as desired:

   cobbler distro add --name=fc7virt [options...]

Specify reasonable values for the Virt image size (in GB) and RAM requirements (in MB):

    cobbler profile add --name=virtwebservers --distro=fc7virt \
      --kickstart=path --virt-file-size=10 --virt-ram=512 [...]

Define systems if desired.  koan can also provision based on the profile name.

    cobbler system add --name=AA:BB:CC:DD:EE:FE --profile=virtwebservers [...]

If you have just installed cobbler, be sure that the "cobblerd" service is running and that port 25151 is unblocked.

See the "koan" documentation for how to kick off guests using those profiles

