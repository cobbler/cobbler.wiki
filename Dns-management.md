### Managing DNS with BIND or Dnsmasq

Cobbler can manage DNS automatically by using templates.   It supports either dnsmasq (which also provides DHCP) or BIND.  Most folks will probably want to choose bind.

To select using BIND, your /etc/cobbler/modules.conf should contain:

    [dns]
    module = manage_bind

    [dhcp]
    module = manage_isc

If you're using dnsmasq, it will look like this:



    [dns]
    module = manage_dnsmasq

    [dhcp]
    module = manage_dnsmasq



Please note this just selects your chosen management module, the flag that enables it is in /etc/cobbler/settings:



    manage_dns: 1

    

Since bind or dnsmasq is a soft-dependency you must install it yourself.  ''cobbler check'' will complain if you attempt to use DNS management without installing the required package.

### For BIND only: Restricting Zone Scope

You must define the zones to be managed by defining the manage_forward_zones and manage_reverse_zones options in the settings file.  The items listed in these values will directly map into zone files.  Hosts will go into their "best fit" as far as zone files.  To illustrate this:

If my settings looked like this:


    manage_forward_zones: ['foo.example.com', 'bar.foo.example.com']


The host 'baz.bar.foo.example.com' would go into the
'bar.foo.example.com' zone whereas the host 's1.foo.example.com' would
go into the 'foo.example.com' zone.

This only applies to BIND, dnsmasq works differently and everything just goes into the template.

### BIND Specific:  Default and Zone-specific Templating

Cobbler will use /etc/cobbler/bind.template and /etc/cobbler/zone.template as a starting point for the named.conf and individual zone files, respectively.  You may drop zone-specific template files in /etc/cobbler/zone_templates/ which will override the default.  For example, if you have a zone 'foo.example.com', you may create /etc/cobbler/zone_templates/foo.example.com which will be used in lieu of the default /etc/cobbbler/zone.template when generating the zone for foo.example.com.  This can be useful to define zone-specific records such as MX, CNAME, SRV, and TXT.

All template files must be user edited for the user's particular networking environment.  Read the file and understand how BIND works before proceeding.

The named.conf file as well as all zone files will be updated each time ''cobbler sync'' is run, and not until then, so it is important to remember to use ''cobbler sync'' when using this feature.

### BIND Specific: Misc

Note that your system interface(s)'''MUST''' have a --dns-name set in order for it to be considered for inclusion in the zone files.  You can set a different --dns-name on multiple interfaces on the same system and they will each get their own respective entries.  If 'cobbler system report' shows that your dns-name is unset, you must set it (e.g. cobbler system edit --name foo.example.com --dns-name foo.example.com).

The serial on the zone files is the UNIX epoch time (e.g. seconds since 1970-01-01 00:00:00 UTC).  Be aware of this because records wont propagate if your clock is set back (and thus your serials stop rolling forward).

### BIND Specific: Examples

This is an example of how to use the options in the settings file (Note the reverse zones are NOT in arpa-notation, this is a common gotcha):


    manage_forward_zones: ['foo.example.com', 'bar.foo.example.com']

    manage_reverse_zones: ['10.0.0', '192.168', '172.16.123']
