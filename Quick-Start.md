- [Selenium Tests](#selenium-tests)
- [JavaScript Unit Tests](#javascript-unit-tests)
    - [Using In-built Native Runner](#using-in-built-native-runner)
    - [Using Testem](#using-testem)
- [Common Steps](#common-steps)
    - [BrowserStack](#browserstack)
    - [SauceLabs](#saucelabs)
    - [CrossBrowserTesting](#crossbrowsertesting)

## Selenium Tests
First do the following:
- For BrowserStack, complete [BrowserStack common steps](#browserstack)
- For SauceLabs, complete [SauceLabs common steps](#saucelabs)
- For CrossBrowserTesting, complete [CrossBrowserTesting common steps](#crossbrowsertesting)

Replace `{platform}` in the following commands with one of: `browserstack`, `saucelabs`, `crossbrowsertesting`.
```bash
$ cp -r ./node_modules/cross-browser-tests-runner/samples/ samples/
$ ./node_modules/.bin/cbtr-server --native-runner --config ./samples/cbtr-{platform}-selenium.json
```
## JavaScript Unit Tests
For any of the following sections first do the following:
- For BrowserStack, complete [BrowserStack common steps](#browserstack)
- For SauceLabs, complete [SauceLabs common steps](#saucelabs)
- For CrossBrowserTesting, complete [CrossBrowserTesting common steps](#crossbrowsertesting)

### Using In-built Native Runner
Replace `{platform}` in the following commands with one of: `browserstack`, `saucelabs`, `crossbrowsertesting`.
```bash
$ cp -r ./node_modules/cross-browser-tests-runner/samples/ samples/
$ ./node_modules/.bin/cbtr-server --native-runner --config ./samples/cbtr-{platform}-js-testing.json
```
### Using Testem
> You need to have a `testem.json` with `src_files` or `test_page` setting.

Replace `{platform}` in the following commands with one of: `browserstack`, `saucelabs`, `crossbrowsertesting`.
```bash
$ ./node_modules/.bin/cbtr-quick-start -p {platform} -r testem
$ ./node_modules/.bin/cbtr-server &
$ testem ci
```
## Common Steps
### BrowserStack
```bash
$ export BROWSERSTACK_USERNAME=<your-browserstack-username>
$ export BROWSERSTACK_ACCESS_KEY=<your-browserstack-access-key>
```
### SauceLabs
```bash
$ export SAUCE_USERNAME=<your-saucelabs-username>
$ export SAUCE_ACCESS_KEY=<your-saucelabs-access-key>
```
### CrossBrowserTesting
```bash
$ export CROSSBROWSERTESTING_USERNAME=<your-crossbrowsertesting-username>
$ export CROSSBROWSERTESTING_ACCESS_KEY=<your-crossbrowsertesting-access-key>
```