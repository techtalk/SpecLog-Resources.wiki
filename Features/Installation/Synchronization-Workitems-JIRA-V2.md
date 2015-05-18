###Synchronization mechanism

Synchronisation requires the following core fields in the JIRA template:

* `Summary`: Synchronised with the [[field specified as the header in the card template|Customize-Card-Templates]]
* `Description`: Synchronised with the [[fields and prefixes specified in the card template to be displayed on the card|Customize-Card-Templates]]

For example, a requirement synchronized to an issue looks like this in the JIRA client:


[[/ScreenShots/JIRAV2_Synced_WorkItem.png]]

### How the information will be synced:

###SpecLog -> JIRA
* The field selected as the **Header** in the SpecLog requirement is transferred to the `Summary` field in JIRA
* All fields in the SpecLog requirement are formatted according to the requirement's card template and transferred to the `Description` field in JIRA
* All the requirement's acceptance criteria are also transferred to the `Description` field after the requirement fields
* The following formatting in acceptance criteria is synchronised:
  * Bold
  * Bulleted lists

###JIRA -> SpecLog

* The values transferred to the requirement fields in SpecLog are taken from the `Description` field in JIRA if the description is formatted according to the card template in SpecLog
* If the data in the `Description` field is not in a recognised format, the `Summary` of the JIRA issue is entered in the field selected as the header in SpecLog
* Issues in the `Description` field that cannot be mapped to a requirements field are added to SpecLog as a single acceptance criterion

####Acceptance Criteria

**Warning**: In the current release (v1.15) it is not supported to create and delete AC directly in JIRA. Only the modification of the already synced AC is allowed. Creating or deleting AC on the JIRA side could lead to data loss in SpecLog.   
 
The plugin parses the `Description` field in JIRA to determine the acceptance criteria. The first non-empty line following the requirements fields that is not a separator is treated as the start of the acceptance criteria. Use separators to separate individual acceptance criteria.
The following separators are permitted:
  * 4 dashes (----)
  * 5 dashes (-----)

The following formatting in acceptance criteria is transferred to SpecLog:
  * Bold

###Configuring the SpecLog->JIRA synchronization service
To configure the service:

1. Copy the service plugin assembly to the server's `/Plugins` folder (note: JIRA plugins are already there after installation).
2. Select **Manage repositories** from the menu and connect to the server.
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]
4. Select __Configure__ for the plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationJIRAV2.png]]
5. Enter the necessary information to allow the service to access the JIRA project:  
[[/ScreenShots/JIRAV2SynchronizationConfiguration.png]]
  * **Server URL**: the base URL of the JIRA service
  * **Project code**: the JIRA Key of the project (project page: Summary, Description - Key)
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