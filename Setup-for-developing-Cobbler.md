## General

1. Clone the repository: `git clone git@github.com:cobbler/cobbler.git`
2. Install the development dependencies (see the individual distros)
3. Install the runtime dependencies (see the individual distros)
4. Optional: Configure your preferred IDE

## SUSE based distros

Development dependencies: `git`, `make`, `python3-devel`, `python3-pyflakes`, `python3-Sphinx`, `python3-sphinx_rtd_theme`, `rpm-build`

Runtime dependencies: Create a virtualenv and run `pip install` on the project.

## Redhat based distros

The preferred development platform is CentOS 7, you will also need the EPEL repository.
Get the latest epel-release RPM from ``http://download.fedoraproject.org/pub/epel/7/x86_64/repoview/epel-release.html``

Install development dependencies:

````
# yum install git make python-devel pyflakes python-pep8 python-sphinx rpm-build
````

Install runtime dependencies:

````
# yum install python-netaddr python-simplejson PyYAML python-cheetah httpd mod_wsgi
````

Initially, to run Cobbler without using packages:

````
# make install
````

For each successive run, do not run make install again. To avoid blowing away your configuration, run: `make webtest`

This will install Cobbler and restart apache/cobblerd, but move your configuration files and settings aside and restore them, rather than blindly overwriting them.

You can now run Cobbler commands and access the web interface.

## IDEs to develop with

### Pycharm

Just open the project and wait for Pycharm to initialize everything. The defaults should in most cases do the trick. 