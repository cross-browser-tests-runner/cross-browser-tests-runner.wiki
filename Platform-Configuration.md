Cross-browser testing platforms e.g. BrowserStack, SauceLabs etc. keep changing the browsers/platforms combinations they support. Some old ones may be removed from the platform, or some new ones would be added over time.

To easily manage and adapt your tests to such changes, cross-browser-tests-runner has tools to fetch the supported browsers/platforms configuration of each testing platform and store them locally. The browsers/platforms specified in your tests are validated against the locally stored configuration files.

## Local Configuration Files

## Updating Configuration