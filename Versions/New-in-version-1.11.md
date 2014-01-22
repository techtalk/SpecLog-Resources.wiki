Version 1.11.72, released on 3rd of December 2013  
Version 1.11.69, released on 18th of November 2013  
Version 1.11.67, released on 15th of November 2013  
***

New features:

* [[Spell checking]] for requirements and acceptance criteria
* Display user who last modified a [[requirement or acceptance criterion|Acceptance-Criteria]]
* Review [[recent history of sent and received commands|View-Repository-Changes]] 
* [[Create copy|Requirement#wiki-RequirementIdAndType]] of existing requirement 
* Support NTLM authentication for GIT plugin (GIT hosted on TFS) 
* SpecLog [[usage statistics]] 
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
* TFS plugin authentication to TFS didn't work with the new TFS client API in some scenarios (1.11.69)
* TFS plugin impersonation didn't work with the new TFS client API in some scenarios (1.11.69)
* "Resynchronize all" on TFS didn't complete in some cases, when Gherkin files were linked to a requirement (1.11.72)
* Rare case where TFS synchronization updated an outdated requirement to TFS (1.11.72)


**Upgrading server and client**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.11 clients are NOT able to connect to version 1.10 servers and vice-versa.  


**Upgrading from older releases than v1.10**: 
Please review all release notes from [[previous releases|Previous-Versions]]!