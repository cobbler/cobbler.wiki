### Introduction

There is another approach for creating a local repository for use during installations.

I'm doing this using Cobbler 2.6.9 on a Scientific Linux 6x machine. (Should be the same as CentOS). I did this using the command line because I found some difficulties using the GUI to do the same thing.

### Steps

Collect the RPMs into a staging area. It is from here that the reposync command will copy the files from:

    # mkdir $PWD/myrpmstagearea/
    # cp /my/private/rpms/* $PWD/myrpmstagearea/

Now create your repository entry in the cobbler system:

    # cobbler repo add \
          --arch x86_64 \
          --breed rsync \
          --comment "Local copy of my RPMs." \
          --keep-updated No \
          --name myrpms \
          --mirror-locally Yes \
          --mirror $PWD/myrpmstagearea

### Notes/Clarifications:

* The _arch_ you should set as you need.
* The _breed_ needs to be 'rsync' since this is how cobbler will copy over the files from your staging area to the internal storage.
* The use of _keep-updated No_ means that when a reposync is called without specifying this repo specifically Cobbler will not try to copy over the RPMs again.
* _mirror-locally Yes_ orders Cobbler to copy the files from the staging area to the internal storage.
* The _mirror_ designation is of where you'll be leaving the RPMs so that when reposync specifies this repo the files can be refreshed. If you remove a file/RPM from there it will be reflected in the internal Cobbler storage. N.B. You must use the full path to this location.
* The path of _/my/private/rpms/*_ could be the same as your staging area but I didn't want to do it that way.

The use of the _createrepo_ command won't need to be done manually since the reposync will do it for you and create all necessary files for you including the config.repo file that is needed.