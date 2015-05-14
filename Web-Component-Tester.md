### Documentation :  
* [WCT](https://github.com/Polymer/web-component-tester)
* [Motivation for web-component-tester tool](https://www.polymer-project.org/0.5/articles/unit-testing-elements.html)

### Mocha :  
* Test framework with support for TDD (suite, test) & BDD (describe, it)  
* It can run with any assertion library should.js (Chai), node's assert modules, expect.js as long as they throw an error.  
* It works on node as well as browser  
* Mocha tries to find test files under 'test' directory. However, various other options are available.
[Test Options](http://stackoverflow.com/questions/10753288/how-to-specify-test-directory-for-mocha)

### Chai : Assertion library
* should
* expect (exposed via wct)
* assert (exposed via wct)

### Running wct tests
* Web server
    * HTML Suites.
    * Include browser.js
        * Contains all of WCT's client-side logic
        * Loads bundled libraries like Mocha & Chai
  
* WCT command line tool  
    * Install through NPM  
    * Java dependency. `$PATH`  
    * will run tests under `/test` directory by default. Override this by `wct /path/to/test`  
    * wct.conf.js at the root of your project.  
    * WCT provides local copy of browser.js if it finds reference to `web-component-tester/browser.js`

* [Run Tests](https://github.com/Polymer/web-component-tester#running-your-tests)

### Notes
* WCT defers tests till `WebComponentsReady` is fired
* [Grunt config](https://github.com/Polymer/web-component-tester#grunt)
