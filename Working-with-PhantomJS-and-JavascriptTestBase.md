`drucker` ships with [PhantomJS](http://phantomjs.org/). It's a headless WebKit scriptable with a JavaScript API. It has fast and native support for various web standards: DOM handling, CSS selector, JSON, Canvas, and SVG.

Starting with Drupal 8, we have `JavascriptTestBase` tests you can run with a working PhantomJS install.

## How to start the PhantomJS server?

Prerequisite: your docroot must have been configured to allow composer dev dependencies. This needs you to run `composer install --dev` from within the docroot or to run `drucker --dev` which will take care of this for you.

Follow this step-by-step:

* Open a new terminal window
* Navigate to `/var/www/html/drucker/docroot`
* Run the below command to start the server

```
$ phantomjs --ssl-protocol=any --ignore-ssl-errors=true ./vendor/jcalderonzumba/gastonjs/src/Client/main.js 8510 1024 768 2>&1 >> /dev/null &
```

If the command worked correctly, the only output you'd get is `[1] <process_id>` where `<process_id>` is your process id, e.g. `22207`.

## How to run JavascriptTestBase tests?

`drucker` creates the `sites/simpletest` directory and sets up `core/phpunit.xml` automatically so that you don't have to worry about it. This means you can directly try and run a `JavascriptTestBase` test from within the `/var/www/html/drucker/docroot` docroot and it should just work.

```
$ sudo -u www-data ./vendor/bin/phpunit -c core core/modules/toolbar/tests/src/FunctionalJavascript/ToolbarIntegrationTest.php
[sudo] password for drucker: 
PHPUnit 4.8.27 by Sebastian Bergmann and contributors.

.

Time: 25.33 seconds, Memory: 6.00Mb

OK (1 test, 11 assertions)

HTML output was generated
http://drucker.local/sites/simpletest/browser_output/Drupal_Tests_toolbar_FunctionalJavascript_ToolbarIntegrationTest-1-87476552.html
http://drucker.local/sites/simpletest/browser_output/Drupal_Tests_toolbar_FunctionalJavascript_ToolbarIntegrationTest-2-87476552.html
http://drucker.local/sites/simpletest/browser_output/Drupal_Tests_toolbar_FunctionalJavascript_ToolbarIntegrationTest-3-87476552.html
```

## CLI output is fine, but what about HTML output?

Did you notice the `HTML output was generated` section in the test run above? We've configured `core/phpunit.xml` such as each test run generates convenient HTML output for you to have HTML files to explore when writing tests.

## Troubleshooting test runs

### failed to open stream: Permission denied

If you come accross the `failed to open stream: Permission denied` error, this means you either need to empty your `sites/simpletest/browser_output` directory completely, or delete the file that is being returned in the error message (recommended). It's usually a `.counter` file.

Removing all files under `sites/simpletest/browser_output`

```
$ sudo rm -Rf /var/www/html/drucker/sites/simpletest/browser_output/*
```

Removing only the file causing the access denied error, e.g.

```
$ sudo rm /var/www/html/drucker/sites/simpletest/browser_output/Drupal_Tests_toolbar_FunctionalJavascript_ToolbarIntegrationTest.counter 
```