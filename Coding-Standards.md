The extension follows a customised version the PSR-2 coding standards that come bundled with PHP Code Sniffer. A custom ruleset is bundles with the code. The following warnings are supressed:

* Warnings about missing namespaces

### Install Codesniffer

First `cd` into the root directory.

Then install Codesniffer via composer:

```bash
    curl -OL https://squizlabs.github.io/PHP_CodeSniffer/phpcs.phar
    php phpcs.phar install
```

### Running Codesniffer

You can run Code Sniffer using 

```
    phpcs --standard=ruleset.xml --extensions=php --ignore=lib --ignore=_data --ignore=_support --ignore=tests .`
```