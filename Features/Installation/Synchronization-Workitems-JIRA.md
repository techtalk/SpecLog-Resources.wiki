This section covers setting up work item synchronisation with Altassian JIRA. More information on synchronising work items in general is available [[here|Synchronization-Workitems]].

SpecLog's JIRA integration allows any SpecLog card type to be mapped to exactly one issue type in JIRA. This means, no matter what number and hierarchy of requirement types you setup in SpecLog, it will be synced as issues of a single type in JIRA (e.g. Story, but you can configure any other type in JIRA as well).

The relationships between requirements in SpecLog (parents, refinements) are synchronized as a link between issues in JIRA. You can use any existing link type (e.g. Relates) or you can specify a new link type (e.g. "Refinement", as suggested in the setup instructions below).

Our recommendation is to model everything down to user story in SpecLog and link it to a "Story" in JIRA. Tasks and other flow related items should be created in JIRA as tasks that are linked to the story.
Items related to product design, such as user stories, deliverables, impacts and goals should be modelled in SpecLog. Stories are the boundary object that link product design with task and flow coordination of the team.

More information on synchronising with work item tracking systems in general can be found [[here|Synchronization-Workitems]].

**Note:** that is a documentation stub that will be further refined.

###Supported JIRA Versions

The following versions are currently supported by the SpecLog's work item synchronization:

* Atlassian JIRA V5.2 or later (cloud hosted or on-premise)

The plugin uses the version 2 of JIRA's REST API for synchronization. Later versions might be supported already.

<a id="pluginVersions"></a>
###JIRA Synchronization Plugin Versions

SpecLog provides two different plugins for synchronising issues with JIRA:  

* "SpecLog.JiraPlugin.V2": This plugin is recommended for synchronisation with JIRA. Synchronisation is bi-directional (including creating SpecLog requirements from new Jira issues) and collates multiple SpecLog updates into a single JIRA issue update. [[Configuration of the V2 plugin.|Synchronization-Workitems-JIRA-V2]]
* "SpecLog.JiraPlugin.V1": This plugin is provided for backwards compatibility with previous SpecLog releases. It provides uni-directional synchronization (SpecLog to JIRA) for requirements, and back synchronization of estimates (JIRA to SpecLog). Furthermore, individual SpecLog updates are synchronised as JIRA issue updates whenever they occur. [[Configuration of the V1 plugin.|Synchronization-Workitems-JIRA-V1]]
