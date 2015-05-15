###Synchronization mechanism

Synchronisation requires the following core fields in the template:

* `Summary`: Synchronised with the [[field specified as the header in the card template|Customize-Card-Templates]]
* `Description`: Synchronised with the [[fields and prefixes specified in the card template to be displayed on the card|Customize-Card-Templates]]

For example, a requirement synchronized to an issue looks like this in the JIRA client:


[[/ScreenShots/JIRAV2_Synced_WorkItem.png]]

### How the information will be synced:

###SpecLog -> JIRA
  * The field selected as the **Header** in the SpecLog requirement is transferred to the `Summary` field in JIRA
  * All fields in the SpecLog requirement are formatted according to the requirement's card template and transferred to the `Description` field in JIRA
  * All the requirement's acceptance criteria are also transferred to the `Description` field after the requirement fields
  * The following formatting in in acceptance criteria is synchronised:
    * Bold
    * Bulleted lists

###JIRA -> SpecLog

 * The JIRA plugin parses out the values of requirement fields from the `Description` field when the description is in a recognizable format (the format defined by the card template in SpecLog)
 * The JIRA plugin uses JIRA issue `Summary` for the requirement header field when the `Description` is not in a recognizable format
 * The JIRA plugin synchronizes the value of the `Description` field of the unrecognizable issues to SpecLog as a single acceptance criterion
 * Acceptance criteria formatting
  * Valid separators of acceptance criteria in JIRA (those syntactical elements which could separate 2 different ACs in the `Description` text)
    * 4 dashes (----)
    * 5 dashes (-----)
  * Valid separators between the requirement details and the AC list
    * The first line which is not empty or not a valid AC separator is the first line of AC part of the JIRA description  
    * an empty lines separator
    * multiple empty lines
    * a valid AC separator is also a valid separator here
    * empty lines followed by a valid AC separator
  * Synced formatting options in acceptance criteria
    * Bold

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
