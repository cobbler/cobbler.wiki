## General

1. Clone the repository: `git clone git@github.com:cobbler/cobbler.git`
2. Install the development dependencies (see the individual distros)
3. Install the runtime dependencies (see the individual distros)
4. Optional: Configure your preferred IDE

### Docker
You can develop and test Cobbler in our development container. See [Developing and testing inside a Docker container](https://github.com/cobbler/cobbler/wiki/Testing#developing-and-testing-inside-a-docker-container) for more information on that.

### SUSE based distros

Development dependencies: `git`, `make`, `python3-devel`, `python3-pyflakes`, `python3-Sphinx`, `python3-sphinx_rtd_theme`, `rpm-build`

Runtime dependencies: Create a virtualenv and run `pip install .` on the project.

### Red Hat based distros

The preferred development platform is CentOS 7, you will also need the EPEL repository.
Get the latest epel-release RPM from

`http://download.fedoraproject.org/pub/epel/7/x86_64/repoview/epel-release.html`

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

For each successive run, do not run `make install` again, to avoid blowing away your configuration. 
Instead run `make clean` and `make devinstall`.

This will install Cobbler and restart apache/cobblerd, but move your configuration files and settings aside and restore them, rather than blindly overwriting them.

### IDEs to develop with

#### Pycharm

Just open the project and wait for Pycharm to initialize everything. The defaults should in most cases do the trick. 


## Debugging

If you need to debug a remote process, [rpdb](https://pypi.org/project/rpdb) provides some very nice capabilities beyond the standard python debugger, just insert an `import rpdb; rpdb.set_trace()` in your command line, and from the console:

````bash
nc localhost 4444
````

to connect to the debugger.

## Docs

We are using Sphinx and are publishing the docs to [Readthedocs](https://cobbler.readthedocs.io). The source can be
found in the `docs` folder.

We want to try to use the following rules:

- For first level headings should use `*` over and under the text.
- For second level headings should use `#` under the text.

## Patch process

You'd like to contribute features or fixes to Cobbler? Great! We'd love to have them.

It is highly recommended that you have a GitHub account if you would like to contribute code. Create an account, log in, and then go to https://github.com/cobbler/cobbler to "fork" the project.

Create a new branch named after the feature you are working on. Do the work on your local machine, please make sure your work passes Cobbler's coding standards (see [code](https://github.com/cobbler/cobbler/wiki/Code-Quality-Control)). Only then push to your personal GitHub branch (e.g. github.com/yourname/cobbler).

Then use the "submit pull request" feature of GitHub to request that the official repo pull in your changes. Be sure to include a full description of what your change does in the comments, including what you have tested (and other things that you may have not been able to test well and need help with).

If the patch needs more work, we'll let you know in the comments.

Do not mix work on different features in different pull requests/branches if at all possible as this makes it difficult to take only some of the work at one time, and to quickly slurp in some changes why others get hammered out.

Once we merge in your pull request, you can remove the branch from your repo if you like. The AUTHORS file is created automatically when we release.

## Branches

Cobbler has a development branch called "master" (where the action is), and branches for all releases that are in maintenance mode. All work on new features should be done against the master branch. If you want to address bugs then please target the latest release branch, also please submit the fix against master. If your fix is specific for a specific release version the submission against master is not needed.

````bash
git branch -r
git checkout <branch>
git checkout -b <new branch name>
````

## Website

The website should contain promotional material and more complex guides. More information about how to contribute there, can be found [here](https://github.com/cobbler/cobbler.github.io).
