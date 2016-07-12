_TODO: documentation_

This section covers synchronising work items with with Microsoft Team Foundation Server using SpecLog.TFSPlugin.V3. More information on work item tracking synchronisation in general can be found [[here|Synchronization-Workitems]]. Information on synchronisation with earlier versions of the plugin can be found [[here|Synchronization-Workitems-TFS]].

###Supported TFS Versions and Templates

The following TFS versions are currently supported (more recent versions may also be supported):

* Microsoft Team Foundation Server 2010, 2012 and 2013
* Microsoft Visual Studio Online (Team Foundation Services, visualstudio.com)

The following TFS templates are supported (customised templates and more recent versions may also be supported):

* **MSF for Agile Software Development v5.x** and **v6.x**
* **Microsoft Visual Studio Scrum 1.x** and **2.x**

Synchronising work items with TFS requires the following core fields in the template:

* Title
* Description
* Acceptance Criteria
* Estimate

**Warning:** Additional validation rules in custom templates can cause synchronisation errors if these rules are violated by updates synchronised from SpecLog.

You can log synchronisation errors encountered by the plugin in the SpecLog server logs (if [[logs|Server-Setup#troubleshooting-server-setup-problems]] are enabled), which can help you identify compatibility issues with customised templates.
