# Introduction

I setup a build for ubuntu 12.04 and found that the standard alt/server iso's were missing some basic packages like ntp and autofs. Seems like Canonical were not serious about ubuntu as a server os at this time, but 14.04 does have these important packages. We have a policy of not installing from the internet and most servers don't have internet access, so I had to work out how to create custom apt repos that you could drop .deb packages into.

You could argue I could have rebuild the 12.04 distro and added the missing packages, however that makes it not standard and ubuntu do release updates from time to time (we are currently up to 12.04.5). Thus I decided to create a custom repo.

Note that you need to use the alt/server isos for cobbler as these are the ones that support the debian installer, as apposed to the desktop ubuntu installer called Ubiquity.

ubuntu 14.04 now supports kickstarting; check the install guide for details on this.

Its probably wise to stick with the ubuntu Long Term Support (LTS) releases. A new release of Ubuntu comes out every 6 months and the LTS releases come out every 2 years and are supported for 5 years.

This is how to setup a apt repo on a centos/el based cobbler. That is the os does not nativly know how to deal with deb packages or apt repos. Also this is tested with ubuntu; it would probably work with debian.

I mainly followed this guide: http://troubleshootingrange.blogspot.co.uk/2012/09/hosting-simple-apt-repository-on-centos.html. Credit to that author :)

# Setup el for debian packages

This is what I had to do on centos 6.5:

Add the epel repo (down the epel rpm for setting this up), then add these deb compat packages:

    # yum install dpkg dpkg-devel gnupg2 perl-TimeDate

# Add a apt repo to cobbler

Go to the cobbler web page click on Repos then New repo:
* Set arch to x86_64.
* breed apt.
* Untick keep updated (not being synced from a remote repo).
* Give it a name (we called it dh-ub1204-x86_64). Apt supports multiple archs in a repo, but cobbler restricts to a single architecture.
* Set Apt Components: main
* Set Apt Dist: stable

If you are using the command line, the repo will look like this:

    # cobbler repo report --name=my-ub1204-x86_64
      Name                           : my-ub1204-x86_64
      Apt Components (apt only)      : ['main']
      Apt Dist Names (apt only)      : ['stable']
      Arch                           : x86_64
      Breed                          : apt
      Comment                        :
      Createrepo Flags               : <<inherit>>
      Environment Variables          : {}
      Keep Updated                   : False
      Mirror                         :
      Mirror locally                 : True
      Owners                         : ['admin']
      Priority                       : 99
      RPM List                       : []
      Yum Options                    : {}

