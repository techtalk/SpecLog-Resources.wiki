This section covers setting up work item synchronisation with Altassian JIRA. More information on synchronising work items in general is available [[here|Synchronization-Workitems]].

SpecLog's JIRA integration allows any SpecLog card type to be mapped to exactly one issue type in JIRA. This means, no matter what number and hierarchy of requirement types you setup in SpecLog, it will be synced as issues of a single type in JIRA (e.g. Story, but you can configure any other type in JIRA as well).

The relationships between requirements in SpecLog (parents, refinements) are synchronized as a link between issues in JIRA. You can use any existing link type (e.g. Relates) or you can specify a new link type (e.g. "Refinement", as suggested in the setup instructions below).

Our recommendation is to model everything down to user story in SpecLog and link it to a "Story" in JIRA. Tasks and other flow related items should be created in JIRA as tasks that are linked to the story.
Items related to product design, such as user stories, deliverables, impacts and goals should be modelled in SpecLog. Stories are the boundary object that link product design with task and flow coordination of the team.

More information on synchronising with work item tracking systems in general can be found [[here|Synchronization-Workitems]].

**Note:** that is a documentation stub that will be further refined.

###Supported JIRA Versions

The following versions are currently supported by the SpecLog's work item synchronization:

* Atlassian JIRA V5.2 or later (cloud hosted or on-premise)

The plugin uses the version 2 of JIRA's REST API for synchronization. Later versions might be supported already.

###Synchronization mechanism

The synchronisation requires the following core fields in the template:

* `Summary`: Synchronised with the [[field specified as the header in the card template|Customize-Card-Templates]] (only SpecLog -> JIRA)  
* `Description`: Synchronised with the [[fields and prefixes specified in the card template to be displayed on the card|Customize-Card-Templates]] (only SpecLog -> JIRA)  
* `Original Estimate`: Synchronised with the estimate specified for the requirement (SpecLog -> JIRA and JIRA -> SpecLog)  
* `Remaining Estimate`: Synchronised with the estimate specified for the requirement (only SpecLog -> JIRA, updates in JIRA are NOT synchronised back to SpecLog)  
* `Labels`: Synchronised with the tags specified for the requirement (SpecLog -> JIRA and JIRA -> SpecLog)  

For example, a requirement synchronized to an issue looks like this in the JIRA client:


[[/ScreenShots/JIRA_Synced_WorkItem.png]]


###Configuring the SpecLog->JIRA synchronization service
To configure the service:

1. Copy the service plugin assembly to the server's `/Plugins` folder (note: JIRA plugins are already there after installation).
2. Select [[/ScreenShots/ManageRepositoriesCommand.png]] and connect to the server.
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]
4. Select __Configure__ for the plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationJIRA.png]]
5. Enter the necessary information to allow the service to access the JIRA project:  
[[/ScreenShots/JIRASynchronizationConfiguration.png]]
6. Create the association link type in JIRA (see below).

####Configuration parameters for the JIRA plugin (step 5):

* "Server URL": the base URL of the JIRA service
* "Project code": the JIRA Key of the project (project page: Summary, Description - Key)
* "Issue type": the type of the issue, SpecLog requirements should be synchronized to (e.g. `Story`, which exists already in JIRA)
* "Link type": association link type (use any existing link type, e.g. `Relates`, or see below how a new type `Refinement` can be created for the project)
* "User name": the user name and password, which the plugin will use to connect to JIRA. Read the notes below regarding required permissions.
* "Update interval": interval in minutes, which the plugin uses for synchronizing changes back from JIRA into SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* "User name": the synchronizing user (needs to have `jira-developers` membership for the project)

####Creating the association link type in JIRA (step 6):
[[Requirement relationhips in SpecLog|Requirement#wiki-Relations]] (parents, refinements) are synchronised as issue links in JIRA. You can either use an existing JIRA link type (e.g. `Relates'), or create a new JIRA link type in JIRA, as follows:

1. Log in as admin, and open "JIRA Administration - System".
[[/ScreenShots/JIRA_LTC_01_Administration_System.png]]
2. Under "General Configuration/Issue Features" select "Issue Linking".
[[/ScreenShots/JIRA_LTC_02_GeneralConfiguration_IssueFeatures_IssueLinking.png]]
3. Add a new Link type with Name=`Refinement`, Outward Link Description=`refined by`, Inward Link Description=`is based on`
[[/ScreenShots/JIRA_LTC_03_AddNewLinkType.png]]

###Required permissions for synchronising with JIRA
The user used by the plugin to perform the synchronisation with JIRA should have `jira-developers` membership for the project.