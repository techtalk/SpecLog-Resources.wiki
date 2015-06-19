Version 1.15.16, released on June 19th 2015  
Version 1.15.3, released on May 21st 2015
***


New features:

* Improvements to the [[JIRA synchronization plugin (SpecLog.JiraPlugin.V2)|Synchronization-Workitems-JIRA#different-jira-synchronization-plugins]] include the ability to synchronise changes made in JIRA with Speclog and to create SpecLog requirements from issues originally created in JIRA
* View [[SpecRun test execution statistics|Synchronization-SpecRun]] from SpecLog 

Bugfixes and small improvements

* Improved stability of the client
* The connected server's URL is displayed in synchronisation tooltips and error messages when hovering over the synchronisation button
* Improved logging for TFS plugins
* Fixed exception when trying to save a local repository to a network share with UNC path
* Improvement: New help icon in the requirements tool widget opens the query syntax documentation
* Improvement: The name of the current tab is displayed in the title bar
* Fixed: search not working properly after changing repository language
* Fixed: search not working properly after upgrading from v1.14 -> v1.15
* Fixed: exception when trying to save local repository file to a UNC path
* Fixed: upgrading a server with a long command history causes time-out
* Fixed: tags on example groups are rendered wrong for linked Gherkin files
* Fixed: exporting to a locked XPS file throws exception
* Improvement: comma is not addded after selecting an existing actor
* Improvement: busy indicator while deleting a repository on the server is in progress
* Improvement: busy indicator while trying to connect to a given SpecLog server URL

**Upgrading the server and client**
This release requires the server database schema to be upgraded. Please refer to the [[section on upgrading the server|Upgrade-Installation]] for further details.  
You need to upgrade both the server and client; version 1.14 clients **CANNOT** connect to version 1.15 servers and vice versa.  

**Upgrading from older releases than v1.14**:  
Please review all release notes from [[previous releases|Previous-Versions]]!
