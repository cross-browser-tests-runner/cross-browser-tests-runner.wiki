## Server
The cross-browser-tests-runner server helps creating and managing tests and their state.
### As Native Runner
```bash
$ ./node_modules/.bin/cbtr-server --native-runner [--config path/to/cbtr.json]
```
In following cases the server runs all tests and exits once completed:
- JS testing browsers and [test_file](#test_file) settings are provided in input [cbtr.json](#cbtrjson)
- Selenium testing browsers, [test_file](#test_file), and [test_script](#test_script) settings are provided in input [cbtr.json](#cbtrjson)

If none of the above conditions are met with, it would keep running, listening on the specified/default port in the config, and this mode can be used to debug/test using a local browser. For example, if the server is listening on `7982` port on host `127.0.0.1`, and a test file `tests.html` exists at root of your project/repository, the following URL can be opened in a local browser: `http://127.0.0.1:7982/tests.html`.

### For Other Runners
```bash
$ ./node_modules/.bin/cbtr-server
```
It would keep running in foreground, waiting for tests to be run by the test runner used e.g. Testem.
### Usage
```bash
$ ./node_modules/.bin/cbtr-server [--help|-h] [--config|-c <config-file>] [--native-runner|-n] [--errors-only|-e] [--omit-traces|-o] [--error-reports-only|-E] [--omit-report-traces|-O]

Defaults:
 config              cbtr.json in project root, or CBTR_SETTINGS env var
 native-runner       false
 errors-only         false
 omit-traces         false
 error-reports-only  false
 omit-report-traces  false

Options:
 help                print this help
 config              cross-browser-tests-runner settings file
 native-runner       if the server should work as native test runner
 errors-only         (native runner only) print only the specs that failed
 omit-traces         (native runner only) print only the error message and no stack traces
 error-reports-only  (native runner only) report only the error specs from browser
 omit-report-traces  (native runner only) do not include stack traces in reports sent by browser
```