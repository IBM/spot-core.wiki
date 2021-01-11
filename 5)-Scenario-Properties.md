This page describes the various properties used during a SPOT scenario execution. 

# Introduction
The setup for a scenario consists of specifying some properties that will be taken into account during scenario execution. Some properties are intrinsic to the test itself (e.g., web page open timeout, Selenium timeout, debug, etc.), others are specific to the tested applications (e.g., server URL, user registry, etc.), and others are typical to the scenario (e.g., created project name, created user name, etc.).

# Description
Following sections generally describe properties available while running a SPOT scenario separated on meaningful sections. More details on listed properties can be found in a more readable format in the [Scenario Properties Excel](https://github.com/IBM/spot-core/raw/master/doc/ScenarioProperties.xlsx).

## General 
These properties set general behavior of framework during scenario execution.
All these properties have useful default values. There's no need to specify them when running a scenario. Use them with different values only if those default does not fit your needs.

Here is the list of these properties:
- `debug`: Flag telling scenario to log debug information during its execution
- `debug.dir`: Directory where to put the debug log file
- `log.file.name`: The name of the debug log file
- `print`: Flag telling the scenario to write information in the console or not

## Properties files location
As there can be lot of properties used by a scenario, the framework offers a way to define them in several properties files with a simple mechanism to retrieve all the necessary files. Basically, SPOT needs to know the directory entry point to start to look for properties files and the list of files expected to be found from that starting directory. With these information SPOT opens all specified files to read properties they contain.<br>
Nested properties files might be defined inside properties files in order to reduce the number of files used in `paramFilesPath` property.

Here is the list of these properties:
- `paramFilesDir`: The root path of the directory where properties file are put
- `paramFilesPath`: The paths of the property files
- `nestedParamFilesDir`: The root path of the directory where nested properties file are put
- `nestedParamFilesPath`: The paths of the nested property files
- `duplicationMode`: Defined the way the framework handle duplicated properties definition

## Timeouts
Several global timeouts are defined and used by the framework. They have common useful default values but they can be overridden if the test environment does not match them.

Here is the list of these properties:
- `timeout`: Global timeout value for any operation
- `timeoutShort`: Global timeout value for short operations
- `timeoutToOpenPage`: Global timeout value for opening operations

## Browser
Several properties are used to define browser that will be used for the scenario execution and also control its behavior (windows size, selenium snapshots location).

Here is the list of these properties:
- `browserKind`: The kind of browser use to run the scenario.
- `browserPath`: The path to find the browser executable.
- `browserProfile`: The path for the profile to be used.
- `windowSize`: Specify the size of the window when opening the browser.
- `selenium.snapshots.dir`: The directory path where snapshots (info, warning and error) will be put during the scenario execution.

## Execution
Finally there are also properties to control the scenario execution behavior. Controlling this execution allows quick restart and makes the investigation and debugging of failures quite easy to manage.

Here is the list of these properties:
- `firstStep`: Step from which the scenario run will start
- `lastStep`: Step at which the scenario run will finish
- `steps`: List of steps to run
- `firstTest`: Test of the first step from which the scenario run will start
- `lastTest`: Test of the first step at which the scenario run will finish
- `tests`: List of tests to run for the first executed step
- `stopOnFailure`: Flag telling the scenario to stop as soon as a test failure occurs
- `stopOnException`: Flag telling the scenario to stop as soon as an exception occurs in a test
- `data.creation.behavior`: Possible strategies while encountering existing data during creation operation

# Using/Changing the Properties

If an argument value needs to be changed from the default, that can be done either by adding this argument value in a specific properties file and make the launch configuration pointing to this file using the **paramFilePath** argument (e.g. `-DparamFilePath=params/scenario/bvt.properties`) or by adding this new argument value directly in the launch configuration (e.g. `-DfirstTest=3`).

If an argument is present both in an arguments file and in the launch configuration, it is the value defined in the launch configuration that will be used. So, launch configuration takes precedence over properties files.
