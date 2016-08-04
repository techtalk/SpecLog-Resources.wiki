*This page is a work in progress and relates to a feature that has not yet been released!*

This section covers synchronising work items with with Microsoft Team Foundation Server using SpecLog.TFSPlugin.V3. More information on work item tracking synchronisation in general can be found [[here|Synchronization-Workitems]]. Information on synchronisation with earlier (legacy) versions of the TFS plugin can be found [[here|Synchronization-Workitems-TFS]].

<table>
<tr>
<td>
[[ScreenShots/warning.png]] <b>WARNING</b><br>
If you have previously synchronised a repository with an earlier version of the TFS synchronisation plugin (V1 or V2), you should first [[migrate your repositories|Migrating-to-SpecLog.TFSPlugin.V3-from-Earlier-Plugin-Versions]] before enabling the V3 plugin and synchronising these repositories with TFS. If you do not migrate your repository, all requirements in your repository will be treated as new requirements, and will be added to TFS, resulting in duplicate work items.<br><br>
If you want to map diffferent SpecLog requirement types to different TFS work item types (previously not supported), ensure that you set up the corresponding [[card mappings|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#configuring-card-mappings]] <b>before</b> synchronising. Once a requirement has been synchronised with TFS, the work item type in TFS can no longer be changed, even if you change the target work item type in the card mapping.<br><br>

<b>Once you have migrated to V3, you should not revert to an earlier plugin version, as this can cause issues with the synchronisation of existing items!</b><br><br>
Please also refer to the [[known limitations|SpecLog.TFSPlugin.V3#limitations]] before upgrading, as the current version of the plugin has a few minor limitations compared to previous versions.
</td>
</tr>
</table>

This topic consists of the following sections:  
[[Supported TFS Versions and Templates|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#supported-tfs-versions-and-templates]]  
[[Migrating from Previous Plugin versions|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#migrating-from-previous-plugin-versions]]  
[[Configuring the SpecLog Server Plugin|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#configuring-the-speclog-server-plugin]]  
[[Synchronisation|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#synchronisation]]  
[[Known Limitations|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#limitations]]  
[[Log Entries|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#log-entries]]  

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

#Migrating from Previous Plugin Versions
If you have previously synchronised a repository with an earlier version of the TFS synchronisation plugin (V1 or V2), you should first migrate your repositories before enabling V3 of the new plugin and synchronising these repositories with TFS. Details on migrating to V3 of the plugin can be found [[here|Migrating-to-SpecLog.TFSPlugin.V3-from-Earlier-Plugin-Versions]].

#Configuring the SpecLog Server Plugin

**Attention:** If you are using Visual Studio Online, you need to [[enable alternate credentials|Visual-Studio-Online-Settings-for-TFS-Synchronisation]] for your Visual Studio online account before configuring the plugin.


To configure the plugin:

1. The plugin assemblies must be located in the SpecLog server's `/Plugins` folder.  
  **Note:** the plugins are automatically installed here unless you unselected them during installation.
1. Start the SpecLog client, select **Manage repositories** from the menu and connect to your SpecLog server.
1. Select **Configure plugins** for the repository you want to synchronise work items with:  
  [[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]  
1. Select **Configure** for the plugin you want to configure from the menu on the right:  
  [[/ScreenShots/Server_plugin_config.png]]  
1. The plugins settings are displayed:  
  [[/ScreenShots/TFSPlugin-V3-Settings.png]]  
Configuring the plugin depends on whether you are using TFS on-premise or Visual Studio Online (TFS server, visualstudio.com).

##On-premise settings
* **TFS URL**: Name of the TFS collection where the project is hosted (the default collection name in TFS is: `https://<YourTFSServerName>/tfs/DefaultCollection`)
* **Project**: Name of the project in TFS
* **TFS User**: Click on the **Change** button to enter the TFS user name and password used by the plugin to connect to TFS. See the notes [[below|SpecLog.TFSPlugin.V3#required-permissions-for-synchronising-with-tfs]] for information on the permissions required by this user.
* **Enable Impersonation**: If enabled, the plugin tries to map the SpecLog user to a matching TFS user when synchronising updates. If a matching user is found, changes made in TFS are attributed to this user (with the exception of deletions).
* **Polling interval**: The interval in minutes used by the plugin to synchronise changes between TFS and SpecLog (in both directions).
* **Enable back-synchronisation from TFS**: Enable this option to synchronise changes made in TFS to linked work items back to SpecLog.
* **Polled area paths**: Enter the TFS paths to poll for changes here (comma separated). You need to specify the full area path (e.g. `SpecLog.Dev.VSScrum\Demo`).  
  **Note:** If you move a work item in TFS to a path not specified here, the requirements is no longer synchronised in either direction.
* **New card mapping**: Select the desired template from the drop-down list and click on **Add** to define a new [[card mapping|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#configuring-card-mappings]]

##Visual Studio Online Settings  

* **TFS URL**: The name of the VSTS account subscription (this should be: `https://<YourAccountName>.visualstudio.com` 
* **Project**: The name of the team project, as created under this account
* **TFS User**:  Click on the **Change** button to enter the TFS user name and password used by the plugin to connect to TFS:  
	* **User name**: The user name that VSTS alternate authentication is enabled for (this is usually an email address, e.g. `test.user999@outlook.com`)
	* **Domain**: Leave this field empty
	* **Password**: The password you specified in the alternate credentials
	* **Confirm password**: Enter the password here a second time to confirm it
* **Enable Impersonation**: This option is not supported in VSTS
* **Polling interval**: The interval in minutes used by the plugin to synchronise changes between TFS and SpecLog (in both directions).
* **Enable back-synchronisation from TFS**: Enable this option to synchronise changes made in TFS to linked work items back to SpecLog.
* **Polled area paths**: Enter the TFS paths to poll for changes here (comma separated). You need to specify the full area path (e.g. `SpecLog.Dev.VSScrum\Demo`).  
* **New card mapping**: Select the desired template from the drop-down list and click on **Add** to define a new [[card mapping|https://github.com/techtalk/SpecLog-Resources/wiki/SpecLog.TFSPlugin.V3#configuring-card-mappings]]

###Changing the TFS Project or URL
If you move an existing project to a new URL or change the project name, you can simply update the entries in the plugin's configuration, and the synchronisation will continue to work.

If you add a new (blank) TFS project to replace the old project, use the migration tool to remove the existing synchronisation data from the SpecLog database before synchronising with the new project.

<a id="Impersonation"></a>
##Impersonation for TFS Users  
**Note:** Impersonation is not supported with Visual Studio Online.

If the **Enable Impersonation** option is enabled in the plugin settings, the plugin attempts to map the SpecLog user who modified a requirement to a matching TFS user. If a matching user is found, the change is synchronised with TFS using that user. The email address [[of the user account|Server-Access-Management]] on the SpecLog server (e.g. `MyName@MyCompany.com`) is taken as the basis. Based on this email address, SpecLog searches for a matching TFS user in the following order:

1. A TFS user with a matching __Active Directory Domain User Email Address__ (note that the __Preferred Email Adress__ entered for the user in TFS is currently ignored)
1. A TFS user with an __Active Directory Domain User Name__ that matches the name in the email address (e.g. `MyName@MyCompany.com` corresponds to the domain user `MyName`)
1. TFS user and domain name: the Active Directory Domain User Name of the TFS user with the domain name. (E.g. `MyName@MyCompany.com` is matched to the domain account `MyCompany\MyName`)

If no matching TFS user can be found the plugin synchronises the updates without impersonation.

**Note:** Deletions performed in SpecLog cannot be attributed to a user even when impersonation is active.

##Configuring Card Mappings##
You can map card templates (e.g. user stories, user activities) to specific TFS work item types (e.g. product backlog item, feature).

To add a new card mapping:  

1. Select the template you are using from the drop-down list.
1. Click on the **Add** button. A new section is added to the configuration with some fields pre-filled:  
  [[/ScreenShots/V3-card-mapping.png]] 
1. Configure the mapping:  
  * **Card template ID**: Enter the ID of the card template. You can view the card's ID in the [[XML view|https://github.com/techtalk/SpecLog-Resources/wiki/Customize-Card-Templates#xml-elements]] of the card template. To view the XML, select **Edit card templates** from the **New Requirement** widget's menu, and switch to the **XML editor** tab.
  **Note:** If you subsequently change the card's ID in the template, you will need to update this setting as well.
  * **Work item type**: Name of the work item type in TFS that the card should be mapped to.  
    **Note:** If you edit the target work item type after synchronising requirements with TFS, previously synchronised requirements will retain their original work item type. The new target work item type is only applied to new (i.e. previously unsynchronised) requirements.
  * **Area path**: The area the work item should be added to in TFS for requirements defined in SpecLog.  
  **Note:** This path should be one of the paths entered under **Polled area paths**. If you enter a path that is not entered under **Polled area paths**, no synchronisation will take place.  
  If you change this path after previously synchronising requirements, previously synchronised requirements will retain their original area path, and changes made in SpecLog will continue to be synchronised at that location. However, any changes made **in TFS** can no longer be synchronised with SpecLog, as SpecLog will no longer poll this area path for updates. In this case, you can manually change the area path in TFS to allow these work items to synchronise.
  * **Acceptance criterion field**: The name of the TFS field used to store acceptance criteria for this card type.
  * **Description field**: The name of the TFS field used to store the description.
  * **Create requirement from new TFS Work Item**: If you enable this option and **Enable back-synchronisation from TFS** is enabled, new requirements are added to SpecLog for each work item added to TFS.

##Changes to Card Template after Synchronisation
If you update a card template (e.g. add a new field), the changes are not immediately synchronised with TFS. Changes are only communicated once you make a change to the contents (e.g. entering data in the new field).

You should not make changes of this type in TFS; apply the changes to the card template in SpecLog and synchronise with TFS to update the TFS work items. If make changes to a TFS work item that would require changes to the card template in SpecLog, the contents of the TFS work item can no longer by synchronised and the contents of the TFS card will instead be added to the SpecLog requirements as acceptance criteria.

#Synchronisation

##Required Permissions for Synchronising with TFS
The TFS user assigned to the plugin is used to synchronise data with TFS, and requires the following permissions (group memberships) in TFS:

* Member of the `tfs service accounts` group
* In order to impersonate other users (so that the correct user name appears in the history), the account requires the `Make requests on behalf of others` permission (granted by default to users in the `tfs service accounts` group)
* An access level (e.g. "Basic") that allows access to the Code area in order to link feature files

If you are experiencing problems relating to permissions, we recommend first verifying whether you can access the TFS project with your user account. If so, enter your account details in the plugin's settings and test the synchronisation. Provided you can access the TFS project, the synchornisation service should also be able to synchronise requirements from SpecLog to TFS using your account (although impersonation may not work).

##Resolving Synchronisation Conflicts
If conflicting changes are made in both SpecLog and TFS, the changes in SpecLog take precedence, and those made in TFS are discarded. There is no merge function.

<a id="SyncSchedule"></a>
##Synchronisation Schedule

Since SpecLog continuously saves user input as update commands (implicit save), and TFS requires changes to a work item to be saved explicitly, the synchronisation plugin synchronises batches of changes in SpecLog with TFS at regular intervals.

Changing this interval affects how quickly changes in SpecLog are synchronised with TFS, as well as the size of the work items' update history (shorter update intervals mean a longer history).

You can configure the synchronisation schedule in the [[PluginSynchronizationSettings|Server-Plugins-SyncSchedule]] section of `SpecLog.server.exe.config`.

##Tags
Tags are added to the `Tags` section in TFS. if back-synchronistaion is enabled, tags modified in TFS are also updated in SpecLog. If tags are modified for the same requirement in both TFS and SpecLog in the same synchronisation interval, the changes made in SpecLog are retained and those made in TFS are ignored.

**Warning:** Do not edit the order of the tags after synchronising, as this can cause issues when subsequently synchronising.

**Note:** If a SpecLog requirements contains duplicate tags, i.e. the same tag has been assigned more than once, the tag is only displayed once in TFS.

##Fields
Fields in requirements in SpecLog (i.e. header, goal, title, actor) are transferred to TFS as follows:

* The field defined as the **Header** in the [[requirement card template|Customize-Card-Templates]] is synchronised with the `Title` field in TFS.
* All fields in the requirement card are synchronised with the `Description` field in TFS, including any field prefixes.

##Acceptance Criteria
Acceptance criteria and attachments are written to the **Acceptance Criteria** field in TFS, and attachments are also listed on the **Attachments** tab.  
**Note:** You can only delete attachments in SpecLog. If you delete an attachment in TFS but keep the attachment in SpecLog, the attachment will be restored in TFS the next time the requirement is synchronised.

Reordering acceptance criteria in SpecLog does not count as a change and thus will not trigger the synchronisation with TFS. You need to make a manual change to the content to force synchronisation in this case.

**Warning:** Do not edit acceptance criteria in TFS! Changes made to acceptance criteria in TFS cannot be synchronised with SpecLog even if back-synchronisation is enabled. Changes made in TFS will be overwritten by the contents in your SpecLog repository.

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