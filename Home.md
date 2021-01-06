Welcome to the spot-core wiki!

# Introduction

Selenium Page Object Testing (aka SPOT) is a framework dedicated to Web UI test automation. Based on Selenium and JUnit, it makes integration test scenarios more robust and reliable increasing the ROI of tests automation for test teams.

Created on 2012 (as CSPF) when working on IBM Collaborative Lifecycle Management (CLM) project (where it’s still in use nowadays), it has evolved and renamed as SPOT when moving to IBM Operational Decision Manager (ODM) project and published on public GitHub repository on 2019.

Since its creation it has demonstrated that it’s a necessary tool for test teams which want to invest in Web UI tests automation for the long term. With a ratio of false negative less than 1% on its last version, the framework makes runs of scenarios based on this framework so reliable that it drastically reduces the cost of monitoring for test teams.

SPOT framework architecture is split in 3 main layers: core, applications and scenarios which allow an optimal code reusability and makes the implementation of new scenarios faster as code previously implemented can be easily reused. Each layer architecture is also split in separated parts: web, data/config and execution which both adds flexibility for the execution and makes the implementation clearer helping test developers to add new tests, modify existing tests or investigate test failures faster.

SPOT framework has been also designed using full Java Oriented Object design making its usability and portability maximal. For that it uses the Selenium WebDriver API and corresponding Page Objects pattern. For the execution, it’s based on JUnit 4 allowing its smooth usage with any build process (as Travis or Jenkins) with Maven commands.

Basically, the framework was developed following fundamental principles:
1. Robustness<br>
SPOT has to make the automated tests robust and it should not raise any false negative (i.e. due to the automated code itself). When such problems occur, they are rapidly addressed, especially in Core layer.

2. Easiness<br>
SPOT hides the underlying frameworks (i.e. Selenium and JUnit) by proposing an API which is applications web pages oriented. Hence testers do not need to know how Selenium works to write and to run tests. As they are supposed to know the product they want to test, looking at corresponding web page API methods is enough to write tests (e.g. click on a specific button, jump to another page, etc.).

3. Configurability<br>
SPOT allows testers to run the scenario in different configurations without changing anything in the code (neither in the framework, nor in the scenario). As an example, changing some parameters value is enough to run the scenario using various browsers or targetting different product installations. Changing scenario data is also possible using the same scenario arguments mechanism.

4. Tolerance<br>
SPOT is resilient if transient errors occur during a test. When that happens, there is some default mechanism to resume the scenario execution without failing. Of course, in such case, tester is warned of the error by dumping all information about it, but the scenario was able to smoothly run until the end.

5. Helpfulness<br>
SPOT helps testers when a failure occurs due to a product issue. A stack trace is printed in the console which allow to find rapidly where the failure occurred and identify which framework application API was in used. That definitely helps to quickly identify which precise part of the product is concerned by the failure. Also all detailed debug information are dumped in a log file and a screenshot is taken in case of error or exception during the scenario execution helping to investigate more complex issues as timing or sporadic ones.
Moreover, testers can globally decide whether a scenario should stop the execution as soon as an error occurs, but it also allows deciding this for each step or test. It also allows resuming the execution from the failure if a workaround has been applied manually for example. In case the scenario has continued after the failure, it allows running the single failing test again, e.g. for debug purposes.
Finally SPOT also offers testers to easily run the scenario both from an IDE during the implementation phase and when scenario is finally written to simply run it from a Maven command line (i.e. either on Windows Or Linux box). That allows to speed up the implementation and tuning, and on the other side an easy usage in build pipelines.