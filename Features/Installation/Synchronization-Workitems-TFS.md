This section covers synchronising work items with with Microsoft Team Foundation Server. More information on work item tracking synchronization in general can be found [[here|Synchronization-Workitems]].

###Supported TFS versions and templates

The following TFS versions are currently supported (more recent versions may also be supported):

* Microsoft Team Foundation Server 2010, 2012 and 2013
* Microsoft Visual Studio Online (Team Foundation Services, visualstudio.com)

The following TFS templates are supported (customised templates and more recent versions may also be supported):

* __MSF for Agile Software Development v5.x__
* __Microsoft Visual Studio Scrum 1.x__

Synchronising work items with TFS requires the following core fields in the template:

* Title
* Description
* Acceptance Criteria
* Estimate

Additional validation rules in custom templates can cause synchronisation errors if these rules are violated by updates synchronised from SpecLog.

Synchronization errors can be logged by the plugin in the SpecLog server logs (if [[logs|Server-Setup#troubleshooting-server-setup-problems]] are enabled), which can helps identify compatibility issues with customized templates.

<a id="pluginVersions"></a>
###TFS Synchronization Plugin Versions

SpecLog provides two different plugins for synchronising work items with TFS:  

* "SpecLog.TFSPlugin.V2": This plugin is recommended for synchronisation with TFS. Synchronisation is bi-directional (including creating SpecLog requirements from new TFS work items) and collates multiple SpecLog updates into a single TFS work item update.
* "SpecLog.TFSPlugin.V1": This plugin is provided for backwards compatibility with previous SpecLog releases. It provides uni-directional synchronization (SpecLog to TFS) for requirements, and back synchronization of estimates (TFS to SpecLog). Furthermore, individual SpecLog updates are synchronised as TFS work item updates whenever they occur.


###Configuring the SpecLog server plugin

To configure the plugin:

1. The plugin assemblies need to be located in the SpecLog server's `/Plugins` folder.  
**Note:** the plugins automatically installed here unless you deselected them during installation.
2. Select __Manage repositories__ from the menu and connect to the SpecLog server.
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]  
4. Select __Configure__ for the plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfiguration.png]]  
5. Enter the necessary information to allow the service to access the TFS project:  
[[/ScreenShots/TFSSynchronizationConfiguration.png]]  


####Configuration parameters (step 5) when using TFS on-premise:

The following parameters have to be set in step 5:

