Version 1.13.105, released on 10th of September 2014  
Version 1.13.104, released on 24th of August 2014  
Version 1.13.82, released on 4th of July 2014  
***
Note: v1.12 has not been released publicly


New features:

* [[New TFS synchronization plugin|Synchronization-Workitems-TFS#wiki-pluginVersions]]
* [[Bi-directional TFS synchronization|Synchronization-Workitems-TFS#wiki-pluginVersions]]
* [[Undo|View-Repository-Changes#wiki-Undo]] 
* Read-only access for repositories
* Publish repository as HTML on a (protected) server Url
* Search for requirements that have specific properties defined
* Advanced requirement search extended with new search options
* Option to prevent regular users from publishing new repositories on the server (raised repository security)
* Configure maximum allowed attachment size
* New Word export template for printing story cards
* Tool for troubleshooting TFS connection problems

Bugfixes and small improvements

* Unsynchronised changes are not lost when upgrading a client to a newer SpecLog release
* Formatting of acceptance criteria is now retained in Word export
* Performance improvements for cloning repositories
* Progress indicator when cloning repositories
* Ctrl-space now displays all available tags
* Change Requirement Type command is now also available in detail view
* ServerManager.exe upgrade now displays error and prevents upgrade, if license key is missing or not valid for the new release to be upgraded to
* SpecLog client does not upgrade repository file, when license is not valid with the new release anymore
* Splash screen does not stay on top of every other window anymore, while SpecLog client is starting
* Better error message when repository file cannot be created (e.g. trying to save to a readonly location)
* Better error message when attempting to re-publish the same repository on the same server
* Synchronization plugin automatically recovers from consistency errors with workitem tracking system (TFS, JIRA)
* Image attachments are saved as jpeg instead of bmp
* Warning/resize of image attachments wider than 1920px
* Allow paranthesis in requirement id
* Link to help in main menu
* Simplified installer options (no sub-options for client/server installer components)
* Fixed: default requirement Ids diverged after duplicating a requirement, causing requirement Ids to be suffixed with (2)
* Fixed: memory leak on client
* Fixed: occasionally occuring exception on client: System.ArgumentOutOfRangeException: Index was out of range. Must be non-negative and less than the size of the collection.
* Fixed: occasionally occuring exception on client: Add value to collection of type 'System.Windows.Interactivity.BehaviorCollection' threw an exception (related to Colligo installations on client)
* Fixed: remove formatting in acceptance criteria did not remove all text formatting
* Fixed: occassionally occuring synchronization errors (Could not perform synchronisation step 'UpdateChangesStep': System.InvalidOperationException: Collection was modified after the enumerator was instantiated.)
* Fixed: rarely occuring "database locked" exceptions on client and server
* Fixed: thread safety issue in RestSharp library caused error in JIRA synchronization (TechTalk.JiraRestClient.JiraClientException: Transport level error: Collection was modified; enumeration operation may not execute.)
* Fixed: Labels disappear in SpecLog when requirement has been closed in JIRA
* Fixed: Change requirement type should be also available in requirement detail view
* Fixed: Exception when newly repository file cannot be written
* Fixed: Wrong user story is opened when scrolling down a long requirement list and trying to open by clicking on user story id.
* Fixed: exception when pasting text from clipboard
* Fixed: requirement details view not updated properly after synchronizing updates from server (UI refresh problem)
* Fixed: acceptance criterion shows old value after receiving update from server (UI refresh problem)


**Upgrading server and client**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.11 clients are NOT able to connect to version 1.10 servers and vice-versa.  


**Upgrading from older releases than v1.11**:  
Please review all release notes from [[previous releases|Previous-Versions]]!