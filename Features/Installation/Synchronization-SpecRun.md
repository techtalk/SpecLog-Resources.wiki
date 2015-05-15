SpecLog can be configured to gather test execution statistics from a <a href="http://www.specrun.com">SpecRun server</a>.

The execution statistics can be displayed by the [[Speclog client|Gherkin-stats-plugin]]

### Configuring the SpecLog server for retrieving Gherkin execution statistics from SpecRun

To configure the plugin:

1. The plugin assemblies need to be located in the SpecLog server's `/Plugins` folder.  
**Note:** the plugins automatically installed here
2. Select __Manage repositories__ from the menu and connect to the SpecLog server.
3. Select __Configure plugins__ for the repository you want to synchronize work items with:  
[[/ScreenShots/ManageRepositoriesConfigurePlugins.png]]  
4. Select __Configure__ for the plugin you want to configure from the menu on the right:  
[[/ScreenShots/ManageRepositoriesPluginConfigurationSpecRun.png]]  
5. Enter the necessary information to allow the service to access the SpecRun server:  
[[/ScreenShots/SpecRunSynchronizationConfiguration.png]]  

####Configuration parameters for the SpecRun plugin (step 5):

* **SpecRun Server URL**: the base URL of the SpecRun service
* **Project ID (guid)**: the value of the `projectId` attribute of the `Settings` element in the `srprofile` file which identifies the project in the SpecRun server [[/ScreenShots/SpecRunProjectId.png]]  
* **Update interval**: interval in minutes, how often the plugin should poll the SpecRun server for updates.
