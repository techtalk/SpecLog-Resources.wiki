_TODO: documentation_

This section covers synchronising work items with with Microsoft Team Foundation Server using SpecLog.TFSPlugin.V3. More information on work item tracking synchronisation in general can be found [[here|Synchronization-Workitems]]. Information on synchronisation with earlier versions of the plugin can be found [[here|Synchronization-Workitems-TFS]].

###Supported TFS Versions and Templates

The following TFS versions are currently supported (more recent versions may also be supported):

* Microsoft Team Foundation Server 2010, 2012 and 2013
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

You can log synchronisation errors encountered by the plugin in the SpecLog server logs (if [[logs|Server-Setup#troubleshooting-server-setup-problems]] are enabled), which can help you identify compatibility issues with customised templates.

###Configuring the SpecLog server plugin

To configure the plugin:

1. The plugin assemblies must be located in the SpecLog server's `/Plugins` folder.  
**Note:** the plugins are automatically installed here unless you unselected them during installation.
2. Select **Manage repositories** from the menu and connect to the SpecLog server.
3. Select **Configure plugins** for the repository you want to synchronise work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]  
4. Select **Configure** for the plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfiguration.png]]  
**XXX UPDATE SCREENSHOT WITH V3 XXX**
5. The plugins settings are displayed:
[[/ScreenShots/TFSSynchronizationConfiguration.png]]  
**XXX UPDATE SCREENSHOT WITH V3 XXX**  
Configuring the plugin depends on whether you are using TFS on-premise or Visual Studio Online (TFS server, visualstudio.com).

####On-premise settings####
* **TFS URL**: Name of the TFS collection where the project is hosted (the default collection name in TFS is: `https://<YourTFSServerName>/tfs/DefaultCollection`)
* **Project**: Name of the project in TFS
* **TFS User**: Click on the **Change** button to enter the TFS user name and password used by the plugin to connect to TFS. See the notes [[below|Synchronization-Workitems-TFS#required-permissions-for-synchronizing-with-tfs]] for information on the permissions required by this user.
* **Enable Impersonation**: If enabled, the plugin tries to map the SpecLog user to a matching TFS user when synchronising updates.
* **Polling interval**: The interval in minutes used by the plugin to synchronise changes between TFS and SpecLog (in both directions).
* **Enable back-synchronisation from TFS**: Enable this option to synchronise changes made in TFS to linked work items back to SpecLog.
* **Polled area paths**: Enter the TFS paths to poll for changes here (comma separated).	
* **New card mapping**: Select the desired template from the drop-down list and click on **Add** to define a new card mapping (XXX LINK XXX)

####Visual Studio Online Settings####

Before configuring the synchronisation plugin for Visual Studio online, you need to enable alternate credentials for your Visual Studio online account:

1. Select **My profile** from the accounts control panel:  
[[/ScreenShots/TFS_Service_MyProfile.png]]
1. Select **Enable alternate credentials** on the **CREDENTIALS** tab of the profile:  
[[/ScreenShots/TFS_Service_EnableAlternateCredentialsDialog.png]]
1. Specify a password for the alternate credentials  
[[/ScreenShots/TFS_Service_SetAlternateCredentialsDialog.png]]

To configure the plugin for Visual Studio Online:

* **TFS URL**: The name of the TFS collection of your TFS account subscription (this should be: `https://<YourAccountName>.visualstudio.com/DefaultCollection` - listed under `https://tfs.visualstudio.com/en-us/account/tfs-subscriptions`)
* **Project**: The name of the team project, as created under this account
* **TFS User**:  Click on the **Change** button to enter the TFS user name and password used by the plugin to connect to TFS.  
	* **User name**: The (Live ID) user name the TFS account is registered to (this is usually an email address, e.g. `test.user999@outlook.com`)
	* **Domain**: The domain the TFS account is registered for (e.g. `Windows Live ID`)
	* **Password**: The password you specified in the alternate credentials
	* **Confirm password**: Enter the password here a second time to confirm it
* **Enable Impersonation**: If enabled, the plugin tries to map the SpecLog user to a matching TFS user when synchronising updates.
* **Polling interval**: The interval in minutes used by the plugin to synchronise changes between TFS and SpecLog (in both directions).
* **Enable back-synchronisation from TFS**: Enable this option to synchronise changes made in TFS to linked work items back to SpecLog.
* **Polled area paths**: Enter the TFS paths to poll for changes here (comma separated).	
* **New card mapping**: Select the desired template from the drop-down list and click on **Add** to define a new card mapping (XXX LINK XXX)


--------------------- Online old stuff ----
	* **Create requirements from new TFS Work Items**: If enabled, the plugin creates new requirements in SpecLog for each work item created in TFS
		* **Card template for created requirements**: The requirement type used by the plugin to create requirements from new work items in TFS. 
		The default setting is `UserStory`, meaning that a new User Story is created in SpecLog for each work item created in TFS. Enter the ID of the requirement type (e.g. `UserStory`). You can look up the ID in the repository's [[card templates|Customize-Card-Templates]]. Note that if you change the template's ID in the repository, you need to update the value here as well.       
		* **Idle time in TFS before requirement creation**: Duration in minutes that must elapse without any changes to the work item in TFS before the corresponding requirements are created in SpecLog by the plugin. The default setting is 15 minutes, which means that you need to wait 15 minutes without making any changes before work items created in TFS are visible as requirements in SpecLog.




--------
XXX MOVE THIS TO CARD MAPPING XXX
* **Project template**: The project template type configured for the project. The version number doesn't need to match exactly; choose the option that matches your template. For information on the supported templates, see [[above|Synchronization-Workitems-TFS#supported-tfs-versions-and-templates]].
* **Create requirements from new TFS Work Items**: If enabled, the plugin creates new requirements in SpecLog for each work item created in TFS
		* **Card template for created requirements**: The requirement type used by the plugin to create requirements from new work items in TFS. 
		The default setting is `UserStory`, meaning that a new User Story is created in SpecLog for each work item created in TFS. Enter the ID of the requirement type (e.g. `UserStory`). You can look up the ID in the repository's [[card templates|Customize-Card-Templates]]. Note that if you change the template's ID in the repository, you need to update the value here as well.       
		* **Idle time in TFS before requirement creation**: Duration in minutes that must elapse without any changes to the work item in TFS before the corresponding requirements are created in SpecLog by the plugin. The default setting is 15 minutes, which means that you need to wait 15 minutes without making any changes before work items created in TFS are visible as requirements in SpecLog.  
