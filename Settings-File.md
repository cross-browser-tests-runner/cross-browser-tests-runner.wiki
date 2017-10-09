- [Overview](#overview)
- [Format](#format)
    - [Examples](#examples)
        - [JavaScript Unit Testing](#javascript-unit-testing)
        - [Selenium Testing](#selenium-testing)
    - [Values](#values)
    - [capabilities](#capabilities)
    - [server](#server)
    - [parallel](#parallel)
- [Multiple Copies](#multiple-copies)
- [Samples](#samples)

## Overview

Cross-browser-tests-runner abstracts details of all integrated entities - cross-browser testing platform, third party unit test runners etc. under a uniform user interface, so that you can focus on writing your tests and get to test around all combinations of the integrated entities e.g. JavaScript unit tests on SauceLabs using Testem, Selenium tests on BrowserStack using in-built Native Runner etc. quickly. Having a uniform interface also means low efforts to spend on managing your tests.

Here is a build-up towards the need of a 'Settings file' towards the above objective.

1. As one can see in [Platform Configuration](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Platform-Configuration), since different cross-browser testing platform use different names for browsers and OSes, cross-browser-tests-runner helps your write your tests using uniform browser and platform name aliases, and would convert them to platform-specific names internally.
2. To improve efficiency in writing your test configuration, you write browsers involved in your tests in a [Browsers YAML file](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Browers-YAML-File) in a smart and compact format, using the uniform aliases from above.

The 'Settings File' is the third link of the above chain. It is a JSON format file that is generated based on the browsers YAML file. It eventually contains other details of your tests e.g. unit testing framework, the test file paths etc. It serves the following purposes:

1. Provides test settings for the in-built JavaScript unit tests and Selenium tests runner
2. Serves as the common input file to generate multiple third party unit tests runner settings file e.g. testem.json, using executable binaries provided by cross-browser-tests-runner. This is in line with the objective of abstracting integrated entities. Since each third party unit tests runner have their own configuration syntax, generating each of them from a common settings file helps with better efficiency and reducing management efforts.

## Format
### Examples
#### JavaScript Unit Testing

```javascript
{
  "framework": "jasmine",
  "test_file": "tests/functional/code/tests/jasmine/html/tests.html",
  "retries": 1,
  "limit": "4mb",
  "browsers": {
    "BrowserStack": {
      "JS": [
        {
          "os": "Windows",
          "osVersion": "7",
          "browser": "Chrome",
          "browserVersion": "40.0"
        },
        {
          "os": "iOS",
          "osVersion": "6.0",
          "browser": "Mobile Safari",
          "browserVersion": null,
          "device": "iPad 3rd (6.0)"
        }
      ]
    },
    "SauceLabs": {
      "JS": [
        {
          "os": "Windows",
          "osVersion": "8",
          "browser": "Chrome",
          "browserVersion": "43.0"
        },
        {
          "os": "Linux",
          "osVersion": null,
          "browser": "Android Browser",
          "browserVersion": "4.4"
        }
      ]
    }
  },
  "capabilities": {
    "BrowserStack": {
      "local": true,
      "localIdentifier": "native-functional-tests",
      "build": "native-runner-build",
      "test": "native-runner-functional-test",
      "project": "cross-browser-tests-runner/cross-browser-tests-runner",
      "screenshots": true
    },
    "SauceLabs": {
      "local": true,
      "localIdentifier": "native-functional-tests",
      "build": "native-runner-build",
      "test": "native-runner-functional-test",
      "framework": "custom",
      "timeout": 90,
      "screenshots": true
    }
  },
  "server": {
    "port": 8000,
    "host": "127.0.0.1"
  },
  "parallel": {
    "BrowserStack": 2,
    "SauceLabs": 5
  }
}
```

#### Selenium Testing

```javascript
{
  "test_file": "tests/functional/code/tests/selenium/html/tests.html",
  "test_script": "tests/functional/code/scripts/selenium/script-1.js",
  "browsers": {
    "BrowserStack": {
      "Selenium": [
        {
          "os": "Mac OSX",
          "osVersion": "Mavericks",
          "browser": "Firefox",
          "browserVersion": "37.0"
        },
        {
          "os": "iOS",
          "osVersion": "8.3",
          "browser": "Mobile Safari iPad",
          "browserVersion": null,
          "device": "iPad Air"
        }
      ]
    },
    "SauceLabs": {
      "Selenium": [
        {
          "os": "Mac OSX",
          "osVersion": "10.9",
          "browser": "Chrome",
          "browserVersion": "33.0"
        },
        {
          "os": "Android",
          "osVersion": "5.0",
          "browser": "Android Browser",
          "browserVersion": null,
          "device": "Android Emulator"
        }
      ]
    }
  },
  "capabilities": {
    "BrowserStack": {
      "local": true,
      "localIdentifier": "native-functional-tests",
      "build": "native-runner-build",
      "test": "native-runner-functional-test",
      "project": "cross-browser-tests-runner/cross-browser-tests-runner",
      "screenshots": true,
      "timeout": 120
    },
    "SauceLabs": {
      "local": true,
      "localIdentifier": "native-functional-tests",
      "build": "native-runner-build",
      "test": "native-runner-functional-test",
      "project": "cross-browser-tests-runner/cross-browser-tests-runner",
      "screenshots": true,
      "timeout": 120
    }
  },
  "server": {
    "port": 7883,
    "host": "127.0.0.1"
  },
  "parallel": {
    "BrowserStack": 2,
    "SauceLabs": 5
  }
}
```

### Values

Parameter|Applies To|Description|Possible Values|Default
-|-|-|-|-
`framework`|JavaScript unit tests using the in-built native runner|It is the name of the JavaScript unit tests framework used in your tests|`jasmine`|`jasmine`
`retries`|JavaScript unit tests using the in-built native runner|Number of retries to try a test once it fails (See [Retries](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-Runner#test-retries))|>=0|`0`
`limit`|JavaScript unit tests using the in-built native runner|Size limit of data (test reports, and code coverage data) sent by a browser to accept|See [Request Size Limit](https://www.npmjs.com/package/body-parser#limit)|`"4mb"`
`test_file`|JavaScript unit tests and Selenium tests using the in-built native runner|Path of test HTML file(s), must be relative to root directory of your project (See [Test HTML](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-Runner#test-html) for details)|A string or an array of strings - one per test html file|
`test_script`|Selenium tests|Path of Selenium test script(s), must be relative to root directory of your project (See [Test Script](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Native-Runner#test-script) for details)|A string or an array of strings - one per test script file|
`browsers`|All testing|The set of browsers to use for your tests - generated by [cbtr-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90init) based on browsers specified in your [Browsers YAML file](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/Browers-YAML-File) file||
`capabilities`|All testing|Testing "capabilities" other than browser details - generated with defaults by [cbtr-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90init)|See [capabilities](#capabilities)|See [capabilities](#capabilities)
`server`|All testing|Server host and port - generated with defaults by [cbtr-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90init)|See [server](#server)|See [server](#server)
`parallel`|All testing|Number of sessions to run in parallel on a cross-browser testing platform - generated with defaults by [cbtr-init](https://github.com/cross-browser-tests-runner/cross-browser-tests-runner/wiki/cbtr%E2%80%90init)|See [parallel](#parallel)|See [parallel](#parallel)

### capabilities

Parameter|Description|Possible Values|Default
-|-|-|-
`local`|Enforces testing of local pages if set to `true`|`true`,`false`|`true`
`localIdentifier`|Identifier for tunnel used for local testing|`string` type|
`screenshots`|Enables taking screenshots if set to `true`, disables if set to false|`true`,`false`|`true` for `BrowserStack`
`video`|Enables capturing a video of test if set to `true`, disables if set to false|`true`,`false`|
`timeout`|Timeout for a browser/test session in seconds (**note**: BrowserStack has a minimum 60s timeout requirement)|>0|`120`
`project`|`username/repo` slug of your project, automatically set if running on Travis, Circle or Appveyor|`string` type|`"anonymous/anonymous"`
`build`|build id for your tests, automatically set if running on Travis, Circle of Appveyor to commit SHA1|`string` type|Output of `git rev-parse HEAD`
`test`|Name for your test session (applies to all browser sessions in your tests), automatically set to a unique identifier if running on Travis, Circle or Appveyor|`string` type|A uuid
`framework`|**SauceLabs only**<br><br>SauceLabs auto-closes JavaScript unit test sessions, which means that the test results do not reach our native runner server breaking functionality. To work around this, we override the SauceLabs framework capability so that SauceLabs does not attempt auto closing the session. The value 'custom' provides us with this desired effect.|`"custom"`|`"custom"`

### server

Parameter|Description|Possible Values|Default
-|-|-|-
`host`|The IP address on which the test server listens|ip address, host name|`"127.0.0.1"`
`port`|The port on which the test server listens|`number` type|`7982`

No changes in this section are needed unless:
- You need to connect to the server from a separate machine (probably for your local testing) and not using a tunnel. In such case you may want to change it to `"0.0.0.0"`.
- The port `7982` is in use by some other process

### parallel
Parameter|Description|Possible Values|Default
-|-|-|-
`BrowserStack`|Number of sessions that can be run in parallel on BrowserStack|>0|`2`
`SauceLabs`|Number of sessions that can be run in parallel on SauceLabs|>0|`2`

## Multiple Copies

You can have more than one test settings files, if you need to break your work down into multiple tests.

## Samples

`./node_modules/cross-browser-tests-runner/samples/cbtr*.json`
