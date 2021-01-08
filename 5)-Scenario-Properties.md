This page describes the various properties used during a SPOT scenario execution. 

# Introduction
The setup for a scenario consists of specifying some properties that will be taken into account during scenario execution.  Some properties are intrinsic to the test itself (e.g., web page open timeout, Selenium timeout, debug, etc.), others are specific to the tested applications (e.g., server URL, user registry, etc.), and others are typical to the scenario (e.g., created project name, created user name, etc.).

Following sections describe properties available while running a SPOT scenario.

# Properties files location
As there can be lot of properties used by a scenario, the frawemork offers a simple way to define them if different properties files with a simple mechanism to retrieve all the expected files. Basically, the only thing that SPOT needs to know is first from which directory to start to look for properties file and second the list of files supposed to be found from that starting directory. With these informations SPOT will open all specified files to read properties they contain. Nested file porerties might be defined inside properties files in order to reduce the number of files in `paramFilesPath` property...

Here are the properties to use to tell SPOT where to find properties files and the list of concerned files:

| Name | Description | Values | Default | Comments |
|------|-------------|--------|---------|----------|
| paramFilesDir | The root path of the directory where properties file are put | Valid directory path<br>_(always use '/' for path separator)_ | <i>none</i>  | Can be either absolute or relative path. If a relative path is set, the root is the scenario project directory<br/>For example: `-DparamFilesDir=params` |
| paramFilesPath | The paths of the property files. | List of valid files path separated by a semi-colon. | <i>none</i>  | Each file path must be relative to the =paramFilesDir= specified directory.<br/>For example, =-DparamFilesPath=browser/firefox_v17.properties;scenario/tomcat/bvt.properties= |
| nestedParamFilesDir | The root path of the directory where nested properties file are put | Valid directory path<br>_(always use '/' for path separator)_ | <i>none</i> | Can be either absolute or relative path. If a relative path is set, then it's relative to the properties file directory from where this property is defined |
| nestedParamFilesPath | The paths of the nested property files. | List of valid files path separated by a semi-colon. | <i>none</i>  | Each file path must be relative to the =nestedParamFilesDir= specified directory.<br/>For example: `-DnestedParamFilesPath=spot.properties` |
|      |             |        |         |          |
