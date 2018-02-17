# My solution
* https://github.com/azachar/protractor-screenshoter-plugin (MIT licence, disclaimer: I am the author)

  A brand new jasmine2 protractor plugin that captures for each browser instance a screenshot and console logs. The snapshot is made optionally for each expect or spec. Plugins comes with a beautiful angular based analytics tool to visually check and fix tests results.

  :+1: Can create screenshots for each **expect**

  :+1: Can create HTML snapshots for the whole page for each **expect**

  :+1: Can create dump (like a DB dump) for each **expect**

  :+1: Can fail if there are too many logs in your browser console

  :+1: Support multiple forked browsers

  :+1: Has tests coverage

  :+1: Comes with an [Angular based HTML reporter](https://github.com/azachar/screenshoter-report-analyzer)

  :+1: Integrates with CI servers (Travis, GitLab, CircleCI)

  :-1: Created just recently, so it is still a bit unknown

# Alternatives
Here is a list of alternatives with a quick review of pros and cons of them.
None of them satisfied my requirements, so I wrote [protractor-screenshoter-plugin](https://github.com/azachar/protractor-screenshoter-plugin).

Sorted by stars as of October 14th, 2016.

* https://github.com/swissmanu/protractor-screenshot-reporter (62 stars, 22 forks, MIT licence)

  Use the screenshot reporter to capture screenshots from your Selenium nodes after each executed Protractor test case.

  :+1: A screenshot is saved as PNG image. Along with it, a JSON file with a matching filename is created.

  :+1: Path builder

  :-1: doens't capture browser's logs

  :-1: doens't generate html report

  :-1: doens't capture screen after each expectation

  :-1: unmaintained at the moment

  :-1: no tests

* https://github.com/jintoppy/protractor-html-screenshot-reporter (54 stars, 55 forks, MIT licence)

  An npm module and grunt plugin which generates your Protractor test reports in HTML with screenshots

  :+1: Add title for the html report (optional)
  :+1: you will also get a summary report, Stack trace information also.

  :-1: design looks so y2k.

  :-1: No support for forked browsers

  :-1: no tests

* https://github.com/mlison/protractor-jasmine2-screenshot-reporter (49 stars, 56 forks,  unknown licence)

  will capture a screenshot after each executed test case and store the results in a HTML report. Supports jasmine2.

  :+1: capable to capture forked browsers.

  :+1: tests

  :-1: doesn't capture logs

  :-1: doens't generate html report

  :-1: doens't capture screen after each expectation

* https://github.com/burnsred/protractor-screenshots (12 stars, 9 forks, unknown licence)

  Integrates protractor and webdriver to let tests take and compare screenshots at different sizes.

  :collision: The name is misleading, it doesn't do any reporting as one would expect.
  :+1: tests

* https://github.com/bcole/protractor-angular-screenshot-reporter (4 stars, 55 forks, MIT licence)

  An npm module and which generates your Protractor test reports in HTML (angular) with screenshots

  :+1: angular base html reporter

  :+1: screenshot reporter will generate JSON and PNG files for each test.

  :-1: no support for forked browser instances

  :-1: doens't provide your browsers console logs, only protractor one (a bit useless)

  :-1: no tests

* https://github.com/abhishekswain/jasmine2-protractor-utils (10 stars, 4 forks, MIT licence)

  Utilities for Protractor with jasmine2 [Screenshot, Browser Console log and more]

  :+1: Can create screenshots for each expect

  :+1: Can fail if there are too many logs in your browser console

  :-1: Doesn't support multiple browsers

  :-1: Has no tests coverage

  :-1: The reporter did not work out of box when I tried it.

* https://github.com/KrekkieD/protractor-snapshot (5 stars, 9 forks, unknow licence)

  Protractor screenshot and html snapshot utility. Create HTML snapshots and screenshots from anywhere in your end-to-end tests.

  :+1: create html snapshot besides screenshot

  :+1: can create screenshots with multiple resolutions

  :+1: tests

  :boom: Do it yourself!

  :-1: need to manually add a code into your tests, no reporting nor analytics.

* https://github.com/Evilweed/protractor-beautiful-reporter (2 stars, 0 forks, MIT licence)

  An npm module and which generates your Protractor test reports in HTML (angular) with screenshots, durations, browser logs, and stack trace.

  :+1: angular base html reporter

  :+1: screenshot reporter will generate JSON and PNG files for each test.

  :+1: provides browser console logs, test durations

  :-1: no support for forked browser instances

  :-1: no tests

* https://github.com/excenter/protractor-screenshots-on-demand ( 1 star, 0 forks, unknown licence)

  Take screenshots in protractor with a simple command

  :boom: Do it your self.

  :-1: It makes screenshots on demand, no reporting no analytics.

  :-1: no tests


* https://egghead.io/lessons/angularjs-automated-screenshots-of-your-e2e-protractor-tests

  :boom: Do it all yourself

If you know other projects - feel free to edit this Wiki page!
