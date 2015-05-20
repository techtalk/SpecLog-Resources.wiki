Version 1.15, not yet released, currently in private beta
***


New features:

* Improvements to the [[JIRA synchronization plugin (SpecLog.JiraPlugin.V2)|Synchronization-Workitems-JIRA#different-jira-synchronization-plugins]] include the ability to synchronise changes made in JIRA with Speclog and to create SpecLog requirements from issues originally created in JIRA
* View [[SpecRun test execution statistics|Synchronization-SpecRun]] from SpecLog 

Bugfixes and small improvements

* Improved stability of the client
* The connected server's URL is displayed in synchronisation tooltips and error messages when hovering over the synchronisation button
* Improved logging for TFS plugins
* Fixed exception when trying to save a local repository to a network share with UNC path
* Improvement: a help icon added in requirements tool widget to link to the query syntax documentation
* Improvement: the name of the currently displayed tab showed in window header

**Upgrading the server and client**
This release requires the server database schema to be upgraded. Please refer to the [[section on upgrading the server|Upgrade-Installation]] for further details.  
You need to upgrade both the server and client; version 1.14 clients **CANNOT** connect to version 1.15 servers and vice versa.  

**Upgrading from older releases than v1.14**:  
Please review all release notes from [[previous releases|Previous-Versions]]!
