### Customizable Authorization 

This article describes how to limit access of users to specific aspects of Cobbler, or to wall off validated users (via some external authentication mechanism) from access to Cobbler.

For information on authentication, the first step in the security process, see [Web Authentication](Web Authentication).  Authorization happens once users are authenticated and controls who, once allowed in, can do what to what.

(Note that this applies to the [Cobbler Web Interface](Cobbler web interface) and [XMLRPC](XmlRpc) only -- the local cobbler instance can be modified with the command line tool "cobbler" as the root user, regardless of authorization policy.)

Authentication choices are set in /etc/cobbler/modules.conf.   This document covers the various choices that ship with cobbler and points to further information.

## Module Choices

### Allow All ###

Example:

    [authorization]
    module = authz_allowall

This module permits any user who has passed through authorization successfully to do anything they need to do, regardless of username.  This is a valid choice if you have
a limited amount of trusted admins and are authenticating against a source that only has those accounts.  For instance, if you are using the digest authentication module this
may be a good choice.  If you are authenticating against an entire companies's LDAP server or Kerberos server, however, this is NOT a good choice.

### Config File

Example:

    [authorization]
    module = authz_configfile

This uses the simple file /etc/cobbler/users.conf to provide a list of what users can access the server.  The format is described below in a seperate section.  There are no
semantics given to groups and any listed user can access cobbler to make any changes requested.  Users not in this file do not have access.  An example use of this setting
would be if you wanted to authenticate admins against Kerberos (see CobblerWithKerberos) but kerberos contained other passwords and you wanted to completely deprive users
in your whitelist from being able to make changes

### Ownership

Example:

    [authorization]
    module = authz_ownership

This is similar to authz_configfile but now enforces group dynamics.  Each file in the users file (format described below) belongs to a group.  

The module keeps users from modifying distributions, profiles, or system records that they do not have access to.  This is a good choice if you are using cobbler in a large
company, have multiple levels of administrators, or want to grant access to users to control specific systems.

If a user is an a group named "admin" or "admins" they will be able to edit any object regardless of the ownership information stored on that object in Cobbler.

Here's an example of storing ownership details in Cobbler:

     cobbler system edit --name=system-name --owner=dbagroup,pete,mac,jack

This policy is rather detailed, so see more at AuthorizationWithOwnership for the full details on how this works.

### User Supplied Module 

The above authentication systems aren't expected to work for everyone.

As with any CobblerModule, users can write their own, and if they wish, submit them to the mailing list for others to use.  This allows
for developing even finer grained access control, or adapting cobbler to more custom/unusual configurations.

Using something like authz_ownership as a base would probably provide a very good place to start.  If you develop something interesting
you think others may want to use for policy, sharing is greatly appreciated!

### File Format

The file /etc/cobbler/users.conf is there to configure alternative authentication modes for modules like authz_ownership and authz_configfile.  In the default cobbler configuration (authz_allowall), this file is IGNORED, as is indicated by the comments in the file. 

Here's a sample file defining a few users and groups:

    [admins]
    admin = ""
    cobbler = ""
    mdehaan = ""

    [superlab]
    obiwan = ""
    luke = ""

    [basement]
    darth = ""


Note that how this file is used depends entirely on what you have in /etc/cobbler/modules.conf (as described above in "Module Choices").   After changing modules.conf, cobblerd must be restarted in order for the changes to take effect.

You'll note the values have the "equals quote quote" after them.  These values are currently required, but ignored.  Basically they are reserved
for later use.
