The SpecLog server can store gherkin test execution statistics from any source. The included [[SpecRun plugin|Synchronization-SpecRun]] can collect execution statics from a <a href="http://www.specrun.com">SpecRun server</a>. The SpecLog client can display these execution statistics.

Each client polls the server individually using the `SpecLog.ServerGherkinStats` plugin, which
is **turned on by default**. The statistics are also stored in the local repository file.

### Configuring the SpecRun Plugin

To configure the Gherkin statistics plugin to collect execution statistics:

1. Select **Repository settings** from the main menu to open the following dialog:
[[/ScreenShots/RepositorySettingsDialog.png]]
1. Click on **Configure** next to **Gherkin stats plugins** to display a list of installed client-side plugins.
1. Select **Configure** from the `SpecLog.ServerGherkinStats` plugin's menu to configure the plugin:
[[/ScreenShots/ClientSidePluginsDialog.png]]
1. Check that the plugin is enabled and enter the polling interval:  
[[/ScreenShots/SpecRunStatsPluginDialog.png]]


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
