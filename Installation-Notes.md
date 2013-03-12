# Installation Notes
The purpose of this page is to document installation requirements (especially when installing from source) on distros that don't have official packaging or for those that want the most up to date version of cobbler.
### Debian Squeeze (2.3.0 devel tested on 6.0.4)
To install cobbler from source on Debian Squeeze, the following steps need to be made:
<pre>
apt-get install make # for build
apt-get install git # for build
apt-get install python-yaml
apt-get install debmirror  # for debian reposync
apt-get install createrepo # for managing yum repos
apt-get install python-dateutil
apt-get install python-cheetah
apt-get install python-netaddr
apt-get install python-simplejson
apt-get install python-urlgrabber
apt-get install libapache2-mod-wsgi
apt-get install python-django
apt-get install atftpd
</pre>
for downloading rpm package we need to have the command reposync that
comes with the package yum-utils, however in debian squeeze the package is not available
and therefore we need to install the package version from ubuntu
<pre>
wget http://nl.archive.ubuntu.com/ubuntu/pool/universe/y/yum-utils/yum-utils_1.1.26-0ubuntu1_amd64.deb
dpki -i yum-utils_1.1.26-0ubuntu1_amd64.deb
</pre>

# Git clone the source and perform an install
<pre>
cd /usr/local/src
git clone https://github.com/cobbler/cobbler.git
cd cobbler
make
make install
</pre>

<pre>
a2enmod proxy
a2enmod proxy_http
a2enmod rewrite
ln -s /srv/tftp /var/lib/tftpboot
chown www-data /var/lib/cobbler/webui_sessions
mkdir /var/lib/cobbler/webui_cache
chown www-data /var/lib/cobbler/webui_cache
</pre>

* Change all /var/www/cobbler in /etc/apache2/conf.d/cobbler.conf to /usr/share/cobbler/web
<pre>
sed -i 's/\/var\/www/\/srv\/www/g' /etc/apache2/conf.d/cobbler.conf
</pre>
* init script
  - add Required-Stop line
  - path needs to be /usr/local/... or fix the install location
</pre>

The same steps will most likely be required on the current 2.2.x stable branch.