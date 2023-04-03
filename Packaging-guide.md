## General

The preferred way of developing the packaging of cobbler is the [Open Build Service](https://build.opensuse.org).

For versions smaller or equal to 3.3.3 we have used `debbuild` for generating `.deb` packages.

Distros we want to successfully create packages for:

* CentOS
* Debian
* Fedora
* openSUSE
* SLES
* Ubuntu

## Example `_service` for the OBS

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

If you are packaging version 3.3.3 or later you may commit the `<param name="extract">` that mentions the patch and `rpmlintrc`.

## Example for the Project config for OBS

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

1. Setup your build environment for the OBS (https://openbuildservice.org/help/manuals/obs-user-guide/art.obs.bg.html).
2. `osc bco systemsmanagement cobbler`
3. `osc service runall`
4. Remove the old sources (look at the date where the files were last modified).
5. Now work on whatever you want.
6. `osc ar`: To apply changes.
7. `osc vc`
8. `osc ci`
9. Wait until the build succeeds for all distros and platforms.
10. Submit the package against `systemsmanagement:cobbler`

## Detailed instructions for the OBS (creating from scratch)

1. Setup your build environment for the OBS (https://openbuildservice.org/help/manuals/obs-user-guide/art.obs.bg.html).
2. Create your home project (if you haven't done this already).
3. Use my project config from above and possibly adjust it to your special needs.
4. Create a package (you can name it however you want) in your home project.
5. Create and Check the created package out on your local system.
6. Create in the empty directory a file called `_service` and put the content from above in there. (Maybe you want to use your own Github link, so adjust it to your needs.
7. `osc service runall`: This downloads the sources and unpacks the needed files.
8. `osc ar`: This adds and removes all files which are changed and adds them to the obs source control.
9. `osc vc`: Create a stub version entry for the OBS.
10. `osc ci`: Save the entry and exit the editor. If needed press `c)` for "Continue" if the buildservice complains that you didn't change the message.
11. Now the package should build on the server.

## Create a patch & submit it

> If you submit a patch your changes are considered urgent. If you changes are not urgent please submit a normal PR which just adjusts the python code. We have automated the build so pre-releases are quickly available. Stable releases are available depending on the distribution. 

1. Fork the Cobbler Repository
2. Create a branch for your fix
3. In the spec file add the line `PatchN: 000N-patchname.patch`, where `N` is the next number which is available.
4. Add in the setup section the patch with the snippet from below.
5. Add the patch itself in the `patches/` folder and put it into one of the following folders `debian` for deb based installations or `suse` for rpm based installations.
6. Submit a PR for the according release branch(es) and submit a separate PR to master for the changes if this is needed.

Snippet for patching debbuild:

````
# Apply debian patches
%if %{_vendor} == "debbuild"
%patch -P 0  -p1
%endif
````

## Build RPMs/DEBs using Docker

1. Make sure docker and docker-compose are installed
2. Use docker-compose to build rpms for the various distros
   ```
   make clean
   docker-compose build --parallel
   docker-compose up
   ```
3. RPMs are in rpm-build/

## Creating a new PyPi release


This is as easy as executing the following three commands:

1. `docker build -f release.dockerfile -t cobbler-release:latest .`
2. `docker run -v <PATH_TO_PROJECT>/cobbler:/build --name cobbler-release cobbler-release:latest`
3. `python3 -m twine upload dist/*` (This command currently can only be run by @brejoc and @SchoolGuy due to permissions.)

That the last command works you need to have twine already installed.

Currently we have 2 GitHub actions for automatic releases to Pypi.
- [Stable release](https://github.com/cobbler/cobbler/blob/master/.github/workflows/release.yml)
- [Master release](https://github.com/cobbler/cobbler/blob/master/.github/workflows/release_master.yml)