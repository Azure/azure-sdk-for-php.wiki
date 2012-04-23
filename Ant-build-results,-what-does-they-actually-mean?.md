This section gives you quick overview about how you can observe the quality of development for the SDK.

## Ant build script
All Ant build tasks can be found in <code>build.xml</code> in the project directory. This template is very common in PHP community and you can find it [here](http://jenkins-php.org/). Note that some tasks does the actual analysis work and other tasks does collect the results and convert them into readable form. Task like <code>phpcb</code> just collects couple of stats and display them in good shape.

Final note, to see the build results you should first run complete build with unit tests following the instructions in the [devbox installation guide](https://github.com/WindowsAzure/azure-sdk-for-php/wiki/Devbox-installation-guide).

## Code coverage
The coverage for the unit tests can be found in this bath <code>build/coverage/index.html</code> you can browse the code along with its coverage percentage.

In <code>builde/coverage/index.dashboard.html</code> you can find more stats about the code coverage like:

* Top project risks: code with least coverage.
* Least test methods: shows lowest tested methods in the project.
* Class coverage distribution: shows stats about coverage percentage in your project.
* Class complexity.

## Check Style
The code convention rules for the SDK can be found in <code>build/phpcs.xml</code>. After running `phpcs-ci` task, results will appear in `build/logs/checkstyle.xml`. You must take care of errors and fix them because they affect the `PEAR` guidelines. Where warnings are just recommended style issues.

## API documentation
This task does generates HTML documentation for the SDK APIs.

## Software metric analysis and JDepend
Read more about that from [this link](http://pdepend.org/documentation/what-is-php-depend.html)
## Duplicate code analysis
## JDepend
## Violations
## Test Results
## Code browser 

## Continuous Integration (MSFT only)
The project uses Jenkins as it's CI server and you can setup Windows Azure SDK for PHP on our own Jenkins in [this link](http://jenkins-ci.org/). Further we are following popular template for PHP projects hosted on Jenkins which can be found in [this link](http://jenkins-php.org/).