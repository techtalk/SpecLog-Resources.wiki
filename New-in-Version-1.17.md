Version 1.17.5 released on 6th of November 2015  
Version 1.17.6 released on 20th of November 2015
***

##New features

* [[Merge repositories|merging repositories]] by importing one repository into another
* Improved logging of merge conflicts

##Bugfixes

* Fixed logging of JIRA error messages
* Exception when trying to delete a shared repository on the server with Gherkin scenario statistics in the database
* Exception if the time tacking field in JIRA is not present
* Exception when creating new issues in JIRA if back synchronisation is enabled

##Upgrading the Server and Client
Both the client and server components have been updated in 1.17. This release requires the server database schema to be upgraded. Please refer to the section on [[upgrading SpecLog|Upgrade-Installation]] for further details.

##Upgrading from older releases than v1.16 
Please review all release notes from [[previous releases|Previous-Versions]]!
