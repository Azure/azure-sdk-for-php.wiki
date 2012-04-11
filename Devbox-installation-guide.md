[andrerod: we should split this into Windows and Linux tracks...]

### Accessing PHP SDK source code from GitHub
1. Install git client from [here](http://help.github.com/win-set-up-git/).
2. For MSFT employees, ask antonba to give you pull/push permissions to azure-sdk-for-php.
[andrerod: we should remove the msft employees part :) this wiki will be public at some point :)]

### Download PHP SDK source code from **dev branch** with your GitHub user
You can perform this task either from GIT Bash or from GIT GUI.

From GIT GUI, use the following URL :
    <code>https://YourGitHubLogin@github.com/WindowsAzure/azure-sdk-for-php.git</code>

From GIT Bash, type the following command. 
    <code>git clone -b dev  https://YourGitHubLogin@github.com/WindowsAzure/azure-sdk-for-php.git</code>

### Install PHP and libraries
Install PHP binary

Download the version 5.3 thread safe version PHP in MSI format for Windows from here. Please do not choose .zip file which doesn't contain PEAR [andrerod: we should actually use the zip as the MSI doesnt include all necessary extensions. The zip version is more complete and ive used it sucessfully in multiple machines]. During installation, **please choose a target path that doesn't contain spaces**, which prohibit some scripts to run correctly on Windows. After completing the PHP installation, the PHP SDK code should be workable on the machine.

This document assumes that PHP is installed in <code>C:\PHP</code>

### Configure the PHP
The complete instruction on configuring PHP on your machine is available here at :  http://www.php.net/manual/en/install.windows.manual.php

In practice, PHP configuration comprises the following steps:

* set cgi.force_redirect =0; search cgi.force_redirect in php.ini, uncomment cgi.force_redirect by removing ; at the begging of the line, and set the value to 0. 
* set cgi.fix_pathinfo, search cgi.fix_pathinfo in php.ini, uncomment cgi.fix_pathinfo by removing ; at the beginning of the line. 
* set fastcgi.impersonate = 0, search fastcgi.impersonate in php.ini, uncomment fastcgi.impersonate by removing ; at the beginning of the line, and set the value to 0. 
* disabling fastcgi.logging, search fastcgi.logging in php.ini, uncomment fastcgi.logging by removing ; at the beginning of the line, set the value to 0.
* set <code>date.timezone = "America/Los_Angeles"</code>
	
### Install, upgrade and configure PEAR
From PHP source directory, type

* <code>go-pear.bat</code>
* select system for the system|local 
* type enter for all the questions. 
* when go-pear.bat is completed, a new file C:\PHP\PEAR_ENV.reg will be created. Double click this file to register it. 
* upgrade PEAR to the latest version by executing this command: <code>pear upgrade PEAR</code>

### Install required libraries:
Note: if you faced any problem first thing to do is to execute these commands:

* <code>pear clear-cache</code>
* <code>pear config-set preferred_state beta</code>

If that didn't work then you should tackle your mind and figure out the reason!

Requires libraries are:

* [HTTP_Request2](http://pear.php.net/package/HTTP_Request2/): <code>pear install http_request2</code>
* [Mail_Mime](http://pear.php.net/package/Mail_Mime): <code>pear install mail_mime</code>
* [Mail_mimeDecode](http://pear.php.net/package/Mail_mimeDecode): <code>pear install Mail_mimeDecode</code>

## Run the build (and Unit Test)
Azure SDK PHP build include PHP documentation, unit testing and more. It is driven by ANT build system.

PHP unit test suite depends on properly installed xDebug, the correct configuration of TMG client and the right Azure account credential. For xDebug installation, please refer to [xDebug installation page](http://xdebug.org/wizard.php)

### Install Ant
The full installation manual for ant is available at [Ant installation page](http://ant.apache.org/manual/install.html)

The ant can be download from a mirror on [this page](http://ant.apache.org/bindownload.cgi)

Installation bottom line:

* Extract the Ant to a place on your disk, e.g. C:\ant
* Add the bin directory to your path. (add C:\ant\bin to your PATH)
* Set the ANT_HOME environment variable to the directory where you installed Ant. On some operating systems, Ant's startup scripts can guess ANT_HOME (Unix dialects and Windows NT/2000), but it is better to not rely on this behavior. 

### Install QA tools
PHP QA tools include the unit test, checkstyle,  code analysis and many other tools that is useful to ensure high quality PHP coding standard.

    pear config-set auto_discover 1
    pear install pear.phpqatools.org/phpqatools PHPDocumentor

Ensure that the following bat files reference the correct path to php.exe within them:
* pdependent.bat
* phpab.bat
* phpcb.bat
* phpcpd.bat
* phpdox.bat
* phploc.bat
* phpmd.bat 
* phpunit.bat

### Install AutoLoad
The source code of Autoload is available at the [this website](https://github.com/theseer/Autoload), however, the installation can be completed in PEAR alone. The following three command will help you install Autoload:

   <code>pear channel-discover pear.netpirates.net</code>

   <code>pear channel-discover components.ez.no</code>

   <code>pear install theseer/Autoload</code>

### Install phpDox

   <code>pear config-set preferred_state alpha</code>

   <code>pear config-set auto_discover 1</code>

   <code>pear install pear.netpirates.net/phpDox</code>

### Install xDebug 
The binary of xDebug can be found at http://xdebug.org/download.php, please find one according to your machine's configuration.

### Install TMG client
[andrerod: this section should also not be on the public wiki...]
Please go to this website and pick the right version of the client according to your machine's OS type and install it following the instructions.

### Configure Azure Credential 
The unit test requires access of Azure Account, we need to pass a pair of valid Azure account and Azure key to the unit test by setting <code>AZURE_ACCOUNT</code> and <code>AZURE_KEY</code> in the environment variable.

If you do not have your own <code>AZURE_ACCOUNT</code> and <code>AZURE_KEY</code>, please login your windows azure account to create them through <code>http://windows.azure.com</code>. If you do not have the corporate account to access this website, please contact Amit Sharma (amitshar) 

### Run the build (including unit test)
using cmd.exe, navigate to the PHP SDK project directory, type <code>ant</code>

## Install IDE

### Install Java Runtime
Download Java Runtime from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk-7u3-download-1501626.html) and install. For 32 bit operating system, install jdk-7u3-windows-i586.exe, for 64 bit operating system, install jdk-7u3-windows-x64.exe.  

Install Netbeans
Netbeans is the php editor. Download NetBeans full version from here and install following the instruction. This version of Netbeans has dependency of Java Runtime, as a result, please make sure JDK with version number > 1.6 installed properly. 


FAQ

1. What if I see the following error message during the installation of AutoLoad?

theseer/DirectoryScanner requires PHP extension "fileinfo"
theseer/Autoload requires package "theseer/DirectoryScanner" (version >= 1.1.0)
No valid packages found

This is because fileinfo module hasn't been enabled. Make sure that php_fileinfo.dll reside in ext directory. If php_fileinfo.dll doesn't exist in ext directory, please download the zip file, and manually copy php_fileinfo.dll to the ext directory. 

2. What if we encounter "cannot find the release" error during pear package installation?

Pear clear-cache
pear config-set auto_discover 1
