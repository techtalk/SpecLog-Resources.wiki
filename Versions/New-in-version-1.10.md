Version 1.10.48, released on 3rd of October 2013  
Version 1.10.45, released on 12th of September 2013  
***

New features:

* Tool widgets can be [[sticked to screen borders and corners|Tool-Widget#wiki-Stick]]
* Cards snap to grid when being [[arranged on workspace|Requirement#wiki-MappingOnWorkspace]]
* Additional list of [[all requirements in hierarchical view of requirements tool widget|Requirements-Tool-Widget#wiki-HierarchicalDisplay]]
* [[HTML export]] lists requirements also in hierarchical tree (or flat list)
* HTML export allows [[direct linking of individual requirements|Html-Export#wiki-DiretcLinking]]
* Servers known by the client from installed user tokens are [[listed in the connection dialog|Connect-To-Shared-Repository]]
* Improved synchronization performance: clients and plugins can now synchronize multiple commands at once to the server
* More explicit notification for clients when there is a synchronization error
* Documentation for source control and work-item synchronization plugin infrastructure

Bugfixes and small improvements

* [[Tool widgets are disabled automatically|Tool-Widget#wiki-OpenClose]] when not required in the current view context
* [[Search|Query-Expressions]] now also works for Umlauts and other diacritics
* Noise words are not filtered in [[search|Query-Expressions]] anymore
* Scroll up/down buttons for [[requirement list|Search-List]]
* Requirements can have [[longer Ids|Requirement#wiki-RequirementIdAndType]]
* Relations between requirements are now always drawn behind cards  
* Fixed TFS plugin authentication issues  
* Better logging for failed plugins commands  


**Upgrading server and client**
This version does not require an update of the database schema.
Clients using version version 1.10 can also access servers running version 1.9 and vice-versa.
However, we strongly recommend also to upgrade the server to version 1.10 to take advantage of the improved synchronization mechanisms provided with this release.

**Upgrading from older releases than v1.9**: 
Please review all release notes from [[previous releases|Previous-Versions]]!