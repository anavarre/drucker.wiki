_drucker_ is pre-configured to easily execute PHPUnit tests. Under the hood, it's leveraging core's `phpunit.xml` file to automatically set the SimpleTest base URL, database connection settings and HTML output directory.

With the below instructions you'll be able to successfully execute PHPUnit tests with minimum configuration.

## Enable dev mode

First, you'll have to run `drucker app:dev <app>` to configure _drucker_ for development. Among many other things, it'll pull PHPUnit dependencies that are required to run tests on your Drupal application and install the `testing` (SimpleTest) module.

## Running tests

Because core's `phpunit.xml` was configured automatically and the dev mode was enabled, the command to execute PHPUnit tests is very straightforward.

### From within core's directory

This is probably the easiest way forward, as it'll immediately find core's `phpunit.xml` and you don't need to pass additional arguments.

```
$ sudo -u www-data ../../vendor/bin/phpunit modules/tour/tests/src/Functional/TourTest.php 
PHPUnit 6.5.8 by Sebastian Bergmann and contributors.

Testing Drupal\Tests\tour\Functional\TourTest
..                                                                  2 / 2 (100%)

Time: 1.08 minutes, Memory: 6.00MB

OK (2 tests, 48 assertions)

HTML output was generated
http://drucker.local/sites/simpletest/browser_output/Drupal_Tests_tour_Functional_TourTest-1-93921352.html
(snip)
```

### From within the docroot

A little more complicated, running tests from the docroot forces you to pass the `-c` parameter to specify where your `phpunit.xml` file is located. However, it makes invoking the `phpunit` executable more straighforward. 

```
$ sudo -u www-data ./vendor/bin/phpunit -c docroot/core docroot/core/modules/tour/tests/src/Functional/TourTest.php 
PHPUnit 6.5.8 by Sebastian Bergmann and contributors.

Testing Drupal\Tests\tour\Functional\TourTest
..                                                                  2 / 2 (100%)

Time: 1.07 minutes, Memory: 6.00MB

OK (2 tests, 48 assertions)

HTML output was generated
http://drucker.local/sites/simpletest/browser_output/Drupal_Tests_tour_Functional_TourTest-15-12220865.html
(snip)
```