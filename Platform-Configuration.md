- [Overview](#overview)
- [Local Configuration Files](#local-configuration-files)
- [Updating Configuration](#updating-configuration)
- [Aliases](#aliases)
- [JS and Selenium Browsers](#js-and-selenium-browsers)
- [Browser Versions vs Device Names](#browser-versions-vs-device-names)

## Overview
Cross-browser testing platforms e.g. BrowserStack, SauceLabs etc. keep changing the browsers/platforms combinations they support. Some old ones may be removed from the platform, or some new ones would be added over time.

To easily manage and adapt your tests to such changes, cross-browser-tests-runner has tools to fetch the supported browsers/platforms configuration of each testing platform and store them locally. The browsers/platforms specified in your tests are validated against the locally stored configuration files.

## Local Configuration Files

The `./node_modules/cross-browser-tests-runner/conf` directory contains these:
- **cbtr-conf.json**: summary of operating systems and browsers supported across all cross-browser testing platforms
- **browserstack-conf.json**: browsers and operating systems supported by BrowserStack
- **saucelabs-conf.json**: browsers and operating systems supported by SauceLabs

## Updating Configuration

Replace `{platform}` in the command below with any of the following: `browserstack`, `saucelabs`.
```bash
$ ./node_modules/.bin/cbtr-{platform}-update
```

## Aliases

Cross-browser testing platforms use different names/acronyms for various browsers and operating systems. Cross-browser-tests-runner provides aliases such that when writing a test you can use a standard name e.g. `Internet Explorer` when it is referred to as `ie` by BrowserStack, and `internet explorer` by SauceLabs. While running your tests, the conversion into platform-specific names is internally done by cross-browser-tests-runner. This helps you avoid figuring out the browser/platform nomenclature per cross-browser testing platform.

The mappings of aliases into their platform-specific names are available in the platform configuration files.

## JS and Selenium Browsers

Some cross-browser testing platforms provide different browsers for JavaScript unit testing and Selenium testing. This is taken into account, and the configuration files store `JS` and `Selenium` browsers of each platform separately. This helps you avoid figuring out the details, and to write your tests you can refer to the configuration files directly.

- `JS` browsers: for writing JavaScript unit tests using testing frameworks
- `Selenium` browsers: for writing Selenium-based tests

## Browser Versions vs Device Names

Cross-browser testing platforms typically specify desktop and mobile browsers differently.

For desktop browsers (accessed through Selenium) the following primary parameters are used:
- OS
- OS version
- browser name
- browser version

For mobile browsers (accessed through Appium) the following primary parameters are used:
- OS
- OS version
- browser name
- device name

So the parameters that differ are "browser version" and "device name". This design goes with the fact that on mobile platforms, mostly only the native browser is available to test and versions of native browsers are tied up with the mobile OS version, unlike a desktop OS where multiple versions of different browsers are made available for testing. Also, mobile testing includes testing on multiple devices unlike desktop testing.

The configuration files organize the browser details data keeping this structure in mind.