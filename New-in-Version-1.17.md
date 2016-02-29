Version 1.17.5 released on 6th of November 2015  
Version 1.17.6 released on 20th of November 2015  
Version 1.17.15 released on 11th of February 2016  
Version 1.17.19 released on 29th February 2016  
***

##New features

* [[Merge repositories|merging repositories]] by importing one repository into another
* Improved logging of merge conflicts and failed commands

##Improvements
* Various performance improvements
* Various synchronisation improvements
* Display associated tags when hovering mouse over a requirement card
* Renamed menu items in acceptance criteria for clarity

##Bugfixes

* Fixed various synchronisation failed errors
* Fixed logging of JIRA error messages
* Fixed exception when trying to delete a shared repository on the server with Gherkin scenario statistics in the database
* Fixed Exception if the time tacking field in JIRA is not present
* Fixed exception when creating new issues in JIRA if back synchronisation is enabled
* Fixed null reference exception when dragging tabs
* HTML is now navigable in Chrome
* Fixed bug with server not logging to Windows event log
* Fixed CannotUpgradeException when multiple clients attempt to connect to the same repository
* Fixed SearchIndexError when opening large repositories
* Fixed TFS repeated updates of the same changes in work items


##Upgrading the Server and Client
Both the client and server components have been updated in 1.17. This release requires the server database schema to be upgraded. Please refer to the section on [[upgrading SpecLog|Upgrade-Installation]] for further details.

##Upgrading from older releases than v1.16 
Please review all release notes from [[previous releases|Previous-Versions]]!
