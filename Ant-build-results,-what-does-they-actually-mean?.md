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
This task does generates HTML documentation for the SDK APIs. The resulted files can be found in `build\api'

## Software metric analysis
Applies basic software metrics on the source code and reports any violations. Read more about that from [this link](http://pdepend.org/documentation/what-is-php-depend.html). The analysis result is found in `build\pdepend`

## Duplicate code analysis
Analyzes the code to detect if there are duplicate code segments. Read more about that from [this link](http://phpmd.org). Duplicate code result is found in `build\logs\pmd-cpd.xml`.

## JDepend
Analysis the object oriented structure and generate reports for that which includes:

* Afferent Couplings
* Efferent Couplings
* Abstractness 
* Instability 
* Distance from the Main Sequence
* Package Dependency Cycles 

For more information about JDepend check [this link](http://clarkware.com/software/JDepend.html). The analysis result is found in this file `build\logs\jdepend.xml`

## Violations
The violations acts as summary for all violations that code has from check style, duplicate code and PHP-Depend violations.

## Test Results
Summarizes the unit test results and also groups the tests based on the packages. Checking for failed tests, successful tests and skipped tests is done from this report.

## Code browser 
A friendly tool to browse the code while including some of the analysis tool summary. This tool highlights lines with check style errors, duplicate code and even more. The classes are displayed based on the `@package` tag for each class. The generated files can be found in `build\code-browser`.

## Continuous Integration
The project uses Jenkins as it's CI server and you can setup Windows Azure SDK for PHP on our own Jenkins in [this link](http://jenkins-ci.org/). Further we are following popular template for PHP projects hosted on Jenkins which can be found in [this link](http://jenkins-php.org/). Using a machine on corp network, the CI server can be reached in [this link](http://andrerod-ci:8080/job/azure-sdk-for-php%20%28dev-main%29/).