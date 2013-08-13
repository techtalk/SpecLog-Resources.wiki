Plugins of SpecLog are health monitored by a watchdog to ensure proper operation. (e.g. for [[work item tracking|Synchronization-Workitems]] and [[source control|Gherkin-Attachments-For-Acceptance-Criteria]] integration).

###Configuration

The watchdog mechanism is configured in `<appSettings/>` element of `SpecLog.Server.exe.config`: 

        <add key="PluginWatchdogSettings" value="1:10:30:true" />

The `value` attribute has the following format: `<refresh time>:<sync activity tolerance>:<sync success tolerance>:<should restart plugin>`

* `refresh time`: trigger interval (in minutes) for the watchdog
* `sync activity tolerance`: period (in minutes), after which the watchdog expects activity from the sync thread of the plugin (the trigger interval of the sync thread is added to this period)
* `sync success tolerance`: period (in minutes); the watchdog expects that the sync thread finishes its job successfully within either (2 * trigger interval + sync activity tolerance) or (trigger interval + sync success tolerance)
* `should restart plugin`: set to `false`: the watchdog just logs errors and warnings; set to `true`: the watchdog restarts the plugin, when errors are detected
* set `<add key="PluginWatchdogSettings" value="off" />` to disable the watchdog entirely
