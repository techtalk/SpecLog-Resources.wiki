*This page is a work in progress and relates to a feature that has not yet been released!*

This section covers synchronising work items with with Microsoft Team Foundation Server using SpecLog.TFSPlugin.V3. More information on work item tracking synchronisation in general can be found [[here|Synchronization-Workitems]]. Information on synchronisation with earlier (legacy) versions of the TFS plugin can be found [[here|Synchronization-Workitems-TFS]].

<table>
<tr>
<td>
[[ScreenShots/warning.png]] <b>WARNING</b><br>
If you have previously synchronised a repository with an earlier version of the TFS synchronisation plugin (V1 or V2), you should first [[migrate your repositories|Migrating-to-SpecLog.TFSPlugin.V3-from-Earlier-Plugin-Versions]] before enabling the V3 plugin and synchronising these repositories with TFS. If you do not migrate your repository, all requirements in your repository will be treated as new requirements, and will be added to TFS, resulting in duplicate work items.<br><br>
If you want to map diffferent SpecLog requirement types to different TFS work item types (previously not supported), ensure that you set up the corresponding [[card mappings|https://github.com/techtalk/SpecLog-Resources/wiki/Configuring-the-SpecLog-Server-TFS-Plugin#configuring-card-mappings]] <b>before</b> synchronising. Once a requirement has been synchronised with TFS, the work item type in TFS can no longer be changed, even if you change the target work item type in the card mapping.<br><br>

<b>Once you have migrated to V3, you should not revert to an earlier plugin version, as this can cause issues with the synchronisation of existing items!</b><br><br>
Please also refer to the [[known limitations|SpecLog.TFSPlugin.V3#limitations]] before upgrading, as the current version of the plugin has a few minor limitations compared to previous versions.
</td>
</tr>
</table>

This topic consists of the following sections:  
[[Supported TFS Versions and Templates|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#supported-tfs-versions-and-templates]]  
[[Known Limitations|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#limitations]]  
[[Log Entries|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#log-entries]]  

The following topics contain relevant information on configuring synchronisation and migrating from previous versions of the synchronisation plugin:  
[[Migrating from Previous Plugin versions|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#migrating-from-previous-plugin-versions]]  
[[Configuring the SpecLog Server Plugin|Configuring-the-SpecLog-Server-TFS-Plugin]]  
[[Synchronisation|TFS-Synchronisation]]  

#Supported TFS Versions and Templates

The following TFS versions are currently supported (more recent versions may also be supported):

* Microsoft Team Foundation Server 2012, 2013 and 2015
* Microsoft Visual Studio Online (Team Foundation Services, visualstudio.com)

The following TFS templates are supported (customised templates and more recent versions may also be supported):

* **MSF for Agile Software Development v5.x** and **v6.x**
* **Microsoft Visual Studio Scrum 1.x** and **2.x**

Synchronising work items with TFS requires the following core fields in the template:

* Title
* Description
* Acceptance Criteria
* Estimate  

**Warning:** Additional validation rules in custom templates can cause synchronisation errors if these rules are violated by updates synchronised from SpecLog.

You can log synchronisation errors encountered by the plugin in the SpecLog server logs (if [[logs|Server-Setup#troubleshooting-server-setup-problems]] are enabled), which can help you identify compatibility issues with customised templates. Details on what information is included in log entries can be found [[here|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#log-entries]].

<!---
#Migrating from Previous Plugin Versions
If you have previously synchronised a repository with an earlier version of the TFS synchronisation plugin (V1 or V2), you should first migrate your repositories before enabling V3 of the new plugin and synchronising these repositories with TFS. Details on migrating to V3 of the plugin can be found [[here|Migrating-to-SpecLog.TFSPlugin.V3-from-Earlier-Plugin-Versions]].
--->

#Limitations
The following limitations exist:

* Changes to the order of acceptance criteria in SpecLog do not trigger synchronisation with TFS. You need to make a manual change to the content to force synchronisation.
* Deletions performed in SpecLog cannot be attributed to a user even if impersonation is enabled
* When using V3 of the TFS plugin, **Gherkin files stored in TFS version control cannot currently be synchronised**. If you link a Gherkin file with a requirement in this way, an error message will be displayed instead of the contents of the Gherkin file. The Gherkin synchronisation plugin will be upgrade accordingly in future. 
  **You can still link and synchronise Gherkin files in other source control systems.**

#Log Entries
The plugin outputs the following information to the log file depending on the configured [[log level|Server-Setup#troubleshooting-server-setup-problems]]:  
* `Verbose`: Detailed information for debugging and analysing (disabled by default).
* `Information`:
  * Information on when the plugin is started and stopped
  * Information on each sychronisation cycle with a summary of the actions performed
* `Warning`:
  * TFS session creation exceptions
  * Impersonation errors
  * Errors parsing work items

# Related Links
[[Migrating from Previous Plugin versions|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#migrating-from-previous-plugin-versions]]  
[[Configuring the SpecLog Server Plugin|Configuring-the-SpecLog-Server-TFS-Plugin]]  
[[Synchronisation|TFS-Synchronisation]]