Setting up the development environment
======================================

Install wamp from bitnami
-------------------------

[Download Bitnami][https://bitnami.com/stack/wamp/installer]

Setup hardlinks:
```
mklink /D htdocs C:\Bitnami\wamp\apache2\htdocs
cd C:\Bitnami\wamp\apache2\htdocs\
mklink /D phpinfo c:\Users\chrig\Documents\dev\phpinfo
mklink /D clanx_deploy c:\Users\chrig\Documents\dev\clanx.deploy\public
mklink /D clanx_dev c:\Users\chrig\Documents\dev\clanx.git\public
```
setup php.info
--------------
Following is recommented by [symfony requirement checker.][http://localhost/clanx_dev/check.php]
- [ ] uncomment `realpath_cache_size` and set it to "5M"
- [ ] uncomment `extension=php_intl.dll`



Setup XDebug
-----------

- [ ] On Atom editor, install package "php-debug"
- [ ] On Chrome browser, install "Xdebug helper" extension
- [ ] On Bitnami wamp stack:
    - [ ] visit [xdebug download page][https://xdebug.org/download.php]
    - [ ] download binaries for installed version (look on VC) and us the "thread safe" binaries ("TS")
    - [ ] copy binaries to {wamp}\php\ext
    - [ ] adjust php.ini:
        - [ ] find XDebug section
        - [ ] uncomment lines "zend..." and "xdebug.remote"
    - [ ] restart apache. show [phpinfo][http://localhost/phpinfo/]
    - [ ] find "xdebug" section
    - [ ] copy "IDE Key", paste it into settings of chrome extension.

Setup local env
-----------
Copy the file ".env.local" and rename it to ".env", then adjust the variables in it.