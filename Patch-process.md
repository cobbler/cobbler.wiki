## Patches And Stuff

You'd like to contribute features or fixes to Cobbler? Great! We'd
love to have them.

A few tips:

It's always easier if you start from a git checkout, as git makes
it very easy to do patches. You won't have to run "patch" manually
and stuff like that, nor will you have to maintain a seperate tree
(though see
[PeopleWithRemoteGitBranches](/cobbler/wiki/PeopleWithRemoteGitBranches)
... we are BIG fans of github.com and folks that do host a remote
branch)

    git clone git://git.fedorahosted.org/cobbler 

If you have problems cloning over git protocol (which is much
faster), you can also try http ...

    git clone http://git.fedorahosted.org/git/cobbler

Cobbler has two important branches, a devel branch called "master"
(where the action is), and the stable branch for sustaining the
current release and making bugfixes on it.

Just to see what's there:

    git branch -r

A checkout will get you the "master" (development) branch
automatically. If you want to suck down another branch, you need to
do something like:

    git checkout --track -b my-release16 origin/release16

If you ever want to use that branch again, BTW, you can just do:

    git-checkout my-release16

If you want to update your checkout to the latest git source, from
any branch (for example, master):

    git fetch origin && git rebase origin/branchname local-branchname

(Technically you could do "git pull" with no arguments though this
keeps the trees looking nicer).

Now, make your changes. To see the differences you've made since
last commit:

    git diff HEAD

At any time when you want to stay up to date with what's going on
in the main repo you can do the fetch/rebase step as many times as
you want. This makes all your changes be modified as if they were
applied to the latest on the remote branch.

To revert your changes:

    git checkout -f                     # All changes
    git checkout -f cobbler/cobbler.py  # A specific file

Once you have your changes made, test them:

    make webtest
    cobbler ...
    cobbler ...

If you are adding a larger feature, commit often to describe the
changes you are making to files. It is also nice if you update the
CHANGELOG file in the root of the repo to describe any new
features/bugs you add.

    git-commit -a

And once you have the checkout working like you want, submit the
patch to cobbler-devel@lists.fedorahosted.org. Join the list here:
[https://fedorahosted.org/mailman/listinfo/cobbler-devel](https://fedorahosted.org/mailman/listinfo/cobbler-devel),
even if you pick digest mode or "suspend delivery", you need to a
list member to post. (This cuts down on spam).

You can then use "git-format-patch" and attach the patches to the
body of the message (not inline), so that they can be downloaded
and applied with "git am". Patches in the body of the message can
often be munged by mail readers, so this is why we like
attachments.

Always include a few lines in the email (or more, if neccessary),
explaining what your patch does.

Other interesting git-commands, that you may not need initially:

    git-add                            # add a new file to source control that wasn't there before
    git-reset                          # revert changes, especially with git-reset --hard
    git-log                            # look at changes
    git-branch, git-merge, git-rebase  # if you want to create branches yourself, understand all of these
    git-blame                          # see who changed what/where
    git-rm                             # remove a file from source control

## Standards

We're not overly picky, but please follow the usual python stuff
when you can.

-   under\_scores, not [CamelCase](/cobbler/wiki/CamelCase)
-   spaces, not tabs
-   avoid one line if statements
-   keep things simple -- make sure everyone can read and
    understand your code -- avoid "magic"
-   use modules that are available in EPEL or the base OS,
    otherwise they have to be packaged with the app
-   at least for now we have to support Python 2.3 for Cobbler and
    Python 2.2 for koan, so stay away from metaclasses and fancy stuff
    :)

You're also highly encouraged to hang out in \#cobbler and
\#cobbler-devel on irc.freenode.net, as there are folks around to
answer questions, etc.

## Advanced Usage

As mentioned earlier, if you like git (and who doesn't, after
getting the hang of it), you can host your own remote git branch,
and this is in many ways easier than dealing with patches. See the
information about this at
[PeopleWithRemoteGitBranches](/cobbler/wiki/PeopleWithRemoteGitBranches),
which includes a list of several other branches of Cobbler and
Koan.

See also github's instructions for setting up a "fork" (it's not
really a fork, but hey, that's what they call it), here:
[http://github.com/guides/fork-a-project-and-submit-your-modifications](http://github.com/guides/fork-a-project-and-submit-your-modifications)
which will show you a very easy way to do that.

We really like it when folks have their own github branch as it
makes things VERY easy to merge and keep up with.

## Mailing List

Also mentioned previously, patches need to go to the development
mailing list, which is
[https://fedorahosted.org/mailman/listinfo/cobbler-devel](https://fedorahosted.org/mailman/listinfo/cobbler-devel)
, not the regular user one.

## The End

Thanks for the interest and happy patching!

