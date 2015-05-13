###Synchronization mechanism

The synchronisation requires the following core fields in the template:

* TDB

For example, a requirement synchronized to an issue looks like this in the JIRA client:


[[/ScreenShots/JIRAV2_Synced_WorkItem.png]]


###Configuring the SpecLog->JIRA synchronization service
To configure the service:

1. Copy the service plugin assembly to the server's `/Plugins` folder (note: JIRA plugins are already there after installation).
2. Select [[/ScreenShots/ManageRepositoriesCommand.png]] and connect to the server.
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]
4. Select __Configure__ for the plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationJIRAV2.png]]
5. Enter the necessary information to allow the service to access the JIRA project:  
[[/ScreenShots/JIRAV2SynchronizationConfiguration.png]]

####Configuration parameters for the JIRA plugin (step 5):

* **Server URL**: the base URL of the JIRA service
* "Project code": the JIRA Key of the project (project page: Summary, Description - Key)
* **Issue type**: the type of the issue, SpecLog requirements should be synchronized to (e.g. `Story`, which exists already in JIRA)
* **User name**: the user name and password, which the plugin will use to connect to JIRA. Read the notes below regarding required permissions.
* **Update interval**: interval in minutes, which the plugin uses for synchronizing changes back from JIRA into SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* **User name**: the synchronizing user (needs to have `jira-developers` membership for the project)
* **Enable back-synchronization from JIRA**: If enabled, the plugin tries to synchronize back changes to linked issues from JIRA to SpecLog.
	* **Create requirements from new JIRA Work Items**: If enabled, the plugin creates new requirements in SpecLog for each issue (using the above specified **Issue type**) created in JIRA
		* **Card template for created requirements**: The requirement type used by the plugin to create requirements from new issues in JIRA.
		The default setting is `UserStory`, meaning that a new User Story is created in SpecLog for each issue created in JIRA. Enter the ID of the requirement type (e.g. `UserStory`). You can look up the ID in the repository's [[card templates|Customize-Card-Templates]]. Note that if you change the template's ID in the repository, you need to update the value here as well.


###Required permissions for synchronising with JIRA
The user used by the plugin to perform the synchronisation with JIRA should have `jira-developers` membership for the project.
