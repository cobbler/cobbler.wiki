## Configuration Management Feature

Cobbler is not just an installation server, it also can be a
lightweight configuration management server.

If you're already a cfengine or puppet shop, keep in mind this is
much simpler ... this is talking about a lighter version of
configuration management, mainly focused around templating out
configuration files and pushing them out to systems that want them.
For many people, this is enough.

This all works using the same
[Cheetah-powered](http://cheetahtemplate.org) templating engine
used in [KickstartTemplating](/cobbler/wiki/KickstartTemplating),
so once you learn about the power of treating your distribution
answer files as templates, you can use the same templating to drive
your configuration files.

## Syntax

    cobbler profile edit --name=webserver --template-files=/srv/cobbler/x.template=/etc/foo.conf

## Syntax Explained

What the above does is say that for each system installed with the
above profile, create an /etc/foo.conf on that system which is the
result of rendering the template given by /srv/cobbler/x.template.
Multiple files may be specified, each template=destination pair
should be placed in a space separated list enclosed in quotes like
so --template-files="srv/cobbler/x.template=/etc/xfile.conf
srv/cobbler/y.template=/etc/yfile.conf".

It is important to understand that the files will be parsed by the
Cheetah parser. This means that they must conform to the guidelines
described on the
[KickstartTemplating](/cobbler/wiki/KickstartTemplating) page. This
is particularly important when using this feature to distribute
files that do not contain Cheetah variables i.e. a manually
generated file which is centrally managed and distributed to
clients using Cobbler's built-in configuration management feature.
Look out for Cheetah 'ParseError' errors in the Cobbler logs.

The template follows general Cheetah syntax and can also leverage
cobbler snippets and other advanced features.

To see all the variables available, use the following debug
statement:

    cobbler profile dumpvars --name=webserver

From that you will see that variables like the "$profile\_name" are
available in your template. Also note that any variables you define
at anywhere in the cobbler object hierarchy (distros, profiles, and
systems) are available to your config file templates.

## Keeping Things Updated

Koan can pull down files to keep a system updated with the latest
templates and variables:

    koan --server=cobbler.example.org --profile=foo --update-files

You could also use --server=bar to retrieve a more specific set of
templating. Koan can also autodetect the server if the MAC address
is registered, extension to also look up machines by IP is a
logical thing to do later.

## Auxilliary Uses

It's possible to use the above Cobbler/Cheetah templating system to
serve up templates via the magic URLs (see section below,
"Leveraging Mod Python" for details on those URLs).

All you have to do is make sure that the destination path given to
any --template-files element is not an absolute path (i.e. does not
start with "/"), and Cobbler and koan won't download those files.

For example:

    cobbler profile edit --name=foo --template-files="/srv/templates/a.src=/etc/foo/a.conf /srv/templates/b.src=1"

In the above example, cobbler and koan would automatically download
and replace a.conf when invoked, but the b.src file would not
download to anything since the "1" is a path that doesn't start
with a slash. This allows using the Cobbler/Cheetah templating
system to build things that other systems can fetch and use, for
instance, BIOS config files for usage from a live environment.

Uses for this may be highly specific, however this feature is out
there, and also is a good pointer as to why you want to always use
relative paths if you are using this to keep config files in sync.
The ones that don't start with "/" simply aren't downloaded, so you
can mix the two ways of doing things together without any
unexpected results.

## Leveraging Mod Python

All template files are generated dynamically on the fly. All you
have to do is edit the template or change a --ks-meta variable or
some other variable in cobbler and the templates will be rendered
dynamically the next time they are requested. How this works is
covered in more depth under the developer documentation -- see
[ModPythonDetails](/cobbler/wiki/ModPythonDetails).

## Running Scripts

We're considering a way to make this also capable of serving
scripts via --update-files (probably saving them to /var/spool/koan
and running them), this feature is not yet available but may be in
a future release of Cobbler and Koan.