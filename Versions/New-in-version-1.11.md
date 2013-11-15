Version 1.11.67, released on 15th of November 2013  
***

New features:

* Spell checking (US399)
* Display user who last modified a requirement or acceptance criterion (US610)
* Review recent history of sent and received commands (US585)
* Create copy of existing requirement (US611)
* Support NTLM authentication for GIT plugin (GIT hosted on TFS) (US627)
* SpecLog usage statistics (US617)
* Unified [[TFS plugins, support for TFS2013|Synchronization-Workitems-TFS]]
* [[Customizable synchronization schedule|Synchronization-Workitems-TFS#wiki-SyncSchedule]] for the TFS plugin
* Example for [[building your own SpecLog plugin|Custom-Plugins]]
* Auto complete in Html search

Bugfixes and small improvements

* Entering long actor/goal/value/title into SpecLog caused plugin to not sync this requirement to TFS anymore, if they were synced to the work item title. Long strings are now truncated before being synced to TFS workitem title.
* Git assemblies were deployed into the wrong directory in order for the plugin to work
* List of known servers is offered when connecting from client to shared repository
* Serveral bug fixes in JIRA integration plugin
* Several improvements in robustness of synchronization
* Several improvements in responsiveness of user interface


**Upgrading server and client**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.11 clients are NOT able to connect to version 1.10 servers and vice-versa.  

**Upgrading from older releases than v1.10**: 
Please review all release notes from [[previous releases|Previous-Versions]]!