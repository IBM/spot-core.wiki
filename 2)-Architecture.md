As said in the introduction, SPOT is a framework written in Java and following a full Oriented Object design.

Here's the detail of this architecture:
![SPOT Architecture](https://github.com/IBM/spot-core/blob/master/SPOT%20Architecture.png)

And this architecture for sample scenario implemented in this repository:
![SPOT Architecture Sample](https://github.com/IBM/spot-core/blob/master/SPOT%20Architecture%20Sample.png)

# Core _layer_

This level implements basic test objects relying on JUnit and Selenium frameworks and is defined in `spot-core-fwk` Maven project.


## Scenario

The first basic object is the scenario (`Scenario`) which is defined as a list of steps (`ScenarioStep`). Since the framework has switched to JUnit 4, the scenario now only uses a specific runner (`ScenarioRunner`) which inherits from the `Suite` runner and each step uses a specific runner (`ScenarioStepRunner`) which inherits from the default `BlockJUnit4ClassRunner`.

The list of scenario steps is simply defined as the argument of the `@SuiteClasses` annotation.

Scenario execution is controlled by a specific object (`ScenarioExecution`) to allow user to start and end it at any convenient point (useful to resume it when unexpected failure occurs).

## Data/Config

Scenario data is controlled by a specific object (`ScenarioData`) to allow user to specify any typical data to be used during the scenario execution. Of course, at this abstract level, no specific data is defined.

Configuration objects are introduced at this level to allow scenario to have easy access to configuration basic information as:

    Browser: information about browser used for the test (kind, profile, executable, etc.)
    Timeouts: timeouts for basic operations (e.g. default, open/close page/dialog, short operation, etc.)
    Topology: list of applications and servers implied during the test
    User: user connected to the page/application


## Web

The framework also provides a model which implements `WebDriver` and `WebElement` Selenium interfaces (respectively `WebBrowser` and `WebBrowserElement`) but it also has some classes adding some basic API for some typical operations inside the browser:

- `WebPage`: Class to manage a web page currently displayed in the browser
- `WebPageElement`: Class to manage a web element used in a web page
  + `WebElementWrapper`: Class to manage a web element wrapped in a page element
    + `SpotAbstractTableElement`: Class to manage common code for `table` web element
      + `SpotAbstractGridElement`: Class to handle common code for web element with `table` tag name and using grid specifications
      + `SpotSimpleTableElement`: Class to handle simple web element with `table` tag name
    + `SpotAbstractWindowElement`: Class to manage common code for web element matching a window opened in web page
      + `SpotAbstractDialog`: Class to manage common code for web element matching a dialog opened in web page
        + `SpotConfirmationDialog`: Class to manage simple confirmation dialog that contains two buttons
        + `SpotAbstractFrameDialog`: Class to manage a dialog opened in a frame
      + `WebMenu`: Class to manage common code for web element matching a menu opened in web page
        + `SpotCKEditorMenu`: Class to manage a menu used from a CKE Editor
        + `SpotItemsListMenu`: Class to manage a menu relying on items list for accessing elements
      + `WebTextHover`: Class to manage common code for web element matching a text hover opened in web page
        + `WebTextLinkHover`: Class to manage any window opened as a simple link hover in a web page
        + `WebRichHover`: Class to manage any window opened as a rich hover in a web page
    + `SpotExpandableElement`: Class to manage an expandable web element in a web page
    + `SpotSelectableElement`: Class to manage a selectable web element in a web page
      + `SpotAttributeSelectableElement`: Class to manage a selectable web element in a web page using a specific attribute to tell whether the element is selected or not
        + `SpotCheckableElement`: Class to manage a checkable web element (eg. typically a check-box) in a web page
    + `SpotTreeNodeElement`: Class to manage a node element in a tree element
    + `WebCKEditorFramedElement`: Class to handle a CKEditor web element located in an iframe
    + `WebCKEditorSimpleElement`: Class to handle a CKEditor web element in an Web page
    + `WebContentArea`: Class to manage a content area in a web page
    + `WebSelectElement`: Class to manage a 'select' web element

This encapsulation hides Selenium framework complexity, bugs, possible future changes, etc. to sub-levels making them nearly independent from it.

Notes:
1. `WebDriver` interface is implemented by `WebBrowser` class which is specialized for each kind of supported browsers: Firefox, Google Chrome, Microsoft Edge and Safari
1. `WebElement` interface is implemented by `WebBrowserElement` class which makes automatic recovery when the wrapped element becomes stale.

# Product _layers_

The product layer is a specialization of Core for product tests and in our sample is defined in `spot-samples-pages` Maven project.
 
## Application Web

Its main goal is to refine web classes to any classes which might be used while running a test scenario against the tested application.

Typically, we expect to have at this level one class per page (concrete classes in `ToolsQaAbstractPage` hierarchy), dialog (`ToolsQaModalDialog`),  or menu (`ToolsQaGroupMenu`) likely to be opened while testing the <b>ToolsQA</b> application.

Each application page has specific API methods allowing users to access the corresponding specific page functionality.

The sample scenario only uses a part of all existing Tools QA web pages, hence not all possible page classes are currently implemented at this framework level. The objective is to enrich this level while implementing new scenarios and then finally have the maximum of the application web page classes implemented at this level...
 
## Application Scenario

This framework level does not specialize scenario objects
 
## Application Data/Config

Configuration objects are also refined at this framework level, typically to access information needed while running tests against <b>ToolsQA</b> application:

    `SpotSampleTimeouts`: Timeouts used while running a sample scenario
    `ToolsQaTopology`: Class to manage the Topology for <b>ToolsQA</b> pages

 
# Scenarios _layer_

This level is the concrete level for any scenario.

## ToolsQa samples scenarios

This scenario has been implemented to demo the framework usefulness while writing new test scenarios. It's defined in `spot-samples-scenarios` Maven project.

It defines a basic scenario skeleton (`SampleToolsQaScenario`) with 2 steps and its associated classes:

    the runner (`SampleToolsQaScenarioRunner`) to initialize the execution
    the step runner (`SampleToolsQaScenarioStepRunner`) to initialize the execution in case of a single step test class run
    the execution (`SampleToolsQaScenarioExecution`) to initialize the specific scenario data object
    the data (`SampleToolsQaScenarioData`) to initialize scenario specific data
    the step (`SampleToolsQaScenarioStep`) to access easily to scenario data and also improve page loading by using the scenario data

The two steps are also implemented with their specific tests:
- `SampleToolsQaStep00_TextBox`: Test the <b>Text Box</b> elements in <b>Elements/<b> group of <b>ToolsQA</b> site.
- `SampleToolsQaStep01_Dialog`: Test the <b>Modal Dialogs</b> elements in <b>Alerts, Frame & Windows/<b> group of <b>ToolsQA</b> site.

