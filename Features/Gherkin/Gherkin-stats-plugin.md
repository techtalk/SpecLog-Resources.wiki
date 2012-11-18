**Note: this feature is currently in experimental state and will be extended and changed significantly in upcoming releases.**

SpecLog can be configured to gather test execution statistics from a <a href="http://www.specrun.com">SpecRun server</a>.
The execution statistics can be displayed on [[workspaces|workspace]] and [[requirements|requirement]].

The statistics is currently polled from each client individually and stored in the local repository file only.

### Configuring a SpecRun server for retrieving Gherkin execution statistics

Select [[/ScreenShots/MainMenuRepositorySettings.png]] from the main menu, which will bring up the following dialog:

[[/ScreenShots/RepositorySettingsDialog.png]]

Select "Configure" for the "Gherkin stats plugins" which will display a list of all installed client-side plugins:

[[/ScreenShots/ClientSidePluginsDialog.png]]

Select "Configure" for the TechTalk.SpecRun plugin to enable the plugin and configure a connection to a SpecRun server:

[[/ScreenShots/SpecRunStatsPlugInDialog.png]]

You need to configure the http address of the SpecRun server and the project (from the SpecRun database).

You can also configure through update interval in minutes, how often the client should poll the SpecRun server for updates.

### Displaying Gherkin execution statistics on a workspace

When 

* a requirement has [[Gherkin scenarios attached|Gherkin-Attachments-For-Acceptance-Criteria]] 
* and statistics for these scenarios can be retrieved from the SpecRun server

then a tool tip shows how many scenarios are currently failing and passing for this requirement, when you hover over the Gherkin attachment icon on the card:

[[/ScreenShots/RequirementCardWithGherkinResult.png]]

### Displaying Gherkin execution statistics on a requirement

When opening a [[requirement]] detail with attached Gherkin and execution statistics, the execution state of each feature file is displayed accordingly to the collected SpecRun execution statistics:

[[/ScreenShots/RequirementDetailsWithGherkinStats.png]]

### Searching requirements by execution result

You can also search for requirements by their test run status in the [[requirements tool widget]], by using the following query keywords:

* test:AllPassing
* test:FewFailing
* test:ManyFailing
* test:AllFailing
* test:NoInformation