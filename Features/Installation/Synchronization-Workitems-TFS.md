Setup instructions for [[work item tracking synchronization |Synchronization-Workitems]] with Microsoft Team Foundation Server.

Learn more about the [[work item tracking synchronization in general here|Synchronization-Workitems]].

###Supported TFS versions and templates

The following TFS versions are currently supported by the SpecLog workitem synchronization:

* Microsoft Team Foundation Server 2010, 2012 and 2013 (or later)
* Microsoft Visual Studio Online (Team Foundation Services, visualstudio.com)

The following TFS templates are supported:

* __MSF for Agile Software Development v5.x__ or newer
* __Microsoft Visual Studio Scrum 1.x__ or newer


Later versions might be supported already, as well as customized templates. The TFS synchronization requires the following core fields in the template:

* Title
* Description
* Acceptance Criteria
* Estimate

Additional validation rules in custom templates can cause errors in the synchronization, when these rules are violated by updates synchronized from SpecLog.

When synchronization errors are encountered, the plugin could log these errors to the SpecLog server logs (if you enable the [[logging|Server-Setup#troubleshooting-server-setup-problems]]), which usually helps to identify compatibility issues with a customized template.

<a id="pluginVersions"></a>
###Different TFS synchronization plugins

SpecLog provides two different plugins for synchronizing with TFS:  

* "SpecLog.TFSPlugin.V2": This plugin is recommended to be used for TFS synchronization in general. It provides bi-directional synchronization (also supports creation of SpecLog requirements from newly created TFS work items) and cumulates multiple SpecLog updates into single TFS workitem updates.
* "SpecLog.TFSPlugin.V1": This plugin is provided for backwards compatibility with previous SpecLog releases. It provides uni-directional synchronization (SpecLog to TFS) for requirements and back synchronization of estimates (TFS to SpecLog). Also, SpecLog updates are only cumulated into single TFS workitem updates when they occur 


###Configuring the SpecLog server plugin



To configure the plugin:

1. The plugin assemblies need to be located in the SpecLog server's `/Plugins` folder (note: the plugins are already there after installation, unless you deselected them during installation)
2. Select [[/ScreenShots/ManageRepositoriesCommand.png]] and connect to the SpecLog server
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]  
4. Select __Configure__ for the desired plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfiguration.png]]  
5. Fill in the necessary information to allow the service to access the TFS project:  
[[/ScreenShots/TFSSynchronizationConfiguration.png]]  

####Configuration parameters (step 5) when using TFS on-premise:

The following parameters have to be set in step 5:

* **TFS URL**: name of the TFS collection where the project is hosted (the default collection name in TFS is: `https://YourTFSServerName/tfs/DefaultCollection`)
* **Project**: name of the project in TFS
* **Project template**: the project template type configured for the project. The version number doesn't need to match exactly, read above notes about supported templates.
* **TFS User**: the TFS user name and password, which the plugin will use to connect to TFS. Read the notes below regarding required permissions.
* **Enable Impersonation**: if enabled, the plugin tries to map the SpecLog user to an according TFS user, when synchronizing updates
* **TFS polling interval** (only in `SpecLog.TFSPlugin.V1`): interval in minutes, which the plugin uses for synchronizing changes back from TFS into SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Polling interval** (only in `SpecLog.TFSPlugin.V2`): interval in minutes, which the plugin uses for synchronizing changes between TFS and SpecLog in both directions. If the back-synchronization from TFS is disabled then this setting is equivalent to the "TFS polling interval" setting of V1. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Enable back-synchronization from TFS** (only in `SpecLog.TFSPlugin.V2`): if enabled, the plugin tries to synchronize back the changes of the linked work items from TFS to SpecLog.
	* **Create requirements from new TFS Work Items**: if enabled, the plugin will create new requirements in SpecLog for every work item created in TFS
		* **Card template for created requirements**: the requirement type which the plugin will use when creating requirements from new work items in TFS. 
		The default setting is `UserStory` which means that a new User Story is created in SpecLog for every work item created in TFS. This setting contains the ID of the requirement type (e.g. `UserStory`) which you can check in the [[card templates|Customize-Card-Templates]] of the given repository. If the ID of the default card template is changed in the repository then the plugin configuration has to be updated accordingly.       
		* **Idle time in TFS before requirement creation**: An amount of time in minutes. This time must elapse without any changes in TFS for the work item before the plugin creates the respective requirement in SpecLog. The default setting is 15 minutes. This means if you have just created a work item in TFS, you have to wait at least 15 minutes without touching that work item in TFS to see the new requirement in SpecLog.

