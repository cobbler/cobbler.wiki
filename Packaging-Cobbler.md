## General

The preferred way of developing the packaging of cobbler is the Open Build Service. We would like to use `debbuild` for generating `.deb` files.

Distros we want to successfully create packages for:

* Debian
* Ubuntu
* SLES
* openSUSE
* CentOS
* Fedora

In the following you will see the `_service`-file which we recommend:

````xml
<services>
  <service mode="disabled" name="obs_scm">
    <param name="url">git://github.com/openSUSE/cobbler.git</param>
    <param name="scm">git</param>
    <param name="revision">fix-rpmlint-errors</param>
    <param name="extract">cobbler.spec</param>
    <param name="extract">cobbler.rpmlintrc</param>
    <param name="extract">patches/debian/0001-cobbler-completition-adjust-bash-shebang.patch</param>
  </service>
  <service mode="disabled" name="set_version"/>
  <service name="tar" mode="buildtime"/>
  <service name="recompress" mode="buildtime">
    <param name="compression">gz</param>
    <param name="file">*.tar</param>
  </service>
</services>
````

In the following there is an example config for your project you build cobbler in:

````xml
<project name="home:SchoolGuy">
  <title/>
  <description/>
  <person userid="SchoolGuy" role="maintainer"/>
  <repository name="xUbuntu_19.10">
    <path project="Ubuntu:debbuild" repository="Ubuntu_19.10"/>
    <path project="openSUSE:Tools" repository="xUbuntu_19.10"/>
    <path project="Ubuntu:19.10" repository="universe"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="xUbuntu_19.04">
    <path project="Ubuntu:debbuild" repository="Ubuntu_19.04"/>
    <path project="openSUSE:Tools" repository="xUbuntu_19.04"/>
    <path project="Ubuntu:19.04" repository="universe"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="xUbuntu_18.04">
    <path project="Ubuntu:debbuild" repository="Ubuntu_18.04"/>
    <path project="openSUSE:Tools" repository="xUbuntu_18.04"/>
    <path project="Ubuntu:18.04" repository="universe"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="openSUSE_Tumbleweed">
    <path project="openSUSE:Tools" repository="openSUSE_Tumbleweed"/>
    <path project="openSUSE:Factory" repository="snapshot"/>
    <arch>i586</arch>
    <arch>x86_64</arch>
  </repository>
  <repository name="openSUSE_Leap_15.1">
    <path project="openSUSE:Tools" repository="openSUSE_15.1"/>
    <path project="openSUSE:Leap:15.1" repository="standard"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="openSUSE_Leap_15.0">
    <path project="openSUSE:Tools" repository="openSUSE_15.0"/>
    <path project="openSUSE:Leap:15.0" repository="standard"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="SUSE_SLE-15-SP1_GA_standard">
    <path project="openSUSE:Tools" repository="SLE_15_SP1"/>
    <path project="SUSE:SLE-15-SP1:GA" repository="standard"/>
    <arch>i586</arch>
    <arch>x86_64</arch>
    <arch>ppc</arch>
    <arch>ppc64</arch>
    <arch>s390x</arch>
    <arch>aarch64</arch>
    <arch>ppc64le</arch>
  </repository>
  <repository name="SLE_15">
    <path project="openSUSE:Tools" repository="SLE_15"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="SLE_12_SP4">
    <path project="openSUSE:Tools" repository="SLE_12_SP4"/>
    <path project="SUSE:SLE-12-SP4:GA" repository="standard"/>
    <arch>x86_64</arch>
  </repository>
  <repository name="RHEL_7">
    <path project="openSUSE:Tools" repository="RHEL_7"/>
    <arch>x86_64</arch>
    <arch>ppc64</arch>
  </repository>
  <repository name="Fedora_31">
    <path project="openSUSE:Tools" repository="Fedora_31"/>
    <arch>x86_64</arch>
    <arch>armv7l</arch>
    <arch>aarch64</arch>
    <arch>ppc64le</arch>
  </repository>
  <repository name="Fedora_30">
    <path project="openSUSE:Tools" repository="Fedora_30"/>
    <arch>x86_64</arch>
    <arch>i586</arch>
    <arch>armv7l</arch>
    <arch>aarch64</arch>
    <arch>ppc64le</arch>
  </repository>
  <repository name="Fedora_29">
    <path project="openSUSE:Tools" repository="Fedora_29"/>
    <arch>x86_64</arch>
    <arch>i586</arch>
    <arch>armv7l</arch>
    <arch>aarch64</arch>
    <arch>ppc64le</arch>
  </repository>
  <repository name="Debian_10">
    <path project="Debian:debbuild" repository="Debian_10"/>
    <path project="openSUSE:Tools" repository="Debian_10"/>
    <arch>i586</arch>
    <arch>x86_64</arch>
  </repository>
</project>
````

## Detailed instructions for the OBS (working onwards)

1. Setup your build environment for the OBS. (https://openbuildservice.org/help/manuals/obs-beginners-guide/#sec.obsbg.req & https://openbuildservice.org/help/manuals/obs-beginners-guide/#sec.obsbg.uc.newprj)
2. `osc bco systemsmanagement cobbler`
3.  

## Detailed instructions for the OBS (creating from scratch)

1. Setup your build environment for the OBS. (https://openbuildservice.org/help/manuals/obs-beginners-guide/#sec.obsbg.req & https://openbuildservice.org/help/manuals/obs-beginners-guide/#sec.obsbg.uc.newprj)
2. 

## Create a patch & submit it
