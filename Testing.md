The SDK is unit tested with Codeception (http://codeception.com/).
API and OAuth2 requests are tested using api-mock server (https://www.npmjs.com/package/api-mock) running on Node.

### Install Codeception & api-mock

First cd into the root directory.

Then install Codeception via composer:

```bash
    php composer.phar install
```

And then install Node (http://nodejs.org/) and the npm package manager (https://www.npmjs.com/). Node 0.12 is required by api-mock so you might need to install nvm (http://nvm.sh) and set node version to 0.12 (```nvm install 0.12```) before running api-mock . After that you can install the api-mock server via npm:

```bash
    npm install -g api-mock
```

### Running tests

First cd into the root directory.

Then start the api-mock server with the API blueprint:

```bash
    api-mock tests/api-blueprint.md
```

Then in another window run the tests:

```bash
    vendor/bin/codecept run
```