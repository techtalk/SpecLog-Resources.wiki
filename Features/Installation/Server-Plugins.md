The SpecLog server provides an extensible plug-in infrastructure for connecting with other systems
and configuring individual per-repository services.

The following plugins are currently available:

* [[Git Gherkin Synchronization|Synchronization Gherkin Git]] (SpecLog.GitPlugin)  
* [[Html Export|Html-Export]] (SpecLog.HtmlExport)  
* [[JIRA Workitem Synchronization|Synchronization-Workitems-JIRA]] (SpecLog.JiraPlugin)  
* Filesystem Gherkin Synchronization (TechTalk.FileSystem)  
* [[TFS 2010 Gherkin and Workitem Synchronization|Synchronization-Workitems-TFS]] (TechTalk.TFS2010)  
* [[TFS 2012 Gherkin and Workitem Synchronization|Synchronization-Workitems-TFS|]] (TechTalk.TFS2012)

<table>
<tr>
<td>
[[https://raw.githubusercontent.com/wiki/techtalk/SpecLog-Resources/ScreenShots/warning.png]] <b>WARNING</b><br>
The Gherkin synchronisation with TFS is only supported by V1 and V2 of the TFS synchronisation plugin. V3 does not currently support synchronising Gherkin with TFS.
</td>
</tr>
</table>

### Configuring plugins

Plugins are configured per repository, as they run as a separate instance for each repository.

To configure plugins:

* Select **Manage repositories** from the main menu
* Select **Configure plugins** for the repository whose plugins you want to configure:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]  

* Select **Configure** for the plugin you want to configure:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationHtml.png]]  

**Note:** If the status of a plugin is displayed as "Suspended", it indicates that the plugin is starting up.