SpecLog requirements can be synchronized with a work item tracking system through a [[SpecLog server|Server-Installation-Overview]].

### Supported work item tracking systems

The following work-item tracking systems are currently supported:

* Microsoft Team Foundation Server 2010, 2012 and 2013 (or later)
* Microsoft Visual Studio Online (Team Foundation Services, visualstudio.com)
* Atlassian JIRA 5.2 (or later)

Please <a href="http://www.speclog.net/discuss">contact us</a> if you require support for different templates or work item tracking systems.

### Setting up work item tracking synchronization service

The work item tracking synchronization service is executed as a plug-in for the SpecLog server, and has to be configured for each repository individually.

The setup procedure for the service depends on the type of work item tracking system used:

* [[Setup instructions for Microsoft Team Foundation Server|Synchronization-Workitems-TFS]]
* [[Setup instructions for Atlassian JIRA|Synchronization-Workitems-JIRA]]

### Enable synchronization for specific requirement types

You need to enable synchronization for each individual requirement type using the `<SynchronisedTo/>` in the [[card template configuration of the repository|Customize-Card-Templates#wiki-Synchronization]].

<a id="ReSyncWorkItems"></a>
### Re-synchronize all existing requirements to work items

SpecLog is only synchronizing requirements from the repository to the work item tracking system, when they are updated in SpecLog. If the associated work item exists already, it will be updated.
Otherwise the workitem will be created.

Additionally, you can force SpecLog to re-synchronize all existing repository requirements to the configured work item system.

This can be useful when:

* You already have a shared repository and configure work item synchronization after having added already some requirements.
* You are [[publishing|publish-repository]] a [[stand-alone repository]] to a [[shared repository]] (where you can setup work item synchronization only after publishing).

Select "Synchronize Requirements" from the plugin menu in the "Configure plugins" dialog of the repository.

<a id="Mechanism"></a>
###Workitem synchronization mechanism

Workitem synchronization currently provides the following mechanims:

* Forward synchronization from SpecLog to the work item tracking system: 
	* requirements:
		* title, 
		* actor, goal, value, 
		* tags, 
		* acceptance criteria with attachments, 
		* estimates, 
		* parent/refinements and relations
* Backward synchronization from the work item tracking system to SpecLog: 
	* estimates and tags (JIRA)
	* requirement estimates only (TFS V1)  
	* updates to requirements created initially in SpecLog (TFS V2)
	* automatically create requirements from new TFS work items (TFS V2 with `Create requirements from new TFS Work Items` enabled) 

The plugin works like yet another SpecLog client that connects to the shared repository. Updates received from the server are forwarded to the configured work item tracking system as updates.
The plugin might combine individual updates before forwarding them to work item tracking systems, in order to shorten the change history (this depends on the individual plugin implementation).
Changes to work items, that are supported by the backward synchronization mechanism, are forwarded as updates to the SpecLog server. Forward and backward synchronization are performed in a configured interval.  

Each configured plugin instance (a seperate plugin instance for each repository that has synchronization enabled) hosts it's own repository file, like any other SpecLog client.
The repository file is stored by default in `%ProgramData%\TechTalk\SpecLog\Plugins` (the location can be changed in `SpecLog.Server.exe.config`).

Work items linked to SpecLog requirements are tracked with a special speclog:// identifier of the requirement.  