* **TFS URL**: Name of the TFS collection where the project is hosted (the default collection name in TFS is: `https://<YourTFSServerName>/tfs/DefaultCollection`)
* **Project**: Name of the project in TFS
* **Project template**: The project template type configured for the project. The version number doesn't need to match exactly; choose the option that matches your template. For information on the supported templates, see [[above|Synchronization-Workitems-TFS#supported-tfs-versions-and-templates]].
* **TFS User**: The TFS user name and password, used by the plugin to connect to TFS. See the notes [[below|Synchronization-Workitems-TFS#required-permissions-for-synchronizing-with-tfs]] for information on the required permissions.
* **Enable Impersonation**: If enabled, the plugin tries to map the SpecLog user to a matching TFS user when synchronising updates
* **TFS polling interval** (SpecLog.TFSPlugin.V1 only): The interval in minutes used by the plugin to synchronizing changes back from TFS to SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Polling interval** (SpecLog.TFSPlugin.V2 only): The interval in minutes used by the plugin to synchronize changes between TFS and SpecLog in both directions. If back synchronization from TFS to SpecLog is disabled, this setting is the same as the "TFS polling interval" setting in  SpecLog.TFSPlugin.V1. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Enable back-synchronization from TFS** (SpecLog.TFSPlugin.V2 only): If enabled, the plugin tries to synchronize back changes to linked work items from TFS to SpecLog.
	* **Create requirements from new TFS Work Items**: If enabled, the plugin creates new requirements in SpecLog for each work item created in TFS
		* **Card template for created requirements**: The requirement type used by the plugin to create requirements from new work items in TFS. 
		The default setting is `UserStory`, meaning that a new User Story is created in SpecLog for each work item created in TFS. Enter the ID of the requirement type (e.g. `UserStory`). You can look up the ID in the repository's [[card templates|Customize-Card-Templates]]. Note that if you change the template's ID in the repository, you need to update the value here as well.       
		* **Idle time in TFS before requirement creation**: Duration in minutes that must elapse without any changes to the work item in TFS before the corresponding requirements are created in SpecLog by the plugin. The default setting is 15 minutes, which means that you need to wait 15 minutes without making any changes before work items created in TFS are visible as requirements in SpecLog.

<a id="TFSService"></a>
####Configuration parameters (step 5) for synchronizing with Visual Studio Online (TFS server, visualstudio.com):

Both versions of the SpecLog.TFSPlugin can be also used to synchronise with Visual Studio online.

Before configuring the synchronisation, you need to enable alternate credentials for your Visual Studio online account:

1. Select **My profile** from the accounts control panel:  
[[/ScreenShots/TFS_Service_MyProfile.png]]
1. Select **Enable alternate credentials** on the **CREDENTIALS** tab of the profile:  
[[/ScreenShots/TFS_Service_EnableAlternateCredentialsDialog.png]]
1. Specify a password for the alternate credentials  
[[/ScreenShots/TFS_Service_SetAlternateCredentialsDialog.png]]

The following parameters need to be set in step 5 above to configure the plugin:

* **TFS URL**: The name of the TFS collection of your TFS account subscription (this should be: `https://<YourAccountName>.visualstudio.com/DefaultCollection` - listed under `https://tfs.visualstudio.com/en-us/account/tfs-subscriptions`)
* **Project**: The name of the team project, as created under this account
* **Project template**: The project template type configured for the project. The version number doesn't need to match exactly; choose the option that matches your template. For information on the supported templates, see [[above|Synchronization-Workitems-TFS#supported-tfs-versions-and-templates]].
* **TFS User**:
	* **Username**: the (Live ID) user name the TFS account is registered to (this is usually an email address, e.g. `test.user999@outlook.com`)
	* **Domain**: The domain the TFS account is registered for (e.g. `Windows Live ID`)
	* **Password**: the password you specified in the alternate credentials
* **Enable Impersonation**: if enabled, the plugin tries to map the SpecLog user to an according TFS user, when synchronizing updates
* **TFS polling interval** (SpecLog.TFSPlugin.V1 only): The interval in minutes used by the plugin to synchronizing changes back from TFS to SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Polling interval** (SpecLog.TFSPlugin.V2 only): The interval in minutes used by the plugin to synchronize changes between TFS and SpecLog in both directions. If back synchronization from TFS to SpecLog is disabled, this setting is the same as the "TFS polling interval" setting in  SpecLog.TFSPlugin.V1. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Enable back-synchronization from TFS** (SpecLog.TFSPlugin.V2 only): If enabled, the plugin tries to synchronize back changes to linked work items from TFS to SpecLog.
	* **Create requirements from new TFS Work Items**: If enabled, the plugin creates new requirements in SpecLog for each work item created in TFS
		* **Card template for created requirements**: The requirement type used by the plugin to create requirements from new work items in TFS. 
		The default setting is `UserStory`, meaning that a new User Story is created in SpecLog for each work item created in TFS. Enter the ID of the requirement type (e.g. `UserStory`). You can look up the ID in the repository's [[card templates|Customize-Card-Templates]]. Note that if you change the template's ID in the repository, you need to update the value here as well.       
		* **Idle time in TFS before requirement creation**: Duration in minutes that must elapse without any changes to the work item in TFS before the corresponding requirements are created in SpecLog by the plugin. The default setting is 15 minutes, which means that you need to wait 15 minutes without making any changes before work items created in TFS are visible as requirements in SpecLog.

###Required permissions for synchronizing with TFS
The TFS user assigned to the plugin is used to synchronise data with TFS, and requires the following permissions (group memberships) in TFS:

* Member of the `tfs service accounts` group
* In order to impersonate other users (so that the correct user name appears in the history), the account requires the `Make requests on behalf of others` permission (granted by default to users in the `tfs service accounts` group)

If you are experiencing problems relating to permissions, we recommend first verifying whether you can access the TFS project with your user account. If so, enter your account details in the plugin's settings and test the synchronisation. Provided you can access the TFS project, the synchornisation service should also be able to synchronise requirements from SpecLog to TFS using your account (although impersonation may not work).




<a id="Impersonation"></a>
###Impersonation for TFS Users

When impersonation is enabled, then the plugin will try to map the SpecLog user who modified a requirement to a TFS user, when writing that modification to TFS.

The mapping of the user is derived from:

* the Email address [[registered for the user account|Server-Access-Management]] on the SpecLog server (E.g. `MyName@MyCompany.com`)


The SpecLog plugin will try to impersonate the update with a TFS user. The user is matched to the Email address in different ways, in the following order:

1. TFS user Email address: the Active Directory Domain User Email Address, that is synchronized to the TFS user (note that a __Preferred Email Adress__ configured for the user in TFS is currently not recognized, this will be supported in v1.9)
2. TFS user name: the Active Directory Domain User Name of the TFS user. (E.g. the Email `MyName@MyCompany.com` is matched to the domain account `MyName`)
3. TFS user and domain name: the Active Directory Domain User Name of the TFS user with the domain name. (E.g. `MyName@MyCompany.com` is matched to the domain account `MyCompany\MyName`)

If a TFS user cannot be matched and impersonation is enabled, the plugin will fall-back to updates without impersonation.



<a id="SyncSchedule"></a>
###Configure synchronization schedule

Since SpecLog continuously saves user input as update commands (implicit save), and TFS requires to explicitly save changes to a work item, 
the synchronization plugin needs to follow a specific schedule, after which implicitly saved SpecLog updates are written to TFS.

Modifying this schedule affects how quickly changes are synchronized from SpecLog to TFS, and also how big the update history of the work items in TFS grow (shorter update intervals yield a longer history).

The synchronization schedule can be configured with the [[PluginSynchronizationSettings|Server-Plugins-SyncSchedule]] located in `SpecLog.server.exe.config`.