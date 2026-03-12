## Python Software Structured Architecture Deployment
## Scope
this is a guide to a base Python utility to assist in guiding a software design (Python or any other OO language) allowing not only vertical but horizontal scaling of the code base using minimum effort.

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
