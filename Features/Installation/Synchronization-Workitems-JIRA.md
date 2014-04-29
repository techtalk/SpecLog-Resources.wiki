Setup instructions for [[work item tracking synchronization |Synchronization-Workitems]] with Altassian JIRA.

The SpecLog JIRA integration allows the mapping of any SpecLog card type to exactly one issue type in JIRA. This means, no matter what number and hierarchy of requirement types you setup in SpecLog, it will be synced as issues of a single type in JIRA (e.g. Story, but you can configure any other type in JIRA as well).

The relations between requirements in SpecLog (parents, refinements) are synchronized as a link between issues in JIRA. You can use any existing link type (e.g. Relates) or you can specify a new link type (e.g. "Refinement", as suggested in the setup instructions below).

Our recommendation is to model everything down to user story in SpecLog and link it to "Story" in JIRA. Tasks and other flow related items should be created in JIRA as tasks, that are linked to Story.
Product design related items like user stories, deliverables, impacts and goals should be modeled in SpecLog. Stories are the boundary object that link product design with task and flow coordination of the team.

Learn more about the [[work item tracking synchronization in general here|Synchronization-Workitems]].

Note: that is a documentation stub that will be further refined.

###Supported JIRA Versions

The following versions are currently supported by the SpecLog workitem synchronization:

* Atlassian JIRA V5.2 or later (cloud hosted or on-premise)

The plugin uses the v2 rest API of JIRA for synchronization.

Later versions might be supported already.

###Synchronization mechanism

The synchronization requires the following core fields in the template:

* `Summary` - will be synchronized with the [[field specified as header in the card template|Customize-Card-Templates]] (only SpecLog -> JIRA)  
* `Description` - will be synchronized with the [[fields and prefixes specified in the card template to be displayed on the card|Customize-Card-Templates]] (only SpecLog -> JIRA)  
* `Original Estimate` - will be synchronized with the estimate specified for the requirement (SpecLog -> JIRA and JIRA -> SpecLog)  
* `Remaining Estimate` - will be synchronized with the estimate specified for the requirement (only SpecLog -> JIRA, updates in JIRA and NOT synchronized back to SpecLog)  
* `Labels` - will be synchronized with the tags specified for the requirement (SpecLog -> JIRA and JIRA -> SpecLog)  

For example, a requirement synchronized to an issue looks like this in the JIRA client:


[[/ScreenShots/JIRA_Synced_WorkItem.png]]


###Configuring the SpecLog->JIRA synchronization service
To configure the service:

1. Copy the service plugin assembly to the servers `/Plugins` folder (note: JIRA plugins are already there after installation)
2. Select [[/ScreenShots/ManageRepositoriesCommand.png]] and connect to the server
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]
4. Select __Configure__ for the desired plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationJIRA.png]]
5. Fill in the necessary information to allow the service to access the JIRA project:  
[[/ScreenShots/JIRASynchronizationConfiguration.png]]
6. Create the association link type in JIRA (see below)  

####Configuration parameters for the JIRA plugin (step 5):

* "Server URL": the base URL of the JIRA service
* "Project code": the JIRA Key of the project (project page: Summary, Description - Key)
* "Issue type": the type of the issue, SpecLog requirements should be synchronized to (e.g. `Story`, which exists already in JIRA)
* "Link type": association link type (use any existing link type, e.g. `Relates`, or see below how a new type `Refinement` can be created for the project)
* "User name": the user name and password, which the plugin will use to connect to JIRA. Read the notes below regarding required permissions.
* "Update interval": interval in minutes, which the plugin uses for synchronizing changes back from JIRA into SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* "User name": the synchronizing user (needs to have `jira-developers` membership for the project)

####Creating the association link type in JIRA (step 6):
[[Requirement relations in SpecLog|Requirement#wiki-Relations]] (parents, refinements) are synchronized as issue links to JIRA. You can either use an existing JIRA link type (e.g. `Relates'), or
create a new JIRA link type in JIRA, as described below:

1. Log in as admin, and open "JIRA Administration - System"  
[[/ScreenShots/JIRA_LTC_01_Administration_System.png]]
2. Under "General Configuration/Issue Features" select "Issue Linking"  
[[/ScreenShots/JIRA_LTC_02_GeneralConfiguration_IssueFeatures_IssueLinking.png]]
3. Add a new Link type with Name=`Refinement`, Outward Link Description=`refined by`, Inward Link Description=`is based on`  
[[/ScreenShots/JIRA_LTC_03_AddNewLinkType.png]]

###Required permissions for synchronizing with JIRA
The user configured for the plugin to perform synchronization with JIRA should have `jira-developers` membership for the project.