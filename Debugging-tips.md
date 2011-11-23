# Debugging Cobbler Web

Debugging Cobbler Web is a little tricky. Normally debugging
applications using mod\_python involves setting httpd to run as a
single process and enabling the PythonEnablePdb directive. Cobbler
Web is a little different. Even though Cobbler Web and cobblerd are
running on the same machine, communications between the two are
done with XMLRPC via HTTP. If you set httpd to run as a single
process, you'll deadlock when the XMLRPC call is made.

I solved this problem by setting up a phony environment for httpd
that I use for Cobbler Web. Meanwhile, the normal httpd service
takes care of the XMLRPC requests.

\1. Make the basic directory structure.

> `# mkdir -p /root/httpd/{conf,conf.d,logs,run}`

\2. Symlink the httpd modules directory.

> `# ln -s /etc/httpd/modules /root/httpd`

\3. Copy the httpd standard configuration files.

> `# cp /etc/httpd/conf/{httpd.conf,magic} /root/httpd/conf`

\4. Copy your mod\_python config file over.

> `# cp /etc/httpd/conf.d/python.conf /root/httpd/conf.d`

\5. Edit the /root/httpd/conf/httpd.conf file.

-   Change the ServerRoot directive to "/root/httpd"
-   Change the Listen directive to 8091 (or whatever port you
    want)

\6. In the /root/httpd/conf.d directory create a file named
 cobbler\_web.conf that looks like the following:

    <VirtualHost *:8091>
        DocumentRoot "/var/www/"
        SetEnvIf Request_URI ".*/op/events/user/.*" dontlog
        CustomLog logs/access_log combined env=!dontlog
    
        <Location "/cobbler_web">
            SetHandler python-program
            PythonHandler django.core.handlers.modpython
            SetEnv DJANGO_SETTINGS_MODULE settings
            # PythonOption django.root /cobbler_web
            PythonDebug On
            PythonPath "['/usr/share/cobbler/web/'] + sys.path"
            AuthBasicAuthoritative Off
            AuthType basic
            AuthName "Cobbler"
            Require valid-user
            PythonAuthenHandler cobbler_web.views
            PythonEnablePdb On
        </Location>
    </VirtualHost>

\7. Start your phony httpd.

> `# /usr/sbin/httpd -f /root/httpd/conf/httpd.conf -DONE_PROCESS`

\8. Put following lines in the view.py method you want to debug.

        import pdb
        pdb.set_trace()

Now when you make your request via Cobbler Web, a pdb session will
come up and you can start debugging from there.

If you prefer a more graphical client, you can use
[Winpdb](http://winpdb.org/). Set the PythonEnablePdb directive to
"Off" and replace the lines from the last step with these

        import rpdb2
        rpdb2.start_embedded_debugger('cobbler')

and you should be able to connect to the httpd process using the
password "cobbler". See the section on
[embedded](http://winpdb.org/docs/embedded-debugging/) debugging
for more information.

