- [Selenium Tests](#selenium-tests)
- [JavaScript Unit Tests](#javascript-unit-tests)
    - [Using In-built Native Runner](#using-in-built-native-runner)
    - [Using Testem](#using-testem)
- [Common Steps](#common-steps)
    - [BrowserStack](#browserstack)
    - [SauceLabs](#saucelabs)

## Selenium Tests
First do the following:
- For BrowserStack, complete [BrowserStack common steps](#browserstack-1)
- For SauceLabs, complete [SauceLabs common steps](#saucelabs-1)

Replace `{platform}` in the following commands with one of: `browserstack`, `saucelabs`.
```bash
$ cp -r ./node_modules/cross-browser-tests-runner/samples/ samples/
$ ./node_modules/.bin/cbtr-server --native-runner --config ./samples/cbtr-{platform}-selenium.json
```
## JavaScript Unit Tests
For any of the following sections first do the following:
- For BrowserStack, complete [BrowserStack common steps](#browserstack-1)
- For SauceLabs, complete [SauceLabs common steps](#saucelabs-1)
### Using In-built Native Runner
Replace `{platform}` in the following commands with one of: `browserstack`, `saucelabs`.
```bash
$ cp -r ./node_modules/cross-browser-tests-runner/samples/ samples/
$ ./node_modules/.bin/cbtr-server --native-runner --config ./samples/cbtr-{platform}-js-testing.json
```
### Using Testem
> You need to have a `testem.json` with `src_files` or `test_page` setting.

Replace `{platform}` in the following commands with one of: `browserstack`, `saucelabs`.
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