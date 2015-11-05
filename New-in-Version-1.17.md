**Note:** This page refers to an unreleased version of SpecLog.
***

##New features

* [[Merge repositories|merging repositories]] by importing one repository into another

##Bugfixes

* Fixed logging of JIRA error messages
* Exception when trying to delete a shared repository on the server with Gherkin scenario statistics in the database
* Exception if the time tacking field in JIRA is not present
* Exception when creating new issues in JIRA if back synchronisation is enabled

##Upgrading the server and client

This release does not require the server database schema to be upgraded. Please refer to the section on [[upgrading SpecLog|Upgrade-Installation]] for further details. Note that you do not need to perform steps 7-9 of the server upgrade (upgrading the database) when upgrading from SpecLog 1.16.

##Upgrading from older releases than v1.16 
Please review all release notes from [[previous releases|Previous-Versions]]!
