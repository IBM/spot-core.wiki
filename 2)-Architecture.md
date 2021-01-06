As said in the introduction, SPOT is a framework written in Java and following a full Oriented Object design.

Here's the detail of this architecture:
![SPOT Architecture](https://github.com/IBM/spot-core/blob/master/SPOT%20Architecture.png)

And this architecture for sample scenario implemented in this repository:
![SPOT Architecture Sample](https://github.com/IBM/spot-core/blob/master/SPOT%20Architecture%20Sample.png)

# Core Layer

This level implements basic test objects relying on JUnit and Selenium frameworks and is defined in spot-core-fwk Maven project.


## Scenario

The first basic object is the scenario (Scenario) which is defined as a list of steps (ScenarioStep). Since the framework has switched to JUnit 4, the scenario now only uses a specific runner (ScenarioRunner) which inherits from the Suite runner and each step uses a specific runner (ScenarioStepRunner) which inherits from the default BlockJUnit4ClassRunner.

The list of scenario steps is simply defined as the argument of the @SuiteClasses annotation.

Scenario execution is controlled by a specific object (ScenarioExecution) to allow user to start and end it at any convenient point (useful to resume it when unexpected failure occurs).

## Data/Config

Scenario data is controlled by a specific object (ScenarioData) to allow user to specify any typical data to be used during the scenario execution. of course, at this abstract level, no specific data is defined.

Configuration objects are introduced at this level to allow scenario to have easy access to configuration basic information as:

    Browser: information about browser used for the test (kind, profile, executable, etc.)
    Timeouts: timeouts for basic operations (e.g. default, open/close page/dialog, short operation, etc.)
    Topology: list of applications and servers implied during the test
    User: user connected to the page/application


## Web

The framework also provides a model which implements WebDriver and WebElement Selenium interfaces (respectively WebBrowser and WebBrowserElement) but it also has some classes adding some basic API for some typical operations inside the browser:

- WebPage: Class to manage a web page currently displayed in the browser
- WebPageElement: Class to manage a web element used in a web page
  + WebElementWrapper: Class to manage a web element wrapped in a page element
    + SpotAbstractTableElement: Class to manage common code for `table` web element
      + SpotAbstractGridElement: Class to handle common code for web element with `table` tag name and using grid specifications
      + SpotSimpleTableElement: Class to handle simple web element with `table` tag name
    + SpotAbstractWindowElement: Class to manage common code for web element matching a window opened in web page
      + SpotAbstractDialog: Class to manage common code for web element matching a dialog opened in web page
        + SpotConfirmationDialog: Class to manage simple confirmation dialog that contains two buttons
        + SpotAbstractFrameDialog: Class to manage a dialog opened in a frame
      + WebMenu: Class to manage common code for web element matching a menu opened in web page
        + SpotCKEditorMenu: Class to manage a menu used from a CKE Editor
        + SpotItemsListMenu: Class to manage a menus relying on items list for accessing elements
      + WebTextHover: Class to manage common code for web element matching a text hover opened in web page
        + WebTextLinkHover: Class to manage any window opened as a simple link hover in a web page
        + WebRichHover: Class to manage any window opened as a rich hover in a web page
    + SpotExpandableElement: Class to manage an expandable web element in a web page
    + SpotSelectableElement: Class to manage a selectable web element in a web page
      + SpotAttributeSelectableElement: Class to manage a selectable web element in a web page using a specific attribute to tell whether the element is selected or not
        + SpotCheckableElement: Class to manage a checkable web element (eg. typically a check-box) in a web page
    + SpotTreeNodeElement: Class to manage a node element in a tree element
    + WebCKEditorFramedElement: Class to handle a CKEditor web element located in an iframe
    + WebCKEditorSimpleElement: Class to handle a CKEditor web element in an Web page
    + WebContentArea: Class to manage a content area in a web page
    + WebSelectElement: Class to manage a 'select' web element

This encapsulation hides Selenium framework complexity, bugs, possible future changes, etc. to sub-levels making them nearly independent from it.

Notes:
1. WebDriver interface implemented by **WebBrowser** class which is specialized for each kind of supported browser: Firefox, Google Chrome, Microsoft Edge and Safari
1. WebElement interface is implemented by **WebBrowserElement** class which makes automatic recovery when the wrapped element becomes stale.