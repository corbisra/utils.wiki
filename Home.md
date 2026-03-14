## Object Oriented Software Guidelines & Deployment -- using Python
## Scope
This is simply a guide to assist a software design or refactoring (Python or any other OO language), demonstrating the ability to build an ecosystem from the ground up and or, refactor an existing system. This can be implemented with a series of steps e.g. its unrealistic to have an ideal software system at the very start but, this demo shows the steps that would guide such a decision.

## Goal
When designed correctly a software ecosystem should scale both vertically & horizontally with minimum effort. Provided `loose coupling` is in place see [OO Tips](https://github.com/corbisra/general/wiki/Object-Oriented-Programming-%E2%80%90-Why,-What-and-How). Why Object Oriented:

 * To leverage the ability to re-use components and, deployment of well tested encapsulated components
 * Ability to allow hot plugins/deployment of version controlled components
 * Generate documentation from the software itself `ability to build a Runbook`
 * ...

## Execution
Having one point of execution in Python/C++ speak `one main()` in parallel, supporting multiple functionality. This is possible using Reflection and associated features `Introspection, Run-Time type information`. 
  - this package shows how this can be done in any language particularly python:
    - `python -m utils.src --Module "MyNewPackage" --Class "MyNewClass" -- ...optional`
    - in C++ the `--Module` would be a `.dll` that implements an abstract Factory to inspect and instantiate the class

For the above to work the new package introduced at the root folder must inherit from the common `Processor` abstract or associated base classes; `Reporting, Transformation, Calculation`. The Main Module will run the root class components of work .e.g. `initialise(), process(), finalise()`
  - As a generalisation typically a software system will
    - `initialise()` either get data, or ensure state is ready prior to execution
    - `process()` perform the task this can also be done using a `pool of threads`
    - `finalise()` cross check everything ran ok and or save down
  - The package can then be built as a wheel and deployed with pip
    - this way functionality across Transformational, Reporting and other components can be version, tested and deployed using a CI/CD pipeline
  - `tip: not everything in Python has to be built as a wheel` this can be done in baby steps
    - when refactoring it may be too much to take-on immediate packaging deployment 
       - with this library and code `it is not necessary to build wheels` play with it and see how this is the goal behind this software (it enforces the package structure but no wheel deployments necessary)
## Extension
The Extension and creation of new packages should expose a common interface allowing the above reflection and associated properties of this framework to expose it. 

Additional this demo also demonstrates the usage of a common config using `json` that not only directs the ENVIROMENT;`PROD,DEV` etc but also can drive the runtime config of specific components, (objects).

## Structured
It encourages use of structured libraries for OO languages (.e.g. Python packages) should be created to encapsulate functionality and allow re-use via abstract interfaces
```mermaid   
    classDiagram
    main *--> Processor
    main *--> LoggingUtils
    main *--> SystemUtils
    Processor <|-- Reporting
    Processor <|-- Transformation
    Processor <|-- Calculation
    Reporting <|-- BuildRunbook
    class Processor{
       +initialise()
       +process()
       +finalise()
    }
```

the build run book feature is executed from the command line:
  - `python -m utils.src --Module "BuildRunbook" --Packages "MyNewPackage,MyLatestPackage"`

this will then produce a list of all classes and extract the __docs__ for associated documentation

### General Utlities
Contained herein is also an example of the `LoggingUtils` and `SystemUtils` for logging and config respectively. These classes are implemented as `Singletons`. This ensures that only one log exists for the entire process and the log format is consistent respecting the standard `INFO,DEBUG,CRITICAL,WARNING` log entries which can be processed offline for stats and process checks.

```mermaid   
    classDiagram
    Reporting --> LoggingUtils
    Transformation --> LoggingUtils
    Calculation --> LoggingUtils
    BuildRunbook --> LoggingUtils
    BuildRunbook --> SystemUtils
```

## To Use 
1. Download to a root folder
2. from the root folder run `runner_prod.bat` using:
   - `runner_prod.bat --Module utils.src --Class Reporting --Debug 0`
3. To add your own package:
   - in the root folder create the folder and name it the package you want
   - inside that folder add the respective __init__.py file and classes inheriting from the abstract classes mentioned above
