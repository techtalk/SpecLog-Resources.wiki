Version 1.6.22, released on 12th of March 2013  
Version 1.6.19, released on 7th of March 2013  
Version 1.6.15, released on 6th of March 2013  
Version 1.6.11, released on 4th of March 2013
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
The configuration files have been restructured with this release.
To migrate from previous server releases, please discard your old config files, and insert your settings into the new config files
installed with this release:

* `SpecLog.Server.exe.config`: [[Server database connection string|Server-Setup#wiki-ServerServiceDBConnection]]
* `SpecLog.Server.exe.config`: [[Server service port and SSL settings|Server-Setup#wiki-ServerServiceSettings]]
* `SpecLog.UserManager.exe.config`: set the `SpeclogServerUrl` key with the speclog server service URL and port
* `SpecLog.AccessManager.exe.config`: set the `SpeclogServerUrl` key with the speclog server service URL and port
* `SpecLog.ServerManager.exe.config`: no settings have to be configured in this file anymore

**Upgrading from older releases than v1.5**: 
Please review all release notes from [[previous releases|Previous-Versions]]!