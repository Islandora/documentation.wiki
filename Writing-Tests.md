At Discovery Garden, we're implementing [Continuous Integration](http://en.wikipedia.org/wiki/Continuous_integration) using [Jenkins](http://jenkins-ci.org), an open source CI solution.  This means that every time code is committed to certain GitHub repositories, automated tasks will be executed against the codebase.  Included in these tasks will be a battery of tests executed in multiple environments.  Once code passes the entirety of the test suite in all environments, it can be deployed into production.  If any test fails, the developer will be notified so that the issue can be addressed immediately.  Adopting this practice will lower the risk of development and maintenance, while increasing overall confidence in the product.

All tests will be written using Drupal's [Simpletest](http://drupal.org/project/simpletest) module, which has been integrated into the [Drupal Core](http://drupal.org/project/drupal) as of version 7.  The Simpletest module provides some conveniences for writing tests, most notably [assertions](http://drupal.org/node/265828), and can be used to develop unit tests for verifying basic functionality outside of a fully bootstrapped Drupal context.  The Simpletest module also has the ability run what it calls "web" tests, providing a fully bootstrapped Drupal context for each test function.

## Simpletest Installation

### Drupal 6
1. Download and install any external dependencies (most likely `php_curl`).
1. Download and install the [Simpletest module](http://drupal.org/project/simpletest).
1. Install the Drupal patch that is supplied with the Simpletest module
1. (Optional, but likely a good idea) Update each of your Islandora module/libraries
1. Run update.php

### Drupal 7
Simpletest is part of Drupal Core in Drupal 7, so you shouldn't have to do anything!

## Anatomy of a test file

### File names and locations

All test files end in the extension `.test`, and should reside alongside the code whose functionality is being tested.  For example, if you have a module with a basic file structure such as

* `my_module`
    * `my_module.info`
    * `my_module.install`
    * `my_module.module`

In Drupal 6, all you have to do is create a `my_module.test` file and place it in the `my_module` directory.  If you're in Drupal 7, there's the additional step of pushing the file name onto the files array in your `.info` file.  Simply add a line like this to your `.info` file:

`files[] = my_module.test`

You are not limited to a single test file per module, and can have any number of test files so long as they all end in the `.test` extension.  Let's say we've added an extra include file to`my_module`, and our directory structure looks like this:

* `my_module`
    * `my_module.info`
    * `my_module.install`
    * `my_module.module`
    * `my_module.inc`    

If we wanted to write web tests for the module (to test its hooks, for example) and unit tests for the functions in the include file, we can create `my_module.test` and `my_module.inc.test`, respectively, in the `my_module` folder.  If we're using Drupal 7, we'll also have to add the following two lines to `my_module.info`.

```php
files[] = my_module.test
files[] = my_module.inc.test
```

### File Contents

All test files will contain a class definition for a class that ultimately extends either DrupalUnitTestCase or DrupalWebTestCase, but in either situation, the required boiler-plate code is essentially the same.

In order for tests to be used by Simpletest, four things must be done:

1. Extend either DrupalUnitTestCase or DrupalWebTestCase (or a class that extends either, like IslandoraWebTestCase - more on that later).
1. Implement a static `getInfo()` function, which provides basic descriptive info for Simpletest's interface.
1. Implement a `setUp()` method, which performs any neccessary initializations before running each test.
1. Implement one or more test methods.  All methods starting with 'test' in lower-case will be automatically invoked by Simpletest when the tests are run.  All test methods should perform at least one assertion.

#### getInfo() 

The static `getInfo()` function is used by Simpletest's interface when choosing which tests to run.  It returns an associative array of the form:

```php
array( 
    'name' => 'Name of test case',
    'description' => 'Describes what gets tested',
    'group' => 'Group the test case belongs to',
)
```

#### setUp()

The setup function executes initializations needed for _each_ test function.  That is, before any test function is executed, the `setUp()` method is invoked.  For unit tests, `setUp()` can be used to instantiate dummy objects for use in the tests.  For example:

```php
<?php

class MyUnitTestCase extends DrupalUnitTestCase {

    protected $myTestObject;

    public function setUp() {
        $this->myTestObject = new TestObject();
    }
}
```

Now that the `setUp()` method has been defined, the `myTestObject` variable can be used within any of the test methods.  

If you're writing a DrupalWebTestCase, the `setUp()` method becomes much more important.  It is responsible for initializing the Drupal context created for each and every test, which includes enabling all modules the tested module is dependant on.  It is also required to create a test user and log that user into the Drupal context.  Manually doing this for every web test you write is tedious and time consuming, but fortunately most of the heavy lifting has already been done for you if you choose to extend IslandoraTestCase, which extends DrupalWebTestCase.  Please see the section on IslandoraTestCase for usage.

#### Test methods
The name of every test method must begin with a lowercase 'test'.  In order to follow proper Drupal style guides, the method name must be in drinking camel case (e.g. `testSomeFunctionality()`).  All test methods will perform one or more assertions.  If any assertion fails, the test fails.  By extending DrupalUnitTestCase or DrupalWebTestCase, you automatically have access to a great many [assertions](http://drupal.org/node/265828).  Here's an example of a trivial test function

```php
public function testSomething() {
    $this->assertTrue(TRUE, "This test will always pass");
}
```

#### A complete example
Putting it all together, here's an example of a unit test file:

```php
<?php

class MyUnitTestCase extends DrupalUnitTestCase {

    protected $myTestObject;

    public static function getInfo() {
        return array( 
            'name' => 'Name of test case',
            'description' => 'Describes what gets tested',
            'group' => 'Group the test case belongs to',
        );
    }

    public function setUp() {
        $this->myTestObject = new TestObject();
    }

    public function testMyObject() {
        $this->assertTrue($this->myTestObject->someMethod(), "This test will pass if someMethod() returns TRUE");
    }
}
```

## Unit Tests

Unit tests do not require a running instance of Drupal.  Because of this, they are much faster than their web test counterparts and are preferred over web tests whenever possible.  In order to provide


## Writing Web Tests

While developing new features or revisiting old code, it is the task of the developer to provide tests demonstrating that the basic functionality of the code is working as expected.  This can be a daunting task, especially when facing a large and established code base.  Although the exercise of creating tests ultimately results in a judgement call of some sort, here are a few basic guidelines to help get you started.

## Test the interface, not the implementation.

This approach to testing is known as [Black Box Testing](http://en.wikipedia.org/wiki/Black-box_testing).  If you are testing a particular class or collection of functions, you should ensure the output received from all public functions is as expected given the input you have provided.

## Sometimes you want to fail.

At times, code should be expected to fail gracefully when confronted with incomplete or missing parameters.  In situations like this, we often want to let it fail and negate that output in the assert statement. 

 