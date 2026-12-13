## Hi, I'm Eduardo 👋

Senior QA Automation Engineer / SDET, about seven years in software, including a few as a frontend
developer. I test web apps with Playwright and TypeScript, and mobile apps with Python, pytest and
Appium on real iOS and Android devices.

[LinkedIn](https://www.linkedin.com/in/eduardo-afonsojr)

### Projects

**[playwright-banking-e2e](https://github.com/eduardo-afonsojr/playwright-banking-e2e)** is a
test architecture built around a small Next.js app: Playwright end-to-end specs with page objects
and failure paths through network interception, Jest unit and integration tests against a real
MongoDB, an API contract suite run with Newman, and a CI pipeline with sharded end-to-end runs on
GitHub Actions, mirrored on GitLab CI.

**[headcount](https://github.com/eduardo-afonsojr/headcount)** fails CI when tests silently stop
running, by comparing JUnit XML reports with a committed inventory of which tests ran and how
often. On Datafaker's suite, a renamed test class, a `@Disabled` test and a dropped parameter row
still gave Maven `BUILD SUCCESS`; headcount failed with exactly those four tests.

### Open source

I fix bugs in open-source testing tools. A few of them:

- **Appium:** screenshots taken from the MJPEG stream could be older than the screen, because the
  parser lost a frame whenever a read did not hold exactly one. Fixed in both the UiAutomator2 and the XCUITest driver ([#1111](https://github.com/appium/appium-uiautomator2-driver/pull/1111), [#3181](https://github.com/appium/appium-xcuitest-driver/pull/3181)).
- **TestNG:** `successPercentage` counted failures off by one and lost those of retried invocations,
  so a method could pass with more failures than it allows ([#3696](https://github.com/testng-team/testng/pull/3696), [#3702](https://github.com/testng-team/testng/pull/3702)).
- **MockK:** `match { }` on a value-class argument threw `ClassCastException`, and `withArg { }`
  did not match, because the lambdas got the argument unboxed ([#1682](https://github.com/mockk/mockk/pull/1682)).
- **Kotest:** a property test over a `LocalDateTime` range within one day could hang forever
  waiting for an edge case ([#6346](https://github.com/kotest/kotest/pull/6346)).

Merged pull requests per project: [![TestNG](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Atestng-team%2Ftestng&label=TestNG&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Atestng-team%2Ftestng&type=pullrequests) [![Appium](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+org%3Aappium&label=Appium&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+org%3Aappium&type=pullrequests) [![MockK](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Amockk%2Fmockk&label=MockK&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Amockk%2Fmockk&type=pullrequests) [![Kotest](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Akotest%2Fkotest&label=Kotest&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Akotest%2Fkotest&type=pullrequests) [![CodeceptJS](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Acodeceptjs%2FCodeceptJS&label=CodeceptJS&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Acodeceptjs%2FCodeceptJS&type=pullrequests) [![Datafaker](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Adatafaker-net%2Fdatafaker&label=Datafaker&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Adatafaker-net%2Fdatafaker&type=pullrequests) [![uiautomator2](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Aopenatx%2Fuiautomator2&label=uiautomator2&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Aopenatx%2Fuiautomator2&type=pullrequests)

### Tools

<p>
  <img alt="Playwright" title="Playwright" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/playwright/playwright-original.svg" />
  <img alt="TypeScript" title="TypeScript" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" />
  <img alt="Python" title="Python" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" />
  <img alt="pytest" title="pytest" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pytest/pytest-original.svg" />
  <img alt="Appium" title="Appium" height="32" src="https://avatars.githubusercontent.com/u/3221291?v=4" />
  <img alt="Java" title="Java" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" />
  <img alt="Kotlin" title="Kotlin" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kotlin/kotlin-original.svg" />
  <img alt="Jest" title="Jest" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jest/jest-plain.svg" />
  <img alt="Postman" title="Postman" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postman/postman-original.svg" />
  <img alt="GitHub Actions" title="GitHub Actions" height="32" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" />
</p>
