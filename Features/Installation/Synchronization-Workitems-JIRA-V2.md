###Synchronization Prerequisites

The following core fields are required in the JIRA template to synchronise SpecLog requirements with JIRA:

* `Summary`: Synchronised with the [[field specified as the header in the card template|Customize-Card-Templates]]
* `Description`: Synchronised with the [[fields and prefixes specified in the card template to be displayed on the card|Customize-Card-Templates]]

For example, a requirement synchronised with an issue looks like this in the JIRA client:

[[/ScreenShots/JIRAV2_Synced_WorkItem.png]]

Once a requirement in SpecLog has been synchronised with an issue in JIRA, the link is remembered and stored in the database to ensure that the same issue is not duplicated if it is modified.

### Synchronising Requirements in SpecLog with JIRA
* The field selected as the **Header** in the SpecLog requirement is transferred to the `Summary` field in JIRA
* All fields in the SpecLog requirement are formatted according to the requirement's card template and transferred to the `Description` field in JIRA
* All the requirement's acceptance criteria are also transferred to the `Description` field after the requirement fields. Acceptance criteria are delineated using separators.
* The following formatting in acceptance criteria is synchronised:
  * Bold
  * Bulleted lists

### Synchronising Issues in JIRA with SpecLog

SpecLog expects the `Description` field in JIRA to contain the following sections:

1. The requirements, which are identified based on the prefix defined in the card template in SpecLog
1. Acceptance criteria, with each acceptance criteria delineated by a separator (4 or 5 dashes on an otherwise empty line)

#### Mapping Requirements in JIRA to SpecLog Fields

Requirements in the `Description` field in JIRA are assigned to SpecLog fields based on the prefix defined in the card template in SpecLog as follows. 

1. Starting from the first line in the `Description` field, the plugin compares the beginning of each line to the prefixes defined in SpecLog. If a matching prefix is found, the data after the prefix in the `Summary` field is transferred to the corresponding field in SpecLog. Each requirement needs to be defined on a separate line.
1. If a line does not contain a prefix, it is treated as the start of the acceptance criteria section (see below).
1. If no suitable prefix is found, the entry in the `Summary` field in JIRA is entered in the requirements field defined as the header in SpecLog.

#### Transferring Acceptance Criteria from JIRA to SpecLog

**Warning**: The current release (v1.15) does not support acceptance criteria added or deleted in JIRA. Acceptance criteria must be defined in SpecLog, and only previously synchronised acceptance criteria can be edited in JIRA. Adding or deleting acceptance criteria in JIRA may cause data to be lost in SpecLog.

Acceptance criteria in the `Description` field are transferred to SpecLog as follows:
 
1. The first line following the requirements fields that is neither empty (only white space) nor a separator is treated as the start of the acceptance criteria. Separators must also be used to separate individual acceptance criteria.
The following separators are permitted:
  * 4 dashes (----)
  * 5 dashes (-----)
1. Acceptance criteria consist of two sections: the title and the body: 
  * The first line containing data is transferred to the title field in SpecLog. Empty lines (containing only white space) following a separator are ignored and not transferred to the title field.
  * All subsequent lines (including empty lines) up to the next separator are transferred to the body field.

**Note:** Acceptance criteria transferred from SpecLog to JIRA are formatted appropriately in JIRA.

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