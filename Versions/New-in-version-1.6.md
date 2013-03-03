Version 1.6.8 , released on 27th of February 2013
***

New features:

* Improved support for creating [[Story Maps|Story-Map]]
* [[Cloned Repositories|Clone-Repository]] can be [[re-published as new repositories|Publish-Repository]] on the server again.
* Editor for [[configuring card-templates|customize-card-templates]].
* [[High contrast mode|Navigator-Tool-Widget#wiki-HighContrast]] and acceptance criteria font size ([[/ScreenShots/AcceptanceCriteriaResizeIcon.png|alt=Acceptance criteria resize icon]]) is now kept, even when the client restarts (saved in repository file).
* Several bug fixes related to TFS synchronization.
* Bug fixes related for export workspace to XPS ([[/ScreenShots/MainMenuExportWorkspaceToXps.png]])


**Database schema changed:**
This release requires the server database schema to be upgraded. Please refer to the [[upgrading the server section|Upgrade-Installation]] for further details.  
Please note that you need to upgrade server and client: version 1.6 clients are NOT able to connect to version 1.5 servers and vice-versa.  

**Configuration files changed**:
The configuration files of the server have been restructured with this release.
If you want to migrate configurations from previous server releases, please review the structure of the new config files.

**Upgrading from older releases than v1.5**: 
Please review all release notes from [[previous releases|Previous-Versions]]!