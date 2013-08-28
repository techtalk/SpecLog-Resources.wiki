Version 1.9.55, released on 28th of August 2013  
Version 1.9.50, released on 20th of August 2013  
***

New features:

* [[Export requirements as Html periodically from the server|Html-Export#wiki-PeriodicExport]]
* [[Gherkin export to Html|Html-Export#wiki-ScenarioOutlinePreview]] with scenario outline preview
* [[Integration with Microsoft Team Foundation Service|Synchronization-Workitems-TFS#wiki-TFSService]] (http://tfs.visualstudio.com/)
* Plugin shows correct status when starting up

Bugfixes and changes

* Prevent images being pasted into acceptance criteria body (which caused corruption of formatting when reopening the repository)
* Server and client now using .NET framework 4.0
* Synchronizer start time is now also logged in plugin warning messages
* Added [[server operation recommendations documentation|Server-Operations]]
* Html export fixed to work with 1024x768 resolution
* Upgrade for repositories with requirements which have no refinement type defined fixed
* JIRA synchronized tickets are moved to closed state when deleted in SpecLog (instead of deleting them in JIRA)
* Support for linking Gherkin files from Git-Tfs repositories (http://tfs.visualstudio.com/)

**Database schema changed:**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.9 clients are NOT able to connect to version 1.8 servers and vice-versa.  

**Upgrading from older releases than v1.8**: 
Please review all release notes from [[previous releases|Previous-Versions]]!