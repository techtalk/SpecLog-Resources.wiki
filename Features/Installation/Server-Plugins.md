The SpecLog server provides an extensible plug-in infrastructure to connect with other systems
and to allow configuring individual per-repository services.

Currently the following plugins are available

* Git Gherkin Synchronization (SpecLog.GitPlugin)  
* [[Html Export|Html-Export]] (SpecLog.HtmlExport)  
* [[JIRA Workitem Synchronization|Synchronization-Workitems-JIRA]] (SpecLog.JiraPlugin)  
* Filesystem Gherkin Synchronization (TechTalk.FileSystem)  
* [[TFS 2010 Gherkin and Workitem Synchronization|Synchronization-Workitems-TFS]] (TechTalk.TFS2010)  
* [[TFS 2012 Gherkin and Workitem Synchronization|Synchronization-Workitems-TFS|]] (TechTalk.TFS2012)

###Configuring plugins

Plugins are configured per repository, as they are running as a separate instance for each repository.

To configure plugins:

* Select "Manage repositories" from the main menu: [[/Screenshots/ManageRepositoriesCommand.png]]  
* Select "Configure plugins" for the repository you want to configure a plugin for:  
[[/Screenshots/ManageRepositoriesConfigurePlugins.png]]  

* Select "Configure" for the type of plugin you want to configure:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationHtml.png]]  