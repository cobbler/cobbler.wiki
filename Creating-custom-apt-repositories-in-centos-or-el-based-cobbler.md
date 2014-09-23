# Introduction

I setup a build for ubuntu 12.04 and found that the standard alt/server iso's were missing some basic packages like ntp and autofs. Seems like Canonical were not serious about ubuntu as a server os at this time, but 14.04 does have these important packages. We have a policy of not installing from the internet and most servers don't have internet access, so I had to work out how to create custom apt repos that you could drop .deb packages into.

You could argue I could have rebuild the 12.04 distro and added the missing packages, however that makes it not standard and ubuntu do release updates from time to time (we are currently up to 12.04.5). Thus I decided to create a custom repo.

Note that you need to use the alt/server isos for cobbler as these are the ones that support the debian installer, as apposed to the desktop ubuntu installer called Ubiquity.

ubuntu 14.04 now supports kickstarting; check the install guide for details on this.

This is how to setup a apt repo on a centos/el based cobbler. That is the os does not nativly know how to deal with deb packages or apt repos.