<a id="TFSService"></a>
####Configuration parameters (step 5) for synchronizing with Visual Studio Online (TFS server, visualstudio.com):

Both versions of the SpecLog.TFSPlugin can be also used to sync with Visual Studio online.

Before setting up synchronization, you need to enable alternate credentials for your Visual Studio online account:

1. Select "My Profile" from the accounts control panel:

[[/ScreenShots/TFS_Service_MyProfile.png]]

2. Select "Enable alternate credentials" on the "CREDENTIALS" tab of the profile:

[[/ScreenShots/TFS_Service_EnableAlternateCredentialsDialog.png]]

3. Specify a password for the alternate credentials

[[/ScreenShots/TFS_Service_SetAlternateCredentialsDialog.png]]

The following parameters have to be set in step 5 for plugin configuration:

* **TFS URL**: name of the TFS collection of your TFS account subscription (this should be: `https://YourAccountName.visualstudio.com/DefaultCollection` - listed under `https://tfs.visualstudio.com/en-us/account/tfs-subscriptions`)
* **Project**: name of the team project, as created under this account
* **Project template**: the project template type configured for the project. The version number doesn't need to match exactly, read above notes about supported templates.
* **TFS User**:
	* **Username**: the (Live-Id) user name under which the TFS account was registered (this is usually an Email address, e.g. `test.user999@outlook.com`
	* **Domain**: the domain under which the TFS account was registered for. (e.g. `Windows Live ID`)
	* **Password**: the password you have specified in the alternate credentials
* **Enable Impersonation**: if enabled, the plugin tries to map the SpecLog user to an according TFS user, when synchronizing updates
* **TFS polling interval** (only in `SpecLog.TFSPlugin.V1`): interval in minutes, which the plugin uses for synchronizing changes back from TFS into SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Polling interval** (only in `SpecLog.TFSPlugin.V2`): interval in minutes, which the plugin uses for synchronizing changes between TFS and SpecLog in both directions. If the back-synchronization from TFS is disabled then this setting is equivalent to the "TFS polling interval" setting of V1. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **Enable back-synchronization from TFS** (only in `SpecLog.TFSPlugin.V2`): if enabled, the plugin tries to synchronize back the changes of the linked work items from TFS to SpecLog.
	* **Create requirements from new TFS Work Items**: if enabled, the plugin will create new requirements in SpecLog for every work item created in TFS
		* **Card template for created requirements**: the requirement type which the plugin will use when creating requirements from new work items in TFS. 
		The default setting is `UserStory` which means that a new User Story is created in SpecLog for every work item created in TFS. This setting contains the ID of the requirement type (e.g. `UserStory`) which you can check in the [[card templates|Customize-Card-Templates]] of the given repository. If the ID of the default card template is changed in the repository then the plugin configuration has to be updated accordingly.       
		* **Idle time in TFS before requirement creation**: An amount of time in minutes. This time must elapse without any changes in TFS for the work item before the plugin creates the respective requirement in SpecLog. The default setting is 15 minutes. This means if you have just created a work item in TFS, you have to wait at least 15 minutes without touching that work item in TFS to see the new requirement in SpecLog.

###Required permissions for synchronizing with TFS
The user configured for the plugin to perform synchronization with TFS should have the following permissions (group memberships) in TFS:

* Member of the `tfs service accounts` group
* For impersonation the account should have the `Make requests on behalf of others` permission (which is granted by default to users within the `tfs service accounts` group)

In order to troubleshoot permission problems in TFS synchronization, we recommend to first test synchronization with your own TFS user account as the plugin service user:
You can first verify, that this user can access the TFS project interactively. Then the sync service should be also able to synchronize requirements from SpecLog to TFS with that user (impersonation might not work, though).




<a id="Impersonation"></a>
###Impersonation for TFS Users

When impersonation is enabled, then the plugin will try to map the SpecLog user who modified a requirement to a TFS user, when writing that modification to TFS.

The mapping of the user is derived from:

* the Email address [[registered for the user account|Server-Access-Management]] on the SpecLog server (E.g. `MyName@MyCompany.com`)


The SpecLog plugin will try to impersonate the update with a TFS user. The useris matched to the Email address in different ways, in the following order:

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