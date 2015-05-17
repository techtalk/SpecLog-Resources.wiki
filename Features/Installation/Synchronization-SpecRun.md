SpecLog can collect test execution statistics from a <a href="http://www.specrun.com">SpecRun server</a> using the SpecRun plugin. These statistics can then be displayed in the [[Speclog client|Gherkin-stats-plugin]]

### Plugin Configuration

To configure the plugin:

1. Ensure that the plugin is located in the `/Plugins` folder on the server.  
**Note:** Plugins are automatically installed here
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
