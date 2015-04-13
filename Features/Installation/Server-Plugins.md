The SpecLog server provides an extensible plug-in infrastructure for connecting with other systems
and configuring individual per-repository services.

The following plugins are currently available:

* Git Gherkin Synchronization (SpecLog.GitPlugin)  
* [[Html Export|Html-Export]] (SpecLog.HtmlExport)  
* [[JIRA Workitem Synchronization|Synchronization-Workitems-JIRA]] (SpecLog.JiraPlugin)  
* Filesystem Gherkin Synchronization (TechTalk.FileSystem)  
* [[TFS 2010 Gherkin and Workitem Synchronization|Synchronization-Workitems-TFS]] (TechTalk.TFS2010)  
* [[TFS 2012 Gherkin and Workitem Synchronization|Synchronization-Workitems-TFS|]] (TechTalk.TFS2012)

###Configuring plugins

Plugins are configured per repository, as they run as a separate instance for each repository.

To configure plugins:

* Select "Manage repositories" from the main menu: [[/Screenshots/ManageRepositoriesCommand.png]]  
* Select "Configure plugins" for the repository whose plguins you want to configure:  
[[/Screenshots/ManageRepositoriesConfigurePlugins.png]]  

* Select "Configure" for the plugin you want to configure:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationHtml.png]]  