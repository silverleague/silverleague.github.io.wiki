This page contains a set of pre-defined templates for use when setting up a new SilverLeague repository.

>**Note:** Templates in this page may be updated at any time!

## LICENSE.md

```markdown
# MIT License

Copyright (c) [year] SilverLeague

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## CONTRIBUTING.md

```markdown
# Contributing

We'd love you to contribute! We do have a couple of processes to follow though depending on the "phase" of the module you're using:

**Draft phase:** Please submit pull requests to the appropriate module "specification" file and indicate your suggested changes. Feel free to review other requests too. Requests will be merged by a SilverLeague community member once approved.

**Development and active support phase:** Ideas, proposals and contributions are readily accepted in the form of issues or pull requests on the appropriate SilverLeague repository.
```

## `.travis.yml`

```yaml
# See https://github.com/silverstripe/silverstripe-travis-support for setup details

language: php

php:
  - 5.6
  - 7.0
  - 7.1

env:
  - DB=MYSQL CORE_RELEASE=4
  - DB=PGSQL CORE_RELEASE=4

before_script:
  - composer self-update || true
  - git clone git://github.com/silverstripe/silverstripe-travis-support.git ~/travis-support
  - php ~/travis-support/travis_setup.php --source `pwd` --target ~/builds/ss
  - cd ~/builds/ss
  - composer install
  # Install PHPUnit manually, since it cannot be a composer requirement at this point due to
  # the framework supporting PHP 5.5
  - cd ~/builds && composer require phpunit/phpunit ^5.7 && cd ss

script:
  - php ../vendor/bin/phpunit [modulename]/tests
```

## `.scrutinizer.yml`

```yaml
filter:
  paths: [src/*, tests/*]

checks:
  php: true

build:
  environment:
    php: '7.1.0'
  dependencies:
    override:
      - composer install -n
      - composer require silverstripe/framework ^4.0@dev
      - composer require phpunit/phpunit ^5.7
  tests:
    override:
      -
        command: 'php vendor/bin/phpunit --coverage-clover=coverage.xml'
        coverage:
          file: 'coverage.xml'
          format: 'clover'
```

## `README.md`

```markdown
# silverleague/silverstripe-[modulename]

*Add build, quality, coverage and versioning badges here.*

A description of the module.

## Requirements

* PHP 5.6+
* SilverStripe ^4.0
* Composer

## Installation

Install with composer.

## Configuration

How to configure the module.

## Support

If you encounter a problem with our module then please let us know by raising an issue on our [issue tracker](https://github.com/silverleague/silverstripe-[modulename]/issues).

Ensure you tell us which version of this module you are using, as well as which versions of PHP and SilverStripe framework you are using. If you aren't sure, you can find out by running the following commands from your command line: `php -v`, `composer show silverleague/[modulename]` and `composer show silverstripe/framework`.

## Contributing

Please see [the contributing guide](CONTRIBUTING.md) for more information.
```

## `phpunit.xml`

```xml
<phpunit
    bootstrap="tests/bootstrap.php" <!-- if required -->
    colors="true"
    convertErrorsToExceptions="true"
    convertNoticesToExceptions="true"
    convertWarningsToExceptions="true">
    <testsuites>
        <testsuite name="silverleague-[modulename]">
            <directory>./tests</directory>
        </testsuite>
    </testsuites>
    <filter>
        <whitelist addUncoveredFilesFromWhitelist="true">
            <directory suffix=".php">./src</directory>
            <exclude />
        </whitelist>
    </filter>
</phpunit>
```