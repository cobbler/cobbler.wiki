## Choose Your Own Adventure

Cobbler has its own simple configuration management system
for templating config files and such built into its core: see
[Built in Configuration Management](Built in configuration management).
But if you need a full configuration management framework, cobbler can
also help you manage that framework and integrate it in with your
install environment.

## About This Topic

Provisioning is just one part of the battle of system management. You will probably also want a way to manage machines when they are up, using a configuration management system such as puppet, cfengine, bcfg2, Chef, etc.

Cobbler doesn't force you to chose a particular one (or to use one at all), though it helps if you do some things to link cobbler's profiles with the "profiles" of the configuration management system. This, in general, makes management of both a lot easier.

Currently cobbler has better support for puppet than for other configuration management systems. The examples below deal with Puppet, though we can extend Cobbler to work with other systems -- just let us know what you'd like to see.

## Basic Bootstrapping

[David Lutterkort has a walkthrough for kickstart here](http://watzmann.net/blog/2006/12/kickstarting-into-puppet.html).

(I would add that cobbler can, if you want, also mirror the extras
repository and configure the remote systems to use those
repositories. This is a good thing if you are going to be using
your config management tool to install packages -- a local mirror
for a lot of machines will ease your network bandwidth and make
things faster. So, you might want to let cobbler handle the repo
line in the linked example.)

## Packages

You'll probably want to deploy a rather minimal package set if you
are using a config management system and then use the config
management system to describe what packages should be installed.
This shifts set up from install time to constant (real time).
However, you are welcome to install as much in kickstart as you
like.

## Puppet support

### Keeping Class Mappings In Cobbler

First, we assign management classes to distro, profile, or system
objects.

    cobbler distro edit --name=distro1 --mgmt-classes="distro1"
    cobbler profile add --name=webserver --distro=distro1 --mgmt-classes="webserver likes_llamas" --kickstart=/etc/cobbler/my.ks
    cobbler system edit --name=system --profile=webserver --mgmt-classes="orange" --dns-name=system.example.org

For Puppet, the --dns-name (shown above) must be set because this
is what puppet will be sending to cobbler and is how we find the
system. Puppet doesn't know about the name of the system object in
cobbler. To play it safe you probably want to use the FQDN here
(which is also what you want if you were using Cobbler to manage
your DNS, which you don't have to be doing).

### External Nodes

For more documentation on Puppet's external nodes feature, see docs.puppetlabs.com

Cobbler provides one, so configure puppet to use
/usr/bin/cobbler-ext-nodes:

    [main]
    external_nodes = /usr/bin/cobbler-ext-nodes

Note: if you are using puppet 0.24 or later then you will want to
also add the following to your configuration file

    node_terminus = exec

You may wonder what this does. This is just a very simple script
that grabs the data at the following URL, which is a URL that
always returns a YAML document in the way that Puppet expects it to
be returned. This file contains all the parameters and classes that
are to be assigned to the node in question. The magic URL being
visited is powered by Cobbler.

    http://cobbler/cblr/svc/op/puppet/hostname/foo

(for developer information about this magic URL, visit
[https://fedorahosted.org/cobbler/wiki/ModPythonDetails](https://fedorahosted.org/cobbler/wiki/ModPythonDetails)
)

And this will return data such as:

    ---
    classes:
        - distro1
        - webserver
        - likes_llamas
        - orange
    parameters:
        tree: 'http://.../x86_64/tree'

Where do the parameters come from? Everything that cobbler tracks
in "--ks-meta" is also a parameter. This way you can easily add
parameters as easily as you can add classes, and keep things all
organized in one place.

What if you have global parameters or classes to add? No problem.
You can also add more classes by editing the following fields in
/etc/cobbler/settings:

    
    # cobbler has a feature that allows for integration with config management
    # systems such as Puppet.  The following parameters work in conjunction with 
    
    # --mgmt-classes  and are described in furhter detail at:
    # https://fedorahosted.org/cobbler/wiki/UsingCobblerWithConfigManagementSystem
    mgmt_classes: []
    mgmt_parameters:
       from_cobbler: 1

### Alternate External Nodes Script

Attached at puppet\_node.py is an alternate external node script
that fills in the nodes with items from a manifests repository (at
/etc/puppet/manifests/) and networking information from cobbler. It
is configured like the above from the puppet side, and then looks
for /etc/puppet/external\_node.yaml for cobbler side configuration.
The configuration is as follows.

    base: /etc/puppet/manifests/nodes
    cobbler: <%= cobbler_host %>
    no_yaml: puppet::noyaml
    no_cobbler: network::nocobbler
    bad_yaml: puppet::badyaml
    unmanaged: network::unmanaged

The output for network information will be in the form of a pseudo
data structure that allows puppet to split it apart and create the
network interfaces on the node being managed.

## Chef support

Documentation to be added

## cfengine support

Documentation to be added

## bcfg2 support

Documentation to be added

## Conclusion

Hopefully this should get you started in linking up your
provisioning configuration with your config management
implementation. The examples provided are for Puppet, but we can
(in the future) presumably extend --mgmt-classes to work with other
tools ... just let us know what you are interested in, or perhaps
take a shot at creating a patch for it.

### Attachments

-   [puppet\_node.py](/cobbler/attachment/wiki/UsingCobblerWithConfigManagementSystem/puppet_node.py)
    (2.5 kB) -Alternate External Nodes Script, added by shenson on
    12/09/10 20:33:36.

