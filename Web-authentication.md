### Authentication

Authorization controls who has access to your cobbler server, what they can do is covered by "Authorization", which is a second step (see [Web Authorization](Web Authroization)).   This is governed by a setting in /etc/cobbler/modules.conf.

This page will document the various options to explain what each of them does.

### Deny All (Default) 

    [authentication]
    module = authn_denyall


This disables all external XMLRPC modifications, and also disables the Cobbler Web interface.   Use this if you do not want to allow any external access and do not want
to use the web interface.  This is the default setting in Cobbler for new installations, forcing users to decide what sort of remote security they want to have, and is intended to make sure they think about that decision, rather than having access on by default.

### Digest

    [authentication]
    module = authn_configfile

This option uses a simple digest file to hold username and password information.  This is a great option if you do not have a Kerberos or LDAP server to authenticate against and just want something simple.

Add additional remote users by running the following:

    htdigest /etc/cobbler/users.digest "Cobbler" $username

Be sure to change your default password for the "cobbler" user as soon as you set this up.

   htdigest /etc/cobbler/users.digest "Cobbler" cobbler
   
You can also choose to just add a new account and delete the "cobbler" line from the file.

### Defer to Apache / Kerberos

   [authentication]
   module = authn_passthru

This option lets Apache do the authorization and Cobbler will defer to what it decides.  This is how Cobbler implements Kerberos support.  See CobblerWithKerberos for details.
This could be modified to do things other than Kerberos if so desired.

### LDAP

    [authentication]
    module = authn_ldap

This option authenticates against LDAP using parameters from /etc/cobbler/settings.  See CobblerWithLdap for more       information.  This is a direct connection to LDAP without
relying on Apache.

### Spacewalk

    [authentication]
    module = authn_spacewalk

This module allows http://fedorahosted.org/spacewalk to use it's own specific authorization scheme to log into Cobbler, since Cobbler is a software service used by Spacewalk.

There are settings in /etc/cobbler/settings to configure this, for instance redhat_management_permissive if set to 1 will enable users with admin rights in Spacewalk (or RHN Satellite Server) to access Cobbler web using the same username/password combinations.  

This module requires that the address of the Spacewalk/Satellite server is configured in /etc/cobbler/settings (redhat_management_server)

### Testing

   [authentication]
   module = authn_testing

This is for development/debug only and should never be used in production systems.  The user "testing/testing" is always let in, and no other combinations are accepted.

### User Supplied

See CobblerModule and copy the signature of any existing cobbler authentication module to write your own that conforms to your organization's specific security requirements.
Then just reference that module name in /etc/cobbler/modules.conf, restart cobblerd, and you're good to go.
