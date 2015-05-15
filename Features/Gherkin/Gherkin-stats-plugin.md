The SpecLog server can store gherkin test execution statistics from any source. The product ships with a [[SpecRun plugin|Synchronization-SpecRun]]
which can collect these execution statics from a <a href="http://www.specrun.com">SpecRun server</a>.

The SpecLog client can be configured to show these test execution statistics stored in the SpecLog server.

The statistics is currently polled from each client individually by the `SpecLog.ServerGherkinStats` plugin which
is **turned on by default**. The retrieved statics are stored also in the local repository file.

### Configuring the retrieving of the Gherkin execution statistics

Select [[/ScreenShots/MainMenuRepositorySettings.png]] from the main menu, which will bring up the following dialog:

[[/ScreenShots/RepositorySettingsDialog.png]]

Select "Configure" for the "Gherkin stats plugins" which will display a list of all installed client-side plugins:

[[/ScreenShots/ClientSidePluginsDialog.png]]

Select "Configure" for the `SpecLog.ServerGherkinStats` plugin to configure the details of the plugin

[[/ScreenShots/SpecRunStatsPluginDialog.png]]

You can configure the update interval in minutes, how often the client should poll the SpecLog server for updates.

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
