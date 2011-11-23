## Graphical Installs

By default Cobbler is all about fully automated installation, and,
given that, also uses text mode by default. Why? Text mode means
any possibility of a video issue on ancient hardware is avoided,
and if you are installing headless and in a Fully Automated fashion
most of the time you don't care.

However, sometimes you do.

To make cobbler no longer assume text installs by default,
completely delete the "text" line from /etc/cobbler/settings under
"kernel\_options".

With this change, all installs will be graphical, unless you add
back the "text" parameter with "cobbler distro/profile/system" edit
using the --kopts option:

    cobbler distro edit --name=foo --kopts="text"

