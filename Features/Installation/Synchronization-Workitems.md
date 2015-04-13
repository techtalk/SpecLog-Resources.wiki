SpecLog requirements can be synchronised with a work item tracking system through a [[SpecLog server|Server-Installation-Overview]].

### Supported work item tracking systems

The following work item tracking systems are currently supported:

* Microsoft Team Foundation Server 2010, 2012 and 2013 (or later)
* Microsoft Visual Studio Online (Team Foundation Services, visualstudio.com)
* Atlassian JIRA 5.2 (or later)

Please <a href="http://www.speclog.net/discuss">contact us</a> if you require support for different templates or work item tracking systems.

### Setting up work item tracking synchronistion service

The work item tracking synchronistion service is executed as a plugin for the SpecLog server, and has to be configured individually for each repository.

The setup procedure for the service depends on the type of work item tracking system used:

* [[Setup instructions for Microsoft Team Foundation Server|Synchronization-Workitems-TFS]]
* [[Setup instructions for Atlassian JIRA|Synchronization-Workitems-JIRA]]

### Enabling synchronistion for specific requirement types

You need to enable synchronisation for each individual requirement type using the `<SynchronisedTo/>` element in the [[card template configuration of the repository|Customize-Card-Templates#wiki-Synchronization]].

<a id="ReSyncWorkItems"></a>
### Re-synchronising existing requirements to work items

SpecLog only synchronises requirements from the repository to the work item tracking system when they are updated in SpecLog. If the associated work item exists already, it will be updated, otherwise the work item is added.

You can force SpecLog to resynchronise all existing repository requirements to the configured work item system. To do so, select "Synchronize Requirements" from the plugin menu in the "Configure plugins" dialog of the repository.

This can be useful when:

* You already have a shared repository and configure work item synchronisation after having already added some requirements.
* You are [[publishing|publish-repository]] a [[stand-alone repository]] to a [[shared repository]] (where you can only set up work item synchronization after publishing).

<a id="Mechanism"></a>
###Work item synchronisation mechanisms

The plugin behaves like another SpecLog client that connects to the shared repository. Updates received from the server are forwarded to the configured work item tracking system as updates.
The plugin may combine individual updates before forwarding them to work item tracking systems, in order to shorten the change history (this depends on the individual plugin implementation).
Changes to work items supported by the backward synchronization mechanism are forwarded as updates to the SpecLog server. Forward and backward synchronization are performed in a configured interval.  

Each configured plugin instance (a seperate plugin instance for each repository that has synchronization enabled) hosts its own repository file, like any other SpecLog client.
By default, the repository file is stored in `%ProgramData%\TechTalk\SpecLog\Plugins` (you can change the location in `SpecLog.Server.exe.config`).

Work items linked to SpecLog requirements are tracked with a special speclog:// identifier of the requirement.  

The following work item synchronization meachanisms are available:

* Forward synchronization from SpecLog to the work item tracking system. The following requirements elements are synchronised: 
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

