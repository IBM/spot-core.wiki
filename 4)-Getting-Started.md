
This page intends to help people to set up SPOT execution and development environment.

# Setup a brand new workspace

## Eclipse
If you're using Eclipse IDE to develop with Java this page describes how to setup a brand new workspace and load SPOT Core projects.
Following steps describe setup for an Eclipse 2020-12 version but it would be similar with any other Eclipse version since Oxygen 3a...


### Connect your workspace to the repository
To load framework sources, you'll need to connect to current Git repository  https://github.com/IBM/spot-core where the code is managed:
+ Open Git perspective
+ Clone the repository using the `Clone with SSH` link got from Code button on Code tab
  + Open the `Clone Git Repository` dialog by clicking on the `Clone a Git Repository...` button
  + Paste the repository copied link (_git@github.com:IBM/spot-core.git_) in the `URI` field of `Clone Git Repository` dialog
  + Click on `Next`
  + Keep all or only branches you want to have in your local git repository
  + Click on `Next`
  + Enter your destination directory (might be default or a specific folder where you want to put your cloned repositories, e.g. D:\SPOT\git\spot-core)
  + Click on `Finish`
       
### Import Projects
Now that you're connected to the repository, you just have to import projects into your workspace.<br>
For that, in the Git perspective, you need to follow instructions below.<br>
Please note that using Working Sets is not required but strongly recommended to have a better synthetic view and categorization of all SPOT projects.

#### root project
The root project is interesting to have access to files which are not part of Java project as documentation. It also holds the general pom.xml allowing the compilation (and potentially build) of all projects in one shot.
To import it you'll need to:
1. Click on `Import projects...` item which opens the `Imports Projects from File System or Archives` dialog.
1. Deselect All projects
1. Select only `spot-core` project
1. Click `Finish `

#### maven projects
These are all Maven Java projects defined for the core of SPOT. It has one project for the core itself and two additional projects for a sample of the framework usage.
To import them you'll need to:
1. Click on `Import projects... `
1. In `Working Sets` section
   1. Click `New` to create a new Working Set to group all the spot page objects together
   1. Select the Working Set type `Java` and click `Next`
   1. Enter the Working Set Name `spot-core` (for example)
   1. Click `Finish`
1. Click `Finish` to close the Import dialog

Notes:
* After the import, if you switch to Java perspective, you should not have any compiler error. SPOT code is ready to read and use...
* If you want to use Working Sets, in `Package Explorer`, click on the `View Menu` icon (the one with 3 bullets) and select `Top Level Elements > Working Sets`.
  The `Configure Working Sets` dialog should be automatically opened, then select all working sets and click Finish



## IntelliJ
If you're using IntelliJ IDE to develop with Java this paragraph describes how to load SPOT projects.

_**To Be Done...**_


# Run a SPOT scenario

## Setup
Before being able to run any scenario you need to install the browser and its driver with which you plan to run it and the corresponding driver.

Here are links to get drivers for all supported browsers:
- chrome: https://googlechromelabs.github.io/chrome-for-testing/
- firefox: https://github.com/mozilla/geckodriver/releases/tag/v0.33.0
- edge: https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/

Note that if you want to test with a specific ESR version of firefox (typically different from the latest one), you can find them on the following download site:
https://ftp.mozilla.org/pub/firefox/releases/. But be aware that SPOT is now only supporting Firefox version using Geckodriver which means only for Firefox 60 ESR versions or later. 


Then you need to tell spot where the driver or executable for your browser is located.
For that:
1. Go to `spot-samples-scenarios` root project 
2. Expand to `params > browsers` folder
3. Depending on the browser you want to test, modify the `browserPath` property with the path on your local machine installation in the corresponding browser properties file. If you're using firefox, modify also the `webdriver.gecko.driver` property with the geckodriver path on your local machine installation.

## Eclipse
We strongly advise to use a predefined launch configuration which exists for your scenario.
As an example, if you want to run the **Sample Tools QA** scenario (`SampleToolsQaScenario` class) using Chrome browser, it might be possible to use the existing **SampleToolsQaScenario (chrome)** launch configuration.


## IntelliJ
_**To Be Done...**_


## Command line
Similarly as scenarios would be executed in build pipelines, it's possible to run scenario from a command line.
Using same **Sample Tools QA** scenario here are steps to perform such run:
1. Open a command or terminal window
1. Set necessary home environment variables `JAVA_HOME` and `MAVEN_HOME` to match your local installation
1. Update the properties file, located in `spot-samples-scenarios\params > browsers` folder, depending on the browser you want to target to match your local installation
1. Change directory to scenario project root (for the example: `<PATH of your spot git repo>/spot-core/spot-samples-scenarios`)
1. Execute following Maven command: `mvn test -Dbrowser=chrome -Dscenario_identifier=SampleToolsQa`
