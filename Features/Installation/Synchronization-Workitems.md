SpecLog requirements can be synchronized with a work item tracking system through a [[SpecLog server|Server-Installation-Overview]].

### Supported work item tracking systems

SpecLog supports synchronizing with different work item tracking systems through an extensible plug-in infrastructure.

Currently the following work-item tracking systems are supported:

* TFS 2010 - with the following templates (English): __MSF for Agile Software Development v5.0__, __Microsoft Visual Studio Scrum 1.0__ 
* TFS 2012 - with the following templates (English): __MSF for Agile Software Development v6.0__, __Microsoft Visual Studio Scrum 2.0__ 

Please <a href="http://www.speclog.net/discuss">contact us</a> if you require support for different templates or work item tracking systems.

### Setting up work item tracking synchronization service

The work item tracking synchronization service is executed as a plug-in for the SpecLog server, and has to be configured for each repository individually.

To configure the service:

1. Copy the service plugin assembly to the servers `/Plugins` folder (note: TFS2010/TFS2012 plugins are already there after installation)
2. Select [[/ScreenShots/ManageRepositoriesCommand.png]] and connect to the server
3. Select __Configure plugins__ for the repository you want to synchronize work items with:
[[/Screenshots/ManageRepositoriesConfigurePlugins.png]]
4. Select __Configure__ for the desired plugin you want to configure from the menu on the right:
[[/Screenshots/ManageRepositoriesPluginConfiguration.png]]
5. Fill in the necessary information to allow the service to access the TFS project:
[[/Screenshots/TFSSynchronizationConfiguration.png]]

### Enable synchronization for specific requirement types

You need to enable synchronization for each individual requirement type using the `<SynchronisedTo/>` in the [[card template configuration of the repository|Customize-Card-Templates#wiki-Synchronization]].
