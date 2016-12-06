The goal is to install lighttpd with php support.

## on the build host 

Add two more layers to conf/bblayers.conf if not yet present:

add some packages to your image:

IMAGE_INSTALL_append += " lighttpd php"

build the image, install it on SD card and boot the target.

## bringing up lighttpd

    mv /etc/lighttpd.conf /etc/lighttpd.conf.orig

Edit /etc/lighttpd.conf:

    server.document-root = "/www/pages"
    server.port = 80
    
    mimetype.assign = (
      ".html" => "text/html",
      ".txt" => "text/plain",
      ".jpg" => "image/jpeg",
      ".png" => "image/png"
    )
    
    static-file.exclude-extensions = ( ".fcgi", ".php", ".rb", "~", ".inc" )
    index-file.names = ( "index.html" )

and create a HTML web page `/www/pages/index.html`

After testing, check the original conf for more settings and consult the home page: https://www.lighttpd.net/

## enabling PHP

besides the installed php package, you need to extend the lighttpd conf to load some modules:

    server.modules = (
        "mod_access",
        "mod_accesslog",
        "mod_fastcgi",
        "mod_auth"
    )
    index-file.names = ( "index.php", "index.html" )

Module
* mod_access: 
* mod_accesslog:
* mod_auth:
* mod_fastcgi: PHP support

restart the web server to make your changes effective:

    /etc/init.d/lighttpd restart

