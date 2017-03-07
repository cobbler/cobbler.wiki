If you're mirroring repositories using the rhn:// protocol on an RHEL6 system, those mirrors will cease to work after you migrate your server from RHN to RHSM.  Note that RHN is scheduled to be disabled in July 2017, so you must migrate RHN systems to RHSM on or before that time if you want them to continue to mirror Red Hat repositories.

RHSM repositories use SSL client certificates for authentication, so you must have a RHSM-registered system to obtain the certificates required.

Starting with https://github.com/cobbler/cobbler/pull/1763 you can use cobbler to mirror those repositories.  If you're working from an older release of cobbler, you can patch action_reposync.py to work, based on the changes made in #1763.  Note:  if you patch action_reposync.py, you must restart cobblerd.

Below are the steps for migrating your system, and editing your repositories so that you can continue mirroring.

# Migrate server from RHN to RHSM

Simply follow the directions Red Hat provides here:  https://access.redhat.com/articles/1161543

# Edit repositories
## Obtain certificate names
## Edit Repo
Change the breed from rhn to yum
Change the URL (details TBD)
Add advanced yum options (details TBD)
## Test

# debugging
Edit/create /etc/sysconfig/cobblerd, and add 

    URLGRABBER_DEBUG=1
    export URLGRABBER_DEBUG
