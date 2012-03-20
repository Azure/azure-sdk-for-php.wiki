* Install PHP - 5.3.10 (VC9 x86 Thread Safe) from http://windows.php.net/download/. The zip should be used.
* Install ant from http://ant.apache.org/
* Change PHP.INI to:

    (TODO: add steps required in PHP.ini)

* Install PEAR

    (TODO: add steps to install PEAR)

* Change Pear configurations
    "pear config-set auto_discover 1"
    "pear config-set preferred_state alpha"

* Clear Pear cache just in case
    "pear clear-cache"

* Install HTTP_Request2
    "pear install HTTP_Request2"

* Install XML_Serializer 
    "pear install XML_Serializer"

* Install Autoload
    "pear install theseer/Autoload"

* Install PHPloc
    "pear install pear.phpunit.de/phploc"

* Install PHPcpd
    "pear install pear.phpunit.de/phpcpd"

* Install PHPdox
    "pear install pear.netpirates.net/phpDox"