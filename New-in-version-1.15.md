Version 1.15, not yet released, currently in private beta   
***


New features:

* Improvements of the [[Jira synchronization plugin (SpecLog.JiraPlugin.V2)|Synchronization-Workitems-JIRA#different-jira-synchronization-plugins]], including the ability to sync back changes made in Jira to Speclog and to create SpecLog requirements from issues originally created in Jira
* be able to see SpecRun test execution statistics without direct access to the SpecRun server from the SpecLog 

Bugfixes and small improvements

* Improved stability of the client
* Show the connected server url in tool-tip and any error message when hovering over synchronization control
* Improved logging of the TFS plugins
* Fix exception when trying to save a local repository to a network share with UNC path

**Upgrading server and client**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade both the server and client; version 1.14 clients CANNOT connect to version 1.15 servers and vice versa.  

**Upgrading from older releases than v1.14**:  
Please review all release notes from [[previous releases|Previous-Versions]]!
