- [Overview](#overview)
- [Format](#format)
    - [Example](#example)
    - [Values](#values)
- [Multiple Copies](#multiple-copies)
- [Samples](#samples)

## Overview

A typical cross-browser test involves running your code on multiple browsers. Specifying them in the form of what is referred as "Selenium capabilities" and managing them becomes complex as it requires too much of code.

Cross-browser-tests-runner provides you with a compact and smart format in which you can specify the browsers. This helps you manage the browsers to be used in your tests more efficiently.

## Format
It's a YAML file with the following format:

```yml
<Platform>:
  <Test Type>:
    <OS>:
      <OS Version>:
        <Browser>:
          - <Browser Versions> | <Devices>
```

### Example

```yml
BrowserStack:
  JS:
    Windows:
      7:
        Chrome:
          - 32.0-36.0
          - "23.0"
    iOS:
      "6.0":
        Mobile Safari:
          - "iPad 3rd (6.0)"
          - "iPhone 4S (6.0)"
  Selenium:
    Mac OSX:
      Lion:
        Firefox:
          - 23.0-31.0
          - "36.0"
    Android:
      "5.0":
        Android Browser Selenium:
          - "Google Nexus 5"
```

### Values

Parameter|Values
-|-
`Platform`|`BrowserStack`, `SauceLabs`
`Test Type`|`JS`, `Selenium`
`OS`|Any of the OSes specified in platform-specific configuration for the given `Platform` and `Test Type` e.g. `node_modules/cross-browser-tests-runner/conf/browserstack-conf.json` for `BrowserStack`
`OS Version`|Any of the versions available for the chosen `OS` in platform-specific configuration
`Browser`|Any of the browsers available for the chosen `OS Version` in platform-specific configuration
`Browser Versions`|A list of versions from those available for the chosen `Browser` in platform-specific configuration. As can be seen in the example above, a range of versions can be specified e.g. 12.0-19.0.
`Devices`|A list of devices from those available for the chosen `Browser` in platform-specific configuration

> Please use double quotes around numeric values to avoid unwanted errors caused by the YAML parser.

## Multiple Copies

You can create this file anywhere in your project, and you can have multiple such files if you have various tests, with each using different sets of browsers.

## Samples

`./node_modules/cross-browser-tests-runner/samples/.cbtr-browsers*.yml`