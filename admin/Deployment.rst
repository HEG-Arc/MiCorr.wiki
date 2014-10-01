Apache
------

To deploy MiCorr, you need a WSGI compliant server. We choose to use Apache with mod_wsgi.

First install Apache2 and mod_wsgi

``apt-get install libapache2-mod-wsgi``

Configure Apache (``/etc/apache2/sites-available``)

``#### MICORR ####
WSGIDaemonProcess micorr processes=2 threads=15 display-name=%{GROUP} python-path=/home/micorr/MiCorr/micorr:/home/micorr/.virtualenvs/micorr/lib/python2.7/site-packages
WSGIProcessGroup micorr
WSGIScriptAlias / /home/micorr/MiCorr/micorr/wsgi.py
<Directory /home/micorr/MiCorr/micorr>
    <Files wsgi.py>
        Order allow,deny
        allow from all
        #Require all granted
    </Files>
</Directory>
################``

Add environment variables to Apache (``/etc/apache2/envvars``)

``#### MICORR ####
export MICORR_DATABASE_URL=postgres://micorr:<PASSWORD>@localhost/micorr
export MICORR_SECRET_KEY=<KEY>
export DJANGO_SETTINGS_MODULE=config
export DJANGO_CONFIGURATION=Production
################``

Reload

``/etc/init.d/apache2 reload``

That's it ;-)