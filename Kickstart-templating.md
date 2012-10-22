Kickstarts automate the installation of Red Hat (and similar) systems using "answer files".
This document also pertains to other distributions that such files.

Answer files state the characteristics (such as disk partitions, packages, etc.)
of the systems to be installed.
If the systems at your site have different configurations
it is all too easy to end up with many different answer files or for the answer
files to become complex. Cobbler's kickstart templating
system assists in controlling these problems.

When cobbler profiles (created with `cobbler profile add`) are
created with the parameter `--kickstart` and the kickstart answer file lives on
the filesystem, the file is treated as a kickstart template, rather than as a
raw kickstart. Being a template, it allows variables
to be substituted on a per-profile or per-system basis. This allows
you to maintain and use the same source information, but
have it work in different ways for different profiles and systems.

It also means that Cobbler, when you use `cobbler import`, can
assign kickstarts that work for fully automated installs out of the
box, but they are also easy to customize and change by manipulating
settings on cobbler objects or editing the global cobbler settings
file.

A general kickstart answer file contains references to variables;
particular cobbler objects such as distributions, profiles,
and systems instantiate values for them via the `--ksmeta` parameter.
So the same source template results in different output for different systems
based on those `--ksmeta` values.

## Background

You may just treat templates like kickstarts, not explore this
feature fully, or pretend this feature doesn't exist, but if more
customization is needed, the support is there.
While this article includes some complicated detail,
it is optional, so take from it what just you need.
It is not required that you understand all of it.

Basic variable solution is automagic and doesn't
require any advanced knowledge of how the templating works.

### Cheetah

