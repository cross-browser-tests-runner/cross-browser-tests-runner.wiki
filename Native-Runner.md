## Native Runner
The native test runner was included to provide easy [Code Coverage](#code-coverage) and [Failover](#failover) mechanism to counter different issues observed while building this tool, which were not possible to solve using third party runners/tools. It performs both JS and Selenium testing.
### Test HTML Format
A test HTML file used in testing with native runner needs to be in a specified format.
#### For Jasmine 1.x
Use the following sample and replace the annotated lines in the sample with your source and test javascript files.
```html
<!doctype html>
<html>
<head>
  <title>Cross Browser Tests Runner</title>
  <script src="//cdnjs.cloudflare.com/ajax/libs/jasmine/1.3.1/jasmine.js"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/jasmine/1.3.1/jasmine-html.js"></script>
  <script src="/cross-browser-tests-runner.js"></script>
  <script>
    (function() {
      var jasmineEnv = jasmine.getEnv();
      jasmineEnv.addReporter(new jasmine.HtmlReporter);
      window.onload = function() {
        jasmineEnv.execute();
      }
    })()
  </script>
  <!-- start of app and test code -->
  <script src="../../js/src/app.js"></script>
  <script src="../../js/tests/jasmine/test.js"></script>
  <!-- end of app and test code -->
  <link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/jasmine/1.3.1/jasmine.css">
</head>
<body>
  <div id="jasmine_content"></div>
</body>
</html>
```
### Test Script Contents
```javascript
'use strict'

exports.script = (driver, webdriver) => {
  return driver.findElement({id: 'test-message'})
  .then(el => {
    return el.getText()
  })
  .then(text => {
    console.log('Selenium Test Script: text of #test-message %s', text)
    return true
  })
}

exports.decider = (driver, webdriver) => {
  return Promise.resolve(true)
}
```
Above is an example Selenium test script. It exports two functions as shown above:
- `script` **required**: This implements the test script functionality.
- `decider` *optional*: This decides whether the test succeeded or failed.

Arguments provided to both functions:
- `driver`: This is the thenable web driver instance created by Builder. See [Selenium documentation](http://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_ThenableWebDriver.html).
- `webdriver`: This is the handle obtained with ```javascript require('selenium-webdriver')```

Both functions must return a `Promise` or `thenable`. See the [Selenium documentation](http://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_ThenableWebDriver.html).
### Code Coverage
If your JavaScript source is instrumented using a tool like Istanbul, the coverage data collected on the browser is automatically sent and stored into `coverage/` in your project's root, when using native runner. You can use Istanbul or any other compatible tool to generate lcov or other format reports, and upload to services like https://codecov.io, https://coveralls.io and others.
## Failover
### Platform tools instability
BrowserStack tunnels have been seen to die because of undocumented and unresolved issues. This messes up local testing as sometimes the tests cannot be loaded, or results cannot be sent back.

The BrowserStack platform code in cross-browser-tests-runner includes monitoring of tunnel processes and restarts any that die.
### Test results reporting retries
Test results and code coverage data sending fails if tunnels die. As seen in above section, a mechanism of restarting tunnels is in place. This is exploited by a retry with exponential backoff mechanism used for reporting test results that maximises the possibility of reporting to reach the server.

Such behavior is possible with our own code that is "instrumented" in your tests runtime when using [native runner](#native-runner). It's not possible to have such behavior when using testem or other tools because they have their own instrumented code.
### Test retries
Sometimes, tests fail even with above mechanisms in place. In the case of [native nunner](#native-runner), a test retry mechanism has been put in place. The number of retries can be controlled through [cbtr.json](#cbtrjson). This has been seen to improve on test failures as well.