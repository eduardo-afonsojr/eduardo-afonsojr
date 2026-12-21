## Hi, I'm Eduardo 👋

**Senior SDET based in São Paulo, Brazil** · [LinkedIn](https://www.linkedin.com/in/eduardo-afonsojr/)

I build automated tests for web apps, APIs, and mobile apps. I also fix bugs in the tools that run those tests. I have over seven years of experience in software, including nearly three as a frontend developer. Today I work with Playwright and TypeScript on the web and Python, pytest, and Appium on real iOS and Android devices.

### Open source contributions

[![Merged PRs in public repositories outside my account](https://img.shields.io/github/issues-search?query=is%3Apr+is%3Amerged+author%3Aeduardo-afonsojr+is%3Apublic+-user%3Aeduardo-afonsojr&label=Merged+PRs&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aeduardo-afonsojr+is%3Apublic+-user%3Aeduardo-afonsojr&type=pullrequests)

The counter tracks my merged pull requests in public repositories outside my GitHub account. Here are a few examples from four testing frameworks.

| Project | What I fixed | Merged PRs |
| --- | --- | --- |
| **Appium** | Fixed MJPEG frame parsing in the Android and iOS drivers so screenshots no longer showed stale frames when a network read split or combined frames. | [UiAutomator2 #1111](https://github.com/appium/appium-uiautomator2-driver/pull/1111) · [XCUITest #3181](https://github.com/appium/appium-xcuitest-driver/pull/3181) |
| **TestNG** | Fixed an off-by-one error in `successPercentage` and made sure failures from retried invocations count toward the limit. | [#3696](https://github.com/testng-team/testng/pull/3696) · [#3702](https://github.com/testng-team/testng/pull/3702) |
| **MockK** | Fixed how `match` and `withArg` handle Kotlin value classes so matchers receive the expected type. | [#1682](https://github.com/mockk/mockk/pull/1682) |
| **Kotest** | Fixed a hang in property tests that generated dates and times within a single day. | [#6346](https://github.com/kotest/kotest/pull/6346) |

Merged pull requests per project: [![TestNG](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Atestng-team%2Ftestng&label=TestNG&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Atestng-team%2Ftestng&type=pullrequests) [![Appium](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+org%3Aappium&label=Appium&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+org%3Aappium&type=pullrequests) [![MockK](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Amockk%2Fmockk&label=MockK&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Amockk%2Fmockk&type=pullrequests) [![Kotest](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Akotest%2Fkotest&label=Kotest&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Akotest%2Fkotest&type=pullrequests) [![CodeceptJS](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Acodeceptjs%2FCodeceptJS&label=CodeceptJS&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Acodeceptjs%2FCodeceptJS&type=pullrequests) [![Datafaker](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Adatafaker-net%2Fdatafaker&label=Datafaker&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Adatafaker-net%2Fdatafaker&type=pullrequests) [![uiautomator2](https://img.shields.io/github/issues-search?query=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Aopenatx%2Fuiautomator2&label=uiautomator2&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Aeduardo-afonsojr+is%3Amerged+repo%3Aopenatx%2Fuiautomator2&type=pullrequests)

### Featured projects

#### [headcount](https://github.com/eduardo-afonsojr/headcount)

A green build can hide missing tests. I built headcount to compare JUnit XML reports with a versioned test inventory and fail CI when tests disappear, run fewer times, or start getting skipped.

In a demo using Datafaker’s test suite, Maven reported `BUILD SUCCESS` after I renamed a test class, disabled a test, and removed a parameter row. Headcount flagged all four missing test cases.

#### [playwright-banking-e2e](https://github.com/eduardo-afonsojr/playwright-banking-e2e)

**[Live demo](https://playwright-banking-e2e.vercel.app/) · [Test report](https://eduardo-afonsojr.github.io/playwright-banking-e2e/)**

I built a small banking app to show how I test transfers, account balances, and transaction history. Playwright covers user journeys and simulates network failures. Jest tests business rules in isolation and API handlers against a real MongoDB instance, and Newman verifies API contracts. GitHub Actions splits the end-to-end suite across parallel jobs and publishes the report.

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
