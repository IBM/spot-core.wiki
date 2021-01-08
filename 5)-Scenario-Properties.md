This page describes the various properties used during a SPOT scenario execution. 

# Introduction
The setup for a scenario consists of specifying some properties that will be taken into account during scenario execution. Some properties are intrinsic to the test itself (e.g., web page open timeout, Selenium timeout, debug, etc.), others are specific to the tested applications (e.g., server URL, user registry, etc.), and others are typical to the scenario (e.g., created project name, created user name, etc.).

Following sections generally describe properties available while running a SPOT scenario separated on meaningful sections. More details on listed properties can be found in a more readable format in the [Scenario Properties Excel](https://github.com/IBM/spot-core/blob/master/doc/ScenarioProperties.xlsx).

# General 
These properties set general behavior of framework during scenario execution.
All these properties have useful default values. There's no need to specify them when running a scenario. Use them with different values only if those default does not fit your needs.

Here is the list of such properties:
- `debug`: Flag telling scenario to log debug information during its execution
- `debug.dir`: Directory where to put the debug log file
- `log.file.name`: The name of the debug log file
- `print`: Flag telling the scenario to write information in the console or not

# Properties files location
As there can be lot of properties used by a scenario, the framework offers a way to define them if several properties files with a simple mechanism to retrieve all the necessary files. Basically, SPOT needs to know the directory entry point to start to look for properties file and the list of files expected to be found from that starting directory. With these information SPOT opens all specified files to read properties they contain. Note that nested file properties might be defined inside properties files in order to reduce the number of files used in `paramFilesPath` property...

Here is the list of such properties:
- `paramFilesDir`: The root path of the directory where properties file are put
- `paramFilesPath`: The paths of the property files
- `nestedParamFilesDir`: The root path of the directory where nested properties file are put
- `nestedParamFilesPath`: The paths of the nested property files

# Timeouts
Several global timeouts are defined and used by the framework. They have common useful default values but they can be overridden if the test environment does not match them.

Here is the list of such properties:
- `timeout`: Global timeout value for any operation
- `timeoutShort`: Global timeout value for short operations
- `timeoutToOpenPage`: Global timeout value for opening operations