Cobbler uses [Cheetah](http://cheetahtemplate.org/learn.html) for
its kickstart templating engine. Read more at the Cheetah page and
you will learn a lot of advanced features you can employ in your
kickstart templates.

Most of the things you can do in the
powerful Python programming language you can do in your Cheetah
templates, so it is very flexible. However some things do not look
quite like Python, so you have to pay a little attention to the
syntax.

## Hierarchy

Following the usual Cobbler pattern, kickstart template variables
take the following precedence:

-   Distro parameters come first
-   Profile parameters override Distro Parameters
-   System parameters override Profile Parameters

If a distro has an attribute "bar" and the profile that is the
child of the distro does not, the profile will still have the value
of "bar" accessible in the kickstart template. However, if the
system then supplies its own value for "bar", the system value,
not the distro value, will be used in rendering the kickstart for
the system. This is what we mean by "inheritance". It is a simple
system of overriding things from the most specific (systems) to the
least specific (profiles, then distros) to allow for
customizations.

## Variable substitution

Suppose you have many systems which all need a "/var" filesystem,
but you wish its size to be different across different systems.
Assume you have already established a profile and its kickstart file thus:

     cobbler profile add --name=foo --distro=RHEL-5-i386 --kickstart=/opt/cobbler/templates/example.ks

Initially that `example.ks` file will contain a line something like:

    logvol /var --fstype ext3 --name=var --vgname=SysVG --size=5000

This would mean all systems have the same-sized "/var".

Now adjust `example.ks`, replacing the size value with a variable, say `$varMB`:

    logvol /var --fstype ext3 --name=var --vgname=SysVG --size=$varMB

The following commands will result in a default value of 5000 for most systems,
but system "bigger" will receive the value 8000:

    cobbler profile edit --name=foo --ksmeta="varMB=5000"
    cobbler system add --name=bigger --profile=foo --ksmeta="varMB=8000"

To generalise to more than one variable the `--ksmeta` becomes something like:

    ... --ksmeta="varMB=8000 anothervar=anothervalue"

### Built-in variables

Cobbler includes many built-in kickstart variables.
These can be viewed with the command:

    cobbler system dumpvars --name=system

They include
`$mac_address`, `$ip_address`, `$distro`, `$profile`, `$hostname`, etc.
which you may recognize from cobbler command-line options.

For example, if a cobbler server `cobbler.example.org` is set up to support a client `spartacus`:

    cobbler system add --name=spartacus --profile=f10webserver-i386 --ip=192.168.50.5 --mac=AA:BB:CC:DD:EE:FF --hostname=spartacus.example.org

and if the kickstart template contains the line:

    echo "I was installed from Cobbler server $server and my system name is $system_name" > /etc/motd

this would be rendered on the client as:

    "I was installed from Cobbler server cobbler.example.org and my system name is spartacus"

### Escaping

If your kickstart file contains any shell macros like
`$(list-harddrives)` they should be escaped with a backslash like this:

    \$(list-harddrives)

This prevents Cheetah from attempting any substitution and from subsequent errors.

In general, using such escape syntax is generally a good idea, even where not strictly necessary.

## Comments

There is a particular 'gotcha' with intended comments.
Although the construction `#foo` (no spaces) might appear to be a comment in a template,
it actually marks the beginning of an active Cheetah "directive".
In particular, `#end foo` is the corresponding end of that directive.
So if you intend the following to be comments round an active line:

    #start some section (this is a comment)
    echo "doing stuff"
    #end some section (this is a comment)

you should include spaces after the "#", thus:

    # start some section (this is a comment)
    echo "doing stuff"
    # end some section (this is a comment)

### Further detail

Cheetah distinguishes comments with single and double hash marks.
Any line starting with `##` is withheld from the rendered kickstart file;
it would typically be used for commentary within
the template about its operation.
By contrast, a line starting `#` is passed through;
it would typically be commentary about the final rendered file.

## Further Cheetah functionality

Cobbler uses [Cheetah](http://cheetahtemplate.org) for kickstart
templating.  Here we highlight just a few of its features.

### Checking for undefined variables

If a kickstart template uses a variable `$foo`, but that variable is undefined,
it remains as its literal value.  This is probably not what you intend.
More likely, you would wish to set a default value (say, in a profile)
and then let it be over-ridden (say, in a system).
Cheetah's `$getVar` accomplishes this:

    $getVar('foo', 'default-value')

For example, Redhat systems can set up an RHN key with the `key ...` line in the kickstart:

    key xxxxxx    # if the key is known
    key --skip    # if key is unknown

So if we know the keys for some, but not all, systems, the kickstart template can state:

    # RHEL Install Key for $system_name
    key $getVar('rhel_key', '--skip')

then we specify the key, where known, when we define each system:

    # cobbler system edit --name=key-known-a   --ksmeta="rhel_key=value-a"
    # cobbler system edit --name=key-unknown-p

This will be rendered as:

    [ for system key-known-a ...]
    # RHEL Install Key for key-known-a
    key value-a

    [ for system key-unknown-p ...]
    # RHEL Install Key for key-unknown-p
    key --skip

### Built-in functions and extensibility

You can optionally expose custom-written functions to all Cheetah
templates. To see a list of these functions you have configured for
your site (Cobbler doesn't currently ship with any) and/or add new
functions, see [Extending Cheetah](Extending Cheetah).

### Raw Escaping

Because Cheetah attempts to interpret the dollar sign `$` as "include this variable",
it is usually a good idea to escape it as `\$`. But this can sometimes impair legibility.
If so, a block of lines may be declared `raw`, which means it will
not be evaluated by Cheetah.

    #raw
    This $dollar sign will stay in the output regardless of what the --ksmeta metadata variables are
    #end raw

It is possible to cheat by assigning bash variables from the values
of Cheetah variables, and use them inside raw blocks. This is
useful if you want your shell scripts to be able to access
templating variables but don't really want to make sure escaping is
all super-correct.

    %pre
    foo = $foo
    #raw
    This $foo will be evaluated and will not appear with a dollar sign
    and if you included funky shell scripts here you wouldn't have to worry
    about escaping anything.  The $foo comes from bash and not Cheetah
    #end raw

### Raw escaping and Snippets

Be aware: raw escaping also applies to SNIPPET directives. For
example:

    #raw
    $SNIPPET('my_snippet')
    #end raw

results in:

    $SNIPPET('my_snippet')

Because `$SNIPPET` is inside `#raw` and `#end raw`, Cheetah does not expand it.
This also applies to the legacy `SNIPPET::` syntax.

### Conditionals

Cheetah supports looping and if statements.

For instance, to include a specific line only if a variable is defined:

    #if $foo
      this line will show $foo but only if it is defined, else there will be nothing here
    #end if

More details are at the [Cheetah](http://cheetahtemplate.org) web page.

## Snippets

If you find yourself reusing a lot of pieces of code between
several different kickstart templates, cobbler snippets are for
you.

Read more at [Kickstart Snippets](Kickstart-snippets)

That page also includes some user contributed snippet examples --
some of which make some heavy use of the Cheetah template engine.
Snippets don't have to be complex, but you may find those examples
educational.

## Networking

Cobbler actually handles templating around network setup for you,
via some rather clever snippets used in files such as
/var/lib/cobbler/kickstarts/sample.ks

However, if you need to access networking information from systems
in Cobbler templating, you do it as follows:

    $system.interfaces['eth1']['mac_address']

This should also be apparent in the output from "cobbler system
dumpvars --name=foo"

Again, usually you should not have to access these directly, see
[Advanced Networking](Advanced Networking) for details
about Cobbler templates all the network info out for you.

## "Stanza" Support

Stanzas are the precursor to Cobbler snippets. Certain built-in
complex pieces of code are auto-generated by Cobbler, from within
the Cobbler source code, that vary based upon the configuration of
the cobbler object being rendered. These sections are not user
extensible, unlike the newer snippet support. These are being
explained here to give folks an idea of why they should leave these
weird dollar sign variables in their kickstarts, but in general,
more cobbler stanzas will not be added. The new snippets are the
user-extensible way to go.

Certain blocks of kickstart code are substituted for the following
variables:

-   $yum\_repo\_stanza -- this is replaced with the code neccessary
    to set up any repos that are associated with the given cobbler
    profile, for use during install time. This should be present
    towards the top of a kickstart, but only for kickstarts that are
    RHEL5 and later or FC6 and later. Before those versions,
    kickstart/Anaconda did not support the "repo" directive.
-   $yum\_config\_stanza -- this is replaced with the code
    neccessary to configure the installed system to use the yum repos
    set up during install time for regular operation. In other words,
    it sets up /etc/yum.repos.d on the provisioned system. This works
    for all machines that can have yum installed. If the value in
    /var/lib/cobbler/settings for "yum\_post\_install\_mirror" is set,
    in addition, the provisioned system will be pointed to the boot
    server as an install source for "core" packages as well as any
    additional repos.
-   $kickstart\_done -- this is replaced with a specially formatted
    wget, that places an entry in the cobbler and/or Apache (depending
    on how implemented at the time) log file, allowing "cobbler status"
    to better tell when kickstarts are fully complete. The
    implementation of what "kickstart\_done" means may vary depending
    on the cobbler version, but it should always be placed in a
    kickstart template as the last line in %post. Beware in version 2.2.0, $kickstart_done does not exist anymore. Use $SNIPPLET('kickstart_done') instead between a cheetah stanza.
-   (there may be other
    [Kickstart Snippets](Kickstart Snippets) and macros
    used not listed above)

Over time these will become first class Cobbler snippets.

## Validation

Cobbler contains a command "cobbler validateks" that will run
ksvalidator (part of the pykickstart package) against all rendered
kickstarts to see if Anaconda will likely like them. It should be
noted that ksvalidator is not perfect, and in some cases, it will
report false positives and/or negatives. However, it is still
useful to make sure that your rendered output from the kickstart
templates is still good.

Testing an install in a VM is often a better idea.

## Looking at results

As was said earlier, what is provided for --kickstart is a
template, not a kickstart. Templates are used to generate
kickstarts. The actual contents of the files are served up
dynamically from Python and Apache. If you would like to see the
output of cobbler first hand (for your own review), you can run the
following commands:

For profiles:

    cobbler profile getks --name=profile-name

For systems:

    cobbler system getks --name=system-name

(see [ModPythonDetails](/cobbler/wiki/ModPythonDetails) for the
URLs the installer actually uses to get to this content)

## Calling Python Code

Cheetah lets you use python modules from inside the templates.

Example:

    #import time
    $time.strftime('%m/%d/%Y')

However what modules you can import are very limited for security
reasons. If you see a module cobbler won't let you import, add it
to the whitelist in /etc/cobbler/settings.

## Further info

_This had been a separate section in "Advanced topics" in the original, oversized man page. It has been moved here, but needs to be merged properly with the text above._

If and only if --kickstart options reference filesystem URLs, --ksmeta allows for templating of the kickstart files to achieve advanced functions.  If the --ksmeta option for a profile read --ksmeta="foo=7 bar=llama", anywhere in the kickstart file where the string "$bar" appeared would be replaced with the string "llama".  

To apply these changes, "cobbler sync" must be run to generate custom kickstarts for each profile/system.

For NFS and HTTP kickstart URLs, the "--ksmeta" options will have no effect. This is a good reason to let
cobbler manage your kickstart files, though the URL functionality is provided for integration with legacy infrastructure, possibly including web apps that already generate kickstarts.

## Other Resources

-   [Kickstart-list](http://www.redhat.com/mailman/listinfo/kickstart-list)
    is a great mailing list for info
-   [Cheetah web page](http://cheetahtemplate.org)
-   [Article on some Cheetah features (devshed.com)](http://www.devshed.com/c/a/Python/Templating-with-Cheetah/3/)
-   [RHEL 5 Install Guide (section on kickstart options)](http://www.redhat.com/docs/manuals/enterprise/RHEL-5-manual/Installation_Guide-en-US/s1-kickstart2-options.html)
