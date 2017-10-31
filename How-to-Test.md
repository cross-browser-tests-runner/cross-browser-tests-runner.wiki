- [Initial Common Steps](#initial-common-steps)
    - [Environment Settings](#environment-settings)
        - [BrowserStack](#browserstack)
        - [SauceLabs](#saucelabs)
        - [CrossBrowserTesting](#crossbrowsertesting)
    - [Update Supported Browsers (Optional)](#update-supported-browsers-optional)
    - [Specify Your Browsers](#specify-your-browsers)
    - [Generate Test Settings](#generate-test-settings)
- [JavaScript Unit Testing](#javascript-unit-testing)
    - [Using Native Runner](#using-native-runner)
    - [Using Testem](#using-testem)
- [Selenium Testing](#selenium-testing)

## Initial Common Steps

### Environment Settings

#### BrowserStack

```bash
$ export BROWSERSTACK_USERNAME=<your-browserstack-username>
$ export BROWSERSTACK_ACCESS_KEY=<your-browserstack-access-key>
```

#### SauceLabs

```bash
$ export SAUCE_USERNAME=<your-saucelabs-username>
$ export SAUCE_ACCESS_KEY=<your-saucelabs-access-key>
```

#### CrossBrowserTesting

```bash
$ export CROSSBROWSERTESTING_USERNAME=<your-crossbrowsertesting-username>
$ export BROWSECROSSBROWSERTESTINGRSTACK_ACCESS_KEY=<your-crossbrowsertesting-access-key>
```

### Update Supported Browsers (Optional)

See [Platform Configuration](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Platform-Configuration) for the significance and details of this step.

Replace `{platform}` in the command below with any of: `browserstack`, `saucelabs`, `crossbrowsertesting`.

```bash
$ ./node_modules/.bin/cbtr-{platform}-update
```

### Specify Your Browsers

See [Browsers YAML File](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Browsers-YAML-File) for details on how to specify browsers for your tests.

Here is a list of few sample files you can use, if you want to understand the format later:
- BrowserStack sample: `./node_modules/cross-browser-tests-runner/samples/yml/browserstack.yml`
- SauceLabs sample: `./node_modules/cross-browser-tests-runner/samples/yml/saucelabs.yml`
- CrossBrowserTesting sample: `./node_modules/cross-browser-tests-runner/samples/yml/crossbrowsertesting.yml`

### Generate Test Settings

See [Settings File](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings-File) for details on the JSON format test settings cross-browser-tests-runner uses.

Generate it using the following command that uses the browsers YAML file as input:

```bash
$ ./node_modules/.bin/cbtr-init --input <path-to-browsers-yml-file> --output <path-to-settings-file>
```

See [cbtr-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90init) for usage and how to use defaults for the command line input options.

## JavaScript Unit Testing

First complete the [Initial Common Steps](#initial-common-steps), as applicable.

### Using Native Runner

To run your tests using [Native Runner](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-Runner), add the following parameters in your test settings file:

- [`framework`](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings-File#parameters) - the JavaScript unit test framework used in your tests
- [`test_file`](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings-File#parameters) - the local HTML file that your test would open (See [Test HTML](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-Runner#test-html))

Run the following:

```bash
$ ./node_modules/.bin/cbtr-server --native-runner --config <path-to-settings-file>
```

This would run all your tests and exit once completed.

See [Server](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Server) for details on `cbtr-server` command.

### Using Testem

Generate the Testem configuration file `testem.json` for your platform.

Replace {platform} in the command below with one of: `browserstack`, `saucelabs`, `crossbrowsertesting`.

```bash
$ ./node_modules/.bin/cbtr-testem-{platform}-init --input <path-to-settings-file> --output <path-to-testem-json>
```

> It would overwrite `launchers` and `launch_in_ci` settings in an existing testem settings file

See the following for details on platform-specific executable binaries for generating testem settings:

- `BrowserStack`: [cbtr-testem-browserstack-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90testem%E2%80%90browserstack%E2%80%90init)
- `SauceLabs`: [cbtr-testem-saucelabs-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90testem%E2%80%90saucelabs%E2%80%90init)
- `CrossBrowserTesting`: [cbtr-testem-crossbrowsertesting-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90testem%E2%80%90crossbrowsertesting%E2%80%90init)

Run the cross-browser-tests-runner server using the following command:

```bash
$ ./node_modules/.bin/cbtr-server &
```

Now run testem in CI mode as follows:

```bash
$ testem ci
```

## Selenium Testing

First complete the [Initial Common Steps](#initial-common-steps), as applicable.

Add the following parameters in the test settings file:

- [`test_file`](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings-File#parameters) - the local HTML file that your test would open
- [`test_script`](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings-File#parameters) - a file that contains your Selenium test script (See [Test Script](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-runner#test-script))

Run the cross-browser-tests-runner server using the following command:

```bash
$ ./node_modules/.bin/cbtr-server --native-runner --config <path-to-settings-file>
```

This would run all your tests and exit once completed.
