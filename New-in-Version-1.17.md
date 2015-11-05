**Note:** This page refers to an unreleased version of SpecLog.
***

##New features

* [[Merge repositories|merging repositories]] by importing one repository into another

##Bugfixes and small improvements

* Fixed logging of JIRA error messages
* Exception when trying to delete a shared repository on the server with Gherkin scenario statistics in the database
* Exception if the time tacking field in JIRA is not present
* Exception when creating new issues in JIRA if back synchronisation is enabled

##Upgrading the server and client

This release requires the server database schema to be upgraded. Please refer to the [[section on upgrading the server|Upgrade-Installation]] for further details. However there is no need to upgrade the clients, as only the server's database schema has been changed.

##Upgrading from older releases than v1.16 
Please review all release notes from [[previous releases|Previous-Versions]]!
