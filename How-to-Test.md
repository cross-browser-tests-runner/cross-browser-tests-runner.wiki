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
### Update Supported Browsers (Optional)
Cross-browser testing platforms keep updating the browsers/platforms they support. Cross-browser-tests-runner has tools that fetch and store browsers/platforms supported into local configuration files. These configuration files are used to prevent using unsupported browsers/platforms in your tests to avoid test errors.

Replace `{platform}` with any of the following: `browserstack`, `saucelabs`.
```bash
$ ./node_modules/.bin/cbtr-{platform}-update
```
The configuration files in `./node_modules/cross-browser-tests-runner/conf` get updated (if there is a change reported by the platforms) once you run the above.
### Specify Your Browsers
The browsers/platforms to use for your tests are specified in a compact and smart format in a YAML file. See [Browsers YAML File](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Browsers-YAML-File) for details of the format.

Here is a list of few sample files you can use, if you want to understand the format later:
- BrowserStack sample: `./node_modules/cross-browser-tests-runner/samples/.cbtr-browsers-browserstack.yml`
- SauceLabs sample: `./node_modules/cross-browser-tests-runner/samples/.cbtr-browsers-saucelabs.yml`

You can create this file anywhere in your project, and you can have multiple such files if you have various tests, with each using different sets of browsers.

If there is only one such file, then naming it `.cbtr-browsers.yml` and storing in the root directory of your project would reduce the length of some commands in next steps.
### Generate Test Settings File
Cross-browser-tests-runner uses a easy-to-work-with JSON format settings file for your tests. This file can be easily generated using your browsers YAML file as follows:
```bash
$ ./node_modules/.bin/cbtr-init [--input .cbtr-browsers.yml] [--output cbtr.json]
```

The generated settings file could have any name, and there could be multiple such settings files if you have various tests using different sets of browsers and tests. In case you have only one, then naming it `cbtr.json` and storing it in the root directory of your project would reduce the length of some commands in next steps.

More information:
- See [Settings](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings) to understand the format and contents of the settings file
- See [cbtr-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr-init) to understand its usage
- See following sections on how this file is used for your tests

## JavaScript Unit Testing
First complete the [Initial Common Steps](#initial-common-steps).
### Using Native Runner
Cross-browser-tests-runner has its own JavaScript unit tests runner called 'native runner'. To run your tests using this runner, add the following parameters in your test settings file:
- [framework](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings#framework) - the JavaScript unit test framework used in your tests
- [test_file](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Settings#test_file) - the local HTML file that your test would open

Run the following:
```bash
$ ./node_modules/.bin/cbtr-server --native-runner [--config cbtr.json]
```
This would run all your tests and exit once completed.

More information:
- See [Native Runner HTML Test File](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-Runner#html-test-file) for details on structure of the test HTML file 
- See [Server](See [Native Runner HTML Test File](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Server) for details on `cbtr-server` command

### Using Testem
Generate the Testem configuration file `testem.json` using [cbtr-testem-browserstack-init](#cbtr-testem-browserstack-init). It would overwrite `launchers` and `launch_in_ci` settings if present already.
```bash
$ ./node_modules/.bin/cbtr-testem-browserstack-init [--input cbtr.json] [--output testem.json]
```
Run the cross-browser-tests-runner [server](#server).
```bash
$ ./node_modules/.bin/cbtr-server &
```
Run testem in CI mode.
```bash
$ testem ci
```
## Selenium Testing
First complete the [Initial Common Steps](#initial-common-steps).

Add the following parameters in the test settings file:
- [test_file](#test_file)
- [test_script](#test_script)

Then run the cross-browser-tests-runner server as follows:
```bash
$ ./node_modules/.bin/cbtr-server --native-runner [--config cbtr.json]
```
This would run all your tests and exit once completed.
