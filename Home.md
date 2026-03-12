## Python Software Structured Architecture Deployment
## Scope
This is simply a guide to assist a software design (Python or any other OO language), demonstrating the ability build an ecosystem from the ground up. The process can be implemented with a series of steps e.g. its unrealistic to have an ideal software system at the very start but, this demo shows the steps that would guide such a decision.

## Goal
When designed correctly a software ecosystem should scale both vertically & horizontally with minimum effort. Provided `loose coupling` is in place see [OO Tips](https://github.com/corbisra/general/wiki/Object-Oriented-Programming-%E2%80%90-Why,-What-and-How). Why Object Oriented:

 * To leverage the re-use ability and deployments encapsulated software components
 * Ability to allow hot plugins/deployment of version controlled components
 * Generate documentation from the software itself `ability to build a Runbook`

## Execution
Having one point of execution in Python/C++ speak one main() but, allowing multiple functionality. This is possible using Reflection and associated features `Introspection, Run-Time type information`. 
  - this package shows how this can be done in any language particularly python:
    - `python -m utils.src --Module "MyNewPackage" --Class "MyNewClass" -- ...optional`
    - `in C++ the Module would be a .dll with implementing an abstract Factory to inspect and instantiate the class, (Python does this much easier)`

for the above to work the new package introduced at the root folder must inherit from the common `Processor` abstract or associated base classes. 

## Extension
The Extension and creation of new packages should expose a common interface allowing the above reflection and associated prooperties of this framework to expose it.

## Structured
It encourages use of structured libraries for OO languages (.e.g. Python packages) should be created to encapsulate functionality and allow re-use via abstract interfaces
```mermaid
graph TD;
    Root-->Utils;
    Utils-->src;
    Utils-->system;
    Utils-->config;
```



##


## To Use 
1. Download to a root folder
2. from the root folder run runner_prod.bat using:
   - runner_prod.bat --Module utils.src --Class Reporting --Debug 0
