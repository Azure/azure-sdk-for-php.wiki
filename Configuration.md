1. Install PHP - 5.3.10 (VC9 x86 Thread Safe) from http://windows.php.net/download/. The zip should be used.
2. Install ant from http://ant.apache.org/
3. Change PHP.INI to:

(TODO: add steps required in PHP.ini)

4. Install PEAR

(TODO: add steps to install PEAR)

5. Change Pear configurations
pear config-set auto_discover 1
pear config-set preferred_state alpha

6. Clear Pear cache just in case
pear clear-cache

7. Install HTTP_Request2
"pear install HTTP_Request2"

8. Install XML_Serializer 
"pear install XML_Serializer"

9. Install Autoload
"pear install theseer/Autoload"

10. Install PHPloc
"pear install pear.phpunit.de/phploc"

11. Install PHPcpd
"pear install pear.phpunit.de/phpcpd"

12. Install PHPdox
"pear install pear.netpirates.net/phpDox"