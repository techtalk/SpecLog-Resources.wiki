Setup instructions for [[work item tracking synchronization |Synchronization-Workitems]] with Altassian JIRA.

Learn more about the [[work item tracking synchronization in general here|Synchronization-Workitems]].

Note: that is a documentation stub that will be further refined.

###Supported JIRA Versions

The following versions are currently supported by the SpecLog workitem synchronization:

* Atlassian JIRA V5.2 or later

The plugin uses the v2 rest API of JIRA for synchronization.

Later versions might be supported already. The synchronization requires the following core fields in the template: __to be defined__

###Configuring the service
To configure the service:

1. Copy the service plugin assembly to the servers `/Plugins` folder (note: JIRA plugins are already there after installation)
2. Select [[/ScreenShots/ManageRepositoriesCommand.png]] and connect to the server
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/Screenshots/ManageRepositoriesConfigurePlugins.png]]
4. Select __Configure__ for the desired plugin you want to configure from the menu on the right:  
[[/Screenshots/ManageRepositoriesPluginConfigurationJIRA.png]]
5. Fill in the necessary information to allow the service to access the JIRA project:  
[[/Screenshots/JIRASynchronizationConfiguration.png]]
6. Create the association link type in JIRA (see below)  

####JIRA configuration parameters (step 5):

* "Server URL": the base URL of the JIRA service
* "Project code": the JIRA Key of the project (project page: Summary, Description - Key)
* "Issue type": the type of the issue, SpecLog requirements should be synchronized to (`Story` exists by default)
* "Link type": association link type (there is no fitting link type by default, see below how a new type `Refinement` can be created for the project)
* "User name": the user name and password, which the plugin will use to connect to JIRA. Read the notes below regarding required permissions.
* "Update interval": interval in minutes, which the plugin uses for synchronizing changes back from JIRA into SpecLog. See [[Workitem Synchronization Mechanism|Synchronization-Workitems#wiki-Mechanism]] for further details.
* "User name": the synchronizing user (needs to have `jira-developers` membership for the project)


####Creating the association link type in JIRA (step 6)
You need to create a new association link type in JIRA, in order to allow SpecLog synchronizing the associations between requirements to JIRA.
The following example assumes that the association link type has been configured with the name `Refinement` in the plugin configuration dialog.

Log in as admin, open [Administration]
  -> System (menu item)  
    -> Issue Features (submenu item)  
        -> Issue Linking (tab)  
        "Add New Link Type"  
        Name: Refinement  
        Out: refined by  
        In: is based on  



###Required permissions for synchronizing with JIRA
The user configured for the plugin to perform synchronization with JIRA should have `jira-developers` membership for the project.