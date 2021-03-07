## Code

There is currently no styleguide for writing code but it would be great if we could reduce the number of issues as far
as reasonable and then start to add more features.

We're not overly picky, but please follow the Python PEP 8 standards we want to adhere to (see Makefile).

* Always use under_scores, not camelCase.
* Always four (4) spaces, not tabs.
* Avoid one line if statements.
* Validate your code by using ``make qa``.
* Keep things simple, keep in mind that this is a tool for sysadmins and not python developers.
* Use modules that are easily available (eg. EPEL) but preferrably in the base OS, otherwise they have to be packaged with the app, which usually runs afoul of distribution packaging guidelines.
* At least for now we have to support Python 2.7 for Cobbler and Python 2.6 for Koan.

You're also welcome to hang out in #cobbler and #cobbler-devel on irc.freenode.net, as there are folks around to answer questions, etc.

## Docs

We are using Sphinx and are publishing the docs to [Readthedocs](https://cobbler.readthedocs.io). The source can be
found in the `docs` folder.

We want to try to use the following rules:

- For first level headings should use `*` over and under the text.
- For second level headings should use `#` under the text.

## Issues

> Please use the Issue Templates!

- Please include a stacktrace if there is any.
- Please include the log located under `/var/log/cobbler/cobbler.log` (at least partly) for Bug Reports.
- Please include steps for reproducing the error, the more precise they are the higher are the chances we can help you.
- Please include the cobbler version you are using!

## Patch process

You'd like to contribute features or fixes to Cobbler? Great! We'd love to have them.

It is highly recommended that you have a https://github.com account if you would like to contribute code. Create an account, log in, and then go to https://github.com/cobbler/cobbler to "fork" the project.

Create a new branch named after the feature you are working on. Do the work on your local machine, please make sure your work passes Cobbler's coding standards by using `make qa`. Only then push to your personal Github branch (e.g. github.com/yourname/cobbler).

Then use the "submit pull request" feature of Github to request that the official repo pull in your changes. Be sure to include a full description of what your change does in the comments, including what you have tested (and other things that you may have not been able to test well and need help with).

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

## Contributing to the website

The website should contain promotional material and more complex guides. More information about how to contribute there you can find in the repo for the website: [Github](https://github.com/cobbler/cobbler.github.io)

The github-based git repository for the http://cobbler.github.io website itself is at https://github.com/cobbler/cobbler.github.io.

If you want to contribute changes to the website, you will need jekyll (http://jekyllrb.com).

## Mailing List

We have a development mailing list at https://groups.google.com/forum/#!forum/cobbler-users
Discuss development related questions, roadmap, and other things there, rather than on the general user list.

It is a very good idea to mention your pull request (copy/paste, etc) to the development mailing list for discussion.

The Gitter Chat (mentioned in the README.md) is far more active and relatively easy to reach.

## Debugging

If you need to debug a remote process, epdb provides some very nice capabilities beyond the standard python debugger, just insert a "import rpdb; rpdb.set_trace()" in your command line, and from the console:

````bash
nc localhost 4444
````

to connect to the debugger.
