
This page provides coding guidelines we use when developing the framework.

# Compiler 
We obviously do not tolerate compiler errors but, except some rare exceptions, we do not accept compiler warnings either. For that, we use predefined compiler preferences (available for Eclipse IDE as epf file in doc folder) and any compiler error or warning using those preferences is addressed before any code review and moreover delivery. Code submitted for review with code errors or warnings is systematically rejected.

# Code
## Duplication
**Code duplication is not accepted in framework** except in some peculiar circumstances. PR with duplicated code will be rejected during their review.
 
## Maintaining API
SPOT Core public methods are considered as API as they can be used by product layers classes. Which means that, neither signature nor functionality changes on those methods is allowed. In case of necessary changes of these public methods, the process is to flag them as 'deprecated' (i.e. using the `@Deprecated` annotation and @deprecated javadoc tag). Such methods might then be removed after one major release of the framework. The comment of the @deprecated tag should mention the release in which the method was deprecated and the new API method which must be used instead (e.g. `@deprecated in 3.2.0 Use {@link #foo()} instead`).

# Writing to the console
Console writing must be very rare and should be reserved for scenario and tests start time, tests duration and tests global result (OK or KO). It is also reserved to dump stack trace in case of error allowing to find information easily when investigating tests errors.
We also dump information in the console when the framework is applying a specific workaround or an unexpected event occurs while running a scenario. <br>
By the way, when printing messages in the console, we **never** use `System.out` nor `System.err`. Instead, we use `print*` method from `ScenarioUtils` class.<br>
For debug purposes, we write in a debug log file (including all messages written in the console), using specific methods (`debugPrint*`) also implemented in `ScenarioUtils` class.

# Javadoc
All public and protected methods are listed with their javadoc title in the class javadoc. These public and protected methods all have method javadoc explaining what the method does in simple terms, giving examples if necessary. We ensure that all tags (@param, @throws and @return) are present and well explained. Param and return tags also specify whether null is a possible value or not.<br>
Public enum also have javadoc comment explaining their role. Their values are also documented.

# Methods 
We use final for function parameters in order to avoid unexpected side effect on callers.<br>
If null can be returned by a public or protected method it's clearly said in the javadoc for that method.<br>
If a method use callers that can return null they are supposed to have a guard preventing potential NPE.<br>
Methods that return lists of values are preferably returning an empty list, rather than a null. 
