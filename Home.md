## Python Software Structured Architecture Deployment
## Scope
This is simply a guide to assist a software design (Python or any other OO language) demonstrating the ability build an ecosystem from the ground up. The process can be implemented with a series of steps e.g. its unrealistic to have an ideal system at the very start but in this demo shows the steps that would guide such a decision.

## Goal
When designed correctly a software ecosystem should scale both vertically & horizontally with minimum effort. Provided the loose coupling is in place see [OO Tips](https://github.com/corbisra/general/wiki/Object-Oriented-Programming-%E2%80%90-Why,-What-and-How)

 * Object Oriented to leverage the re-use ability and deployments encapsulated software components
 * Ability to allow hot plugins/deployment of version controlled components
 * Generate document from the software design contains from the inception the ability to build a Runbook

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